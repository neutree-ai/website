---
title: "Up to 250% More Concurrent Requests: Optimizing DeepSeek-V4.1-Flash on an AI Appliance"
description: "A workload-specific optimization study on eight RTX PRO 5000 GPUs shows how CUDA Graph coverage, expert parallelism, and PCIe communication paths improve DeepSeek-V4.1-Flash serving capacity."
pubDate: 2026-12-21
coverImage: "/images/og-image.png"
coverAlt: "Optimizing DeepSeek-V4.1-Flash inference on an AI appliance"
tags: ["engineering", "inference", "performance", "DeepSeek", "vLLM"]
---

A tuned AI appliance can still have meaningful performance headroom. The next gains often come from matching the serving configuration to the workload, rather than changing the model or quantization.

We optimized DeepSeek-V4.1-Flash on an appliance with eight RTX PRO 5000 GPUs. Each GPU has 72 GB of memory, and the cards are connected over PCIe without NVLink. We kept the model, quantization, draft model, GPUs, and power limits unchanged throughout the test.

The results:

- **Single-stream generation** increased from 132.6 to approximately 160 tokens/s, a 21% improvement.
- At a per-session target of **at least 50 tokens/s**, the appliance increased measured concurrency from 6 to 9 requests, a 50% improvement. Total throughput increased from 400 to 584 tokens/s.
- At a per-session target of **at least 20 tokens/s**, strict-pass concurrency increased from 16 to 56 requests, a 250% improvement. Under the average-p99 criterion, concurrency increased from 40 to 56 requests, a 40% improvement. Total throughput increased from 664 or 992 tokens/s to 1,422 tokens/s, respectively.

The gains came from three changes: extending CUDA Graph coverage to the batches that actually run, adding expert parallelism alongside tensor parallelism, and enabling a direct PCIe communication path that is disabled by default.

## Test setup and objectives

| Item | Configuration |
| --- | --- |
| Hardware | 8 × RTX PRO 5000, 72 GB each; PCIe only, no NVLink; GPUs 0–3 at 300 W and GPUs 4–7 at 350 W |
| Model | DeepSeek-V4.1-Flash-1017, MoE architecture with 384 routed experts and MXFP4 expert weights |
| Inference engine | vLLM 0.31.0 with a vendor acceleration package, eight engine patches, and sm_120 FlashInfer |
| Baseline | The appliance's default deployment configuration |
| Test data | ShareGPT |
| Quality acceptance | No model or quantization change; no quality loss on the acceptance set; speculative decoding acceptance rate consistent with baseline |

We evaluated three targets:

1. Increase single-stream generation speed.
2. Serve more concurrent requests while maintaining at least 50 tokens/s per session.
3. Expand concurrency while maintaining at least 20 tokens/s per session.

We used two pass criteria:

- **Strict pass:** every test run meets the target.
- **Average-p99 pass:** the average p99 result across repeated runs meets the target.

## What the appliance already optimized

The appliance already included substantial model adaptation and serving optimization.

### Architecture-specific model support

The RTX PRO 5000 uses the sm_120 architecture, while several DeepSeek-V4 operators originally targeted Blackwell sm_100. The appliance included patches to:

- Support MXFP4 indexer KV on sm_120.
- Use 64 states per page for the sparse-attention operator.
- Fix compressed-state writes to shared blocks during CUDA Graph padding.
- Build an sm_120 sparse MLA operator library and fix two numerical issues caused by invalid candidates.

### Production serving defaults

The default deployment included:

- Eight-way tensor parallelism.
- DSpark speculative decoding with a draft length of five.
- FP8 KV cache.
- Engram CPU offload.
- CUDA Graph coverage for up to 16 concurrent requests.
- Tuned NCCL parameters, with eight-GPU all-reduce completing in 51.9 μs.

The baseline delivered 132.6 tokens/s in the best single-stream run. It served six concurrent requests at the 50 tokens/s target, with 400 tokens/s total throughput. At the 20 tokens/s target, it served 16 requests under the strict criterion and 40 under the average-p99 criterion, with total throughput of 664 and 992 tokens/s.

## Finding the bottlenecks

### Communication dominated the single-stream step

A single-stream step took approximately 20 ms: about 6.2 ms for MoE computation, 6.8 ms for dense layers, and 5.2 ms for inter-GPU communication. On an eight-GPU PCIe-only system, communication latency was a significant part of the critical path.

### Throughput dropped beyond 16 concurrent requests

Total throughput unexpectedly fell at 20–28 concurrent requests. The baseline CUDA Graph capture limit was 96 tokens. With a draft length of five, each request required six tokens during verification, so the graph covered only 16 requests.

Beyond that size, execution fell back to eager mode. The CPU launched roughly 2,000 kernels per step, making launch overhead the bottleneck.

### First-use compilation caused a one-time spike

