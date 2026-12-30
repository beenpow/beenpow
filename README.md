## Chanbin Lim

MS CS @ USC (May 2027). I work on **LLM inference and AI infrastructure**:
serving systems, KV-cache movement, and the performance work that makes them fast.
Before grad school, 7 years of software engineering at Samsung and Continental.

**Open source contributions: [vLLM](https://github.com/vllm-project/vllm), [NVIDIA Dynamo](https://github.com/ai-dynamo/dynamo)**

- [vllm#54483](https://github.com/vllm-project/vllm/pull/54483) *(merged)*. Coalesced NIXL host-buffer KV-cache copies across cache groups. Per-request copy latency 4.95ms to 1.27ms, device copy ops 96 to 16 at 6 KV-cache groups.
- [vllm#57648](https://github.com/vllm-project/vllm/pull/57648) *(merged)*. Removed the `ray[default]` dependency from data-parallel placement-group setup, which broke elastic expert-parallel scale-up on Ray clusters without the dashboard.
- [dynamo#19451](https://github.com/ai-dynamo/dynamo/pull/19451) *(merged)*. Removed Dynamo's workaround for that bug once its vLLM pin picked up vllm#57648.
- [dynamo#21292](https://github.com/ai-dynamo/dynamo/pull/21292) *(merged)*. Fixed HTTP 500 on requests with 2+ uncached images after the vLLM 0.35 upgrade. They now get a 400 with resend advice, covered by 24 new tests.
- [dynamo#21300](https://github.com/ai-dynamo/dynamo/pull/21300) *(merged)*. Removed a Ray data-parallel workaround that registered workers with 0 KV blocks. Verified on 2 GPUs: 4,048 blocks reported, 2,024 per rank.
- [dynamo#21298](https://github.com/ai-dynamo/dynamo/pull/21298) *(merged)*. Removed a deprecated no-op CLI flag ahead of v1.9, 64 lines deleted.

**Recently**

- **Amazon**, SDE intern (2026). Productionized prefill-decode disaggregation for LLM serving, and root-caused per-request KV-transfer variance down to the RDMA post stage.
- **Samsung**, software engineer (2020-2025). Android Runtime performance: cut app startup latency 15% by reworking the AOT compilation pipeline, co-inventor on 3 published patent applications.
- Second author on a paper evaluating how well LLMs reproduce community reactions to news, under review at **ICLR 2027**.

**Projects**

- **Difficulty-aware routing between small and large LLMs** (USC CSCI 566 team project). Built the vLLM serving and GPU cost measurement. Routing cut large-model calls to 0.74× by count but cost up to 1.44× the GPU time of always-large on A40s: fewer large-model calls is not lower serving cost. [Poster](difficulty-aware-routing-poster.pdf)
- [EchoSlice](https://github.com/beenpow/echoslice). LLM-backed TED clip recommendation and spaced repetition.

[LinkedIn](https://www.linkedin.com/in/chanbin-lim/) · [chanbin.lim.cs@gmail.com](mailto:chanbin.lim.cs@gmail.com)
