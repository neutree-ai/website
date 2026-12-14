---
title: "Faster Responses or More Concurrent Requests? Optimizing Qwen3.8-27B on One GPU"
description: "On a single RTX PRO 6000, workload-specific optimization delivered 73% faster single-stream generation and up to 2.4× the concurrent request capacity at a 50 tokens/s per-session target."
pubDate: 2026-12-14
coverImage: "/images/og-image.png"
coverAlt: "Optimizing Qwen3.8-27B inference on one GPU"
tags: ["engineering", "inference", "performance", "vLLM"]
---

**In this article:** We compare a community-recommended vLLM configuration with workload-specific optimizations for an FP8-quantized Qwen3.8-27B. Single-stream generation increased from 79.6 to 137.7 tokens/s. At a target of at least 50 tokens/s per session, measured capacity increased from about 14 to 33–34 concurrent requests.

Results are specific to the tested hardware, model, workload, and configurations. Some optimizations require engine or operator changes; they are not all configuration-only improvements.

When an enterprise deploys a model on its own infrastructure, two questions arise quickly: how fast can it respond to one request, and how many requests can it serve at the same time?

Those goals place different demands on a GPU. A configuration that makes one response faster can consume resources that would otherwise serve additional requests. We tested Qwen3.8-27B under both conditions to understand where those trade-offs occur and which changes matter.

## Test setup and what the results mean

|Item|Test configuration|
|---|---|
|GPU|One RTX PRO 6000|
|Model|Qwen3.8-27B, FP8 quantized|
|Inference engine|vLLM v0.32.0|
|Baseline|Community-recommended vLLM configuration|
|Test data|ShareGPT|
|Quality acceptance|Keep the main model's quantization; GSM8K accuracy drop below 1 percentage point|

For single-stream tests, we measured generation speed. For high-concurrency tests, we measured how many simultaneous requests could meet per-session generation targets of at least 50 or 20 tokens/s.

A concurrent request is a request being processed on the GPU at the same time; it is not the same as an online user. Capacity planning should also account for time to first token (TTFT), traffic patterns, and application requirements.

Measurements were calibrated and repeated to distinguish gains from compilation and run-to-run variation. Individual gains below were measured under different conditions and should not be added together.

## Make a single request faster: produce more tokens per step

The baseline uses multi-token prediction (MTP) speculative decoding with a draft length of three. A draft model proposes candidate tokens, and the target model verifies them together. The benefit depends on how many candidates are accepted and the work required to draft and verify them.

In the baseline, each step produced about 2.26 tokens and moved approximately 36.9 GB of data. The target model accounted for about 26.9 GB; generating the three-step MTP draft added about 9.1 GB. Reading the full vocabulary at each draft step was a major contributor.

We made two changes to the draft path:

- **Replace MTP with DFlash2.** Generate a block of draft tokens in one parallel forward pass, then tune draft sampling and length. A draft length of seven worked best for this single-stream workload; beyond that, the extra accepted tokens did not offset verification time.
- **Reduce draft and scoring data movement.** Run the drafter in FP8 and use FP8 for coarse candidate filtering followed by BF16 for precise scoring. This reduces reads while limiting the effect of lower-precision scoring on acceptance.

The single-stream configuration also used the Marlin backend to avoid activation quantization and remove about 176 kernel launches per step. In that test, step time fell by about 0.26 ms and throughput improved by about 2.9%. The result did not carry over to high concurrency, as discussed below.

|Metric|Baseline|Optimized|
|---|---|---|
|Tokens per step|~2.26|~3.16|
|Data moved per step|36.9 GB|30.2 GB|
|Bandwidth utilization|81.5%|83.0%|
|Single-stream generation|79.6 tokens/s|137.7 tokens/s|

Bandwidth utilization changed little. The main improvement came from producing more tokens per step while moving less data: a roughly 73% increase in single-stream generation speed.

## Find latency where the GPU is doing less work

The largest operation is not necessarily the best optimization target. In one test, weight-reading matrix multiplication occupied about 89% of each step, but was already close to the bandwidth limit.

