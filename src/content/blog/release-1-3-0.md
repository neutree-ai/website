---
title: "Neutree 1.3: Multi-Tenant Governance, Faster Inference, and a Highly Available Control Plane"
description: "Neutree 1.3 brings model governance into enterprise identity and organization structures, cuts repeated prefill work with KV-cache offloading, and makes the Kubernetes control plane highly available."
pubDate: 2026-12-01
coverImage: "/images/og-image.png"
coverAlt: "Neutree 1.3 Release"
tags: ["release", "v1.3.0"]
---

Model services rarely stay with the team that first deployed them. A pilot serving one application grows into a shared platform used by several departments, dozens of applications, and hundreds of people. At that point, the hard questions are about the organization more than the models: who belongs to which department, which models each group may use, how capacity is split between them, and whether the platform keeps serving while it is being maintained.

[Neutree 1.1](/blog/release-1-1-0) added usage accounting, quotas, and access control per API key, and [Neutree 1.2](/blog/release-1-2-0) grouped those keys by business project. Neutree 1.3 builds on that work in three directions:

- **Multi-tenant governance.** Neutree now connects to enterprise identity systems and follows the organization's structure. Model permissions, token quotas, and usage statistics apply at the department, team, user, and API key levels.
- **Inference performance.** KV-cache offloading reduces repeated prefill work, and tuning across configuration, engine, and kernels raises throughput on the same hardware.
- **High availability.** Every critical component of the Kubernetes control plane can run with redundancy and fail over automatically, so model services keep running through failures, maintenance, and upgrades.