The first run of a new concurrency shape also incurred compilation overhead. A DeepGEMM metadata function took about 1.9 seconds to compile, and Triton top-p sampling added about 0.6 seconds. These costs affected first-use latency but not steady-state throughput and can be reduced through preloading.

## Extend CUDA Graph coverage to real batch sizes

With the tested speculative decoding setup, the target model processed six times the request count in tokens per step, while the draft model processed five times the request count.

The appliance patch required exact graph shapes for the draft model, while the target model could pad to the next captured size. We combined the 6B and 5B shapes for one to 64 requests into a capture list with 118 shapes, covering up to 384 tokens.

After the change:

- **80–92%** of target-model steps entered CUDA Graph execution between 17 and 64 concurrent requests.
- The throughput dip at 20–28 requests disappeared; throughput increased as concurrency increased across the measured range.
- Strict-pass concurrency at the 20 tokens/s target increased from 16 to approximately 36 requests. Total throughput increased from 664 to approximately 975 tokens/s.

## Change the parallelism: avoid padded expert weights

The MXFP4 MoE operator requires the intermediate dimension to align to 128. With eight-way tensor parallelism, each GPU received an expert intermediate dimension of 288, which had to be padded to 384.

As a result, **25% of the padded expert-weight data consisted of zeros**. The GPU still read that data on every step.

When we include the padded data in the calculation, MoE bandwidth utilization was approximately **57% in the single-stream case** and **96% at 16 concurrent requests**. This points to the main optimization opportunity: reduce the useless reads caused by padding. On the same basis, estimated weight memory per GPU was 48.3 GiB, close to the 49.4 GiB reported in the startup logs.

We changed the deployment from TP8 to **TP8+EP8**, adding expert parallelism. Each GPU then held 48 complete experts instead of splitting the expert intermediate dimension, eliminating this padding.

| Metric | TP8 | TP8 + EP8 |
| --- | ---: | ---: |
| Weight memory per GPU | 49.4 GiB | 37.8 GiB |
| KV-cache capacity | ~2.1M tokens | ~4.16–4.33M tokens |
| Single-stream speed | Baseline | −11% |
| Six / seven requests | Baseline | +7% / +9% |
| Sixteen requests | Baseline | +20% |

In this engine version, expert parallelism with DP=1 does not use all-to-all. Each GPU computes its local experts for all tokens, and results are combined through the existing all-reduce path. Communication therefore remains similar to TP8.

The change improved the measured multi-request workloads, but single-stream speed fell by approximately 11%. When expert routing is uneven, the busiest GPU reads more expert weights and determines the step time.

**Single-stream and high-concurrency workloads need separate configurations.**

## Enable PCIe IPC all-reduce

For this engine version and eight-GPU PCIe topology, vLLM custom all-reduce did not support groups larger than two GPUs, so the default path used NCCL.

The engine also included a FlashInfer PCIe IPC all-reduce implementation. We enabled it with:

```bash
VLLM_ALLREDUCE_USE_FLASHINFER_PCIE_IPC=1
```

Startup logs confirmed that the tensor-parallel group used this implementation.

| Metric | Default | PCIe IPC all-reduce |
| --- | ---: | ---: |
| Single-stream step time, median ITL | 19.9 ms | 16.5 ms |
| Single-stream speed | 132.6 tokens/s | ~160 tokens/s (+21%) |
| Six / sixteen requests | Baseline | +4% / +2% |

The benefit was largest for single-stream execution, where communication latency made up a larger share of each step. As the batch grew, communication represented a smaller portion of step time and the relative gain decreased.

## Final results

We combined the changes according to the service target.

| Per-session target | Pass criterion | Baseline | Optimized | Change |
| --- | --- | --- | --- | --- |
| ≥50 tokens/s | Strict | 6 requests, 400 tokens/s | 9 requests, 584 tokens/s | +50% concurrency, +46% throughput |
| ≥50 tokens/s | Average p99 | 6 requests, 400 tokens/s | 9 requests, 584 tokens/s | +50% concurrency, +46% throughput |
| ≥20 tokens/s | Strict | 16 requests, 664 tokens/s | 56 requests, 1,422 tokens/s | +250% concurrency, +114% throughput |
| ≥20 tokens/s | Average p99 | 40 requests, 992 tokens/s | 56 requests, 1,422 tokens/s | +40% concurrency, +43% throughput |

The results show that a tuned AI appliance can still benefit from workload-specific optimization. Parallelism, communication paths, and CUDA Graph coverage all affect serving speed and capacity.

Some changes require only one parameter, such as enabling expert parallelism. Others require one environment variable, such as PCIe IPC all-reduce. Finding those changes requires profiling step time, GPU memory use, communication, and execution shapes first.

The optimal configuration depends on the service target. In this test, TP8 with PCIe IPC all-reduce was best for single-stream generation. High-concurrency serving benefited from expert parallelism and broader CUDA Graph coverage.

For similar deployments, select settings according to the hardware topology, engine version, model, and traffic pattern. Validate both performance and model quality on the target workload before putting the configuration into production.