A narrow matrix multiplication in GDN showed a larger opportunity. Without MTP, one call took about 3 µs. With MTP enabled, certain small matrix shapes took about 26.5 µs. The investigation traced this to an unsuitable CUDA library kernel selection for matrix shapes with M=2–7.

Switching those shapes to Triton GEMV reduced cumulative time for that portion from about 1.27 ms to 0.17 ms per step, improving throughput by about 4.9% in the corresponding configuration. This was an operator-level change, not just a serving parameter adjustment.

## Serve more requests: retune for concurrency

At high concurrency, requests share compute and memory. Longer speculative drafts can increase output per step, but rejected tokens still consume verification compute. In our tests, draft length `k=7`, the best single-stream setting, performed worse than `k=2` under high concurrency.

Backend selection also changed the outcome. Although Marlin improved the single-stream test by 2.9%, it was about 24% slower at concurrency 64. The high-concurrency configuration therefore returned to the default CUTLASS FP8 backend.

Memory capacity mattered as well. The baseline supported a maximum context of 262K and enabled prefix caching. Under this workload, associated state and cache allocations limited how many requests could run simultaneously; additional requests queued.

|Change|Why we tested it|When to consider it|
|---|---|---|
|Reduce maximum context from 262K to 8K|Measure the effect of the context limit on capacity|Only if the application can accept an 8K limit|
|Disable prefix caching|Measure the effect of cache allocation on capacity|Compare against the benefit of prefix reuse in actual traffic|
|Store GDN state in BF16|Reduce state size and data movement|Validate with quality regression tests|
|Set draft length to `k=2`|Limit verification overhead|Evaluate for the target high-concurrency workload|
|Increase CUDA graph capture size|Reduce execution overhead outside the captured range|Match it to the expected batch size|

With the official image and configuration changes alone, total throughput at the 50 tokens/s per-session tier increased from about 1.56k to 2.56k tokens/s. Shorter context and disabled prefix caching change service behavior; neither is a universal recommendation.

## Recover capacity lost to engine overhead

### Reduce speculative decoding state

In the tested engine version, GDN speculative decoding saved multiple intermediate states, with a state write for each verified token. Longer drafts increased both memory usage and data movement.

We changed the implementation to reserve one state copy per request and record each token's input during the current step. At the next step, the engine replays accepted tokens to restore the state. This trades replay computation for lower state storage and read/write overhead.

At concurrency 64 and `k=7`, per-layer GDN time fell from about 0.66 ms to 0.19 ms. The result varies with concurrency and draft length and should not be interpreted as an equivalent end-to-end throughput gain.

### Address KV block padding

We also found page-padding waste when the drafter and target model used mismatched KV block sizes. For the tested combination, setting `--block-size 64` worked around the issue. Under the corresponding `k=7` configuration, maximum concurrency increased from 31 to 95. The parameter was simple to change; finding it required examining how the engine organized memory.

## What changed for deployment capacity?

|Per-session generation target|Baseline concurrency|Optimized concurrency|Change|
|---|---|---|---|
|≥ 50 tokens/s|~14 requests|33–34 requests|~2.4×|
|≥ 20 tokens/s|~57 requests|95–97 requests|~1.7×|

At the 50 tokens/s tier, the baseline used MTP with draft length 3 and the optimized configuration used draft length 2. At the 20 tokens/s tier, both configurations disabled speculative decoding. Multipliers are based on approximate concurrency counts.

## Start with your workload, then optimize the stack

These tests show why a single “best” inference configuration is difficult to prescribe. The right choices depend on the response target, context length, traffic, and model quality requirements.

1. Define the context length your application actually needs, along with latency and per-session generation targets.
2. Benchmark single-stream and high-concurrency workloads separately. Revisit speculative draft length and execution backend for each.
3. Evaluate configuration changes first, including context and caching settings, against real traffic and application requirements.
4. Investigate engine and operator changes where profiling shows a clear bottleneck. Record patches and versions alongside results.
5. Run quality regression tests on your own application data before deployment, and include TTFT in capacity decisions.

The goal is not simply to maximize a benchmark. It is to choose a configuration that meets the response and capacity requirements of the service you need to run.