The full list of changes is available in the [1.3.0 release notes](https://github.com/neutree-ai/neutree/releases/tag/v1.3.0).

## Governance That Follows the Organization

Managing models and API keys is no longer enough once several business units share a platform. Platform teams also need to know who each user is, where they sit in the organization, what they are allowed to use, and how much they are consuming. Neutree 1.3 extends model governance into the identity and organizational systems that already answer these questions.

### Enterprise identity, personal keys, and application keys

In addition to accounts created directly in Neutree, 1.3 supports LDAP directories and OIDC providers. Users sign in with their enterprise identity, and LDAP sync keeps departments and memberships aligned with the existing directory, so the organization does not have to be maintained in two places. Administrators can still add members to teams or use cases that cut across the formal hierarchy.

Neutree also separates two kinds of API keys:

- **Personal API keys** are created by users from their own console after signing in. Users can call only the models they are authorized for, and see their own usage.
- **Application API keys** are created by platform or team administrators for business applications that call model services.

Other resources, such as clusters and model registries, stay with administrators by default and can be made visible within a workspace as needed.

![Enterprise identity access, organizational isolation, and API key types in Neutree 1.3](/images/blog/release-1-3-0-identity.png)

Knowing where each account comes from, which part of the organization it belongs to, and what each key is for gives a clear basis for permissions and for attributing usage to the right person, team, or application.

### Hierarchical model permissions and token quotas

Per-key quotas work when there are a handful of applications. They do not scale to a company in which access has to follow organizational policy and still leave room for cross-department projects.

In Neutree 1.3, model permissions and token quotas can be set at each level of the hierarchy: departments, teams and use cases, users, and API keys. Higher-level administrators set the boundaries, and lower-level administrators can narrow permissions and quotas further within those limits, but cannot widen them. Allocation stays consistent with company policy while still fitting individual business needs.

For work that spans departments, users can create teams or use cases outside the formal structure and give them their own model permissions and quotas. Department-based management and project-based collaboration can therefore exist side by side without extra administrative overhead.

![Hierarchical model permissions and quotas across departments, teams, users, and API keys](/images/blog/release-1-3-0-hierarchy.png)

### Usage statistics at every level

Model usage is now a single usage center that can be viewed at every scope, from the whole platform down to departments, teams and use cases, users, and API keys. Within their own scope, administrators can see input and output tokens, request counts, usage trends, model distribution, and per-user details.

Department statistics include usage from child organizations, and every metric updates together when the scope changes. This makes it possible to trace consumption step by step, find which department, team, or application is driving it, and use that to plan capacity and adjust quotas.

![Multi-level usage statistics in Neutree 1.3](/images/blog/release-1-3-0-usage.png)

## Faster Inference From the Same Hardware

Workloads differ in what they need from inference. Interactive applications care about time to first token and generation speed within a single session. Shared services need to sustain more concurrent requests at an acceptable speed. Neutree 1.3 works on both: it avoids repeating computation, and it tunes how each model runs.

### KV-cache offloading and sharing across replicas

When requests share context, recomputing the same prefill again and again wastes GPU time and delays the first token. Host memory on the node can hold KV-cache data that no longer fits in GPU memory, so it can be reused instead of recomputed.

Neutree 1.3 adds a pluggable KV-cache layer. After the capability is enabled on selected cluster nodes, an endpoint can turn on offloading at deployment time, and node CPU memory then acts as a second cache tier behind GPU memory. The open-source release includes native vLLM offloading, along with new dashboards that show cache hit rates and inference performance per endpoint.

Neutree Enterprise adds the KV-Cache Manager, which goes one step further: replicas of the same endpoint running on one node share a single cache in node memory. Neutree deploys the KV-Cache Manager automatically, so there is nothing to install by hand. During inference:

1. Neutree looks up the cache in GPU memory first.
2. On a miss, it checks the shared cache in node memory.
3. On a hit, the cached KV data is reused and the prefill is skipped, which shortens time to first token.

![How the KV-Cache Manager shares cache across replicas on the same node](/images/blog/release-1-3-0-kv-cache.png)

### Tuning for single-request speed and concurrency

A configuration that is fast for a single request does not necessarily hold up under high concurrency, so tuning has to account for both.

As an example, we tuned Qwen3.8-27B on a single NVIDIA RTX PRO 6000 at three levels: workload and inference configuration, the inference engine, and low-level kernels. Compared with the configuration recommended by the vLLM community:

- **Single-request generation speed** rose from 79.6 to 137.7 tokens per second, about **73% faster**.
- **Concurrent requests per GPU**, while holding at least 50 tokens per second for each session, rose from about 14 to 33–34, about **2.4× the capacity**.

![Qwen3.8-27B results on a single NVIDIA RTX PRO 6000](/images/blog/release-1-3-0-qwen-benchmark.png)

## A Highly Available Control Plane

Neutree 1.3 makes high availability a configuration option for Kubernetes deployments. When it is enabled, replicas of each critical component are spread across different nodes, and the platform can tolerate the loss of any single node.

- **Gateway, API, and sign-in services** run active-active with three replicas, so the failure of one replica does not interrupt traffic.
- **Controllers** use Lease-based leader election for active-standby failover.
- **PostgreSQL** runs with one primary and two standbys, using synchronous replication to protect committed data.
- **Metrics storage** runs with multiple replicas and keeps two copies of the data.

![High-availability deployment topology in Neutree 1.3](/images/blog/release-1-3-0-ha-topology.png)

With this topology and synchronous replication:

- PostgreSQL reaches an RPO of zero for committed data.
- Model inference keeps running through primary database failures, node maintenance, and rolling upgrades.
- With the recommended gateway configuration, no requests fail in any of these scenarios.

## Also in 1.3

A few smaller additions round out the release:

- **Log sinks.** Logs can be delivered to external destinations such as S3, with health reporting and connection tests for each sink.
- **Router configuration** with its own monitoring dashboard.
- **vLLM 0.32** support on Kubernetes clusters, and an upgraded HAMi scheduler for GPU virtualization.

## Get Started

With 1.3, Neutree's role extends from deploying models and controlling access to running model services across an entire organization: governed by the structure the company already has, efficient across different workloads, and resilient through failures and upgrades.

![Neutree's model and compute management layered on Arcfra Enterprise Cloud Platform](/images/blog/release-1-3-0-arcfra-architecture.png)

Neutree 1.3 is available now as an open-source release. Visit the [Neutree repository](https://github.com/neutree-ai/neutree) to deploy it, explore the project, open an issue, or contribute to the community.
