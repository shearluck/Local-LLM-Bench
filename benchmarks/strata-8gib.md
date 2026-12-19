# Strata serving and OpenCode on an 8 GiB GPU budget

The tuned two-slot profile served two 4K requests at **36.5 aggregate output tokens/s**, about **12% faster** than queuing the same workload on one slot. Two simultaneous requests with **121,091 input tokens each** completed in **95.8 seconds** with correct tool calls and an estimated **6.81 GiB** peak. The OpenCode runs reached their time limit, so the serving improvement did not establish faster coding-task completion.

## Test setup

- Model and quantization — [Qwen4-35B-A3B GSQ-RCO GGUF, IQ3_XXS](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF).
- Hardware — One RunPod NVIDIA RTX A4000 with 16 GiB physical VRAM, constrained to an effective 8 GiB GPU memory budget. Peak estimates use 250 ms sampling, subtract the ballast allocation used to enforce the cap, and include driver-reserved VRAM. RTX 4060 throughput was unmeasured.
- Software — Strata 0.2.30 / CUDA engine 0.1.79 for the original profiles and Strata 0.2.35 / CUDA engine 0.1.84 for the updated profiles. OpenCode 1.19.6 with automatic compaction enabled.
- Context — 131,072 tokens configured per request, int8 KV, and vision and MTP disabled.

## Serving results

Each 4K row reports the median of two cohorts with up to 128 generated tokens per request. Aggregate output throughput includes prompt ingestion, queueing, and generation. First-token values are medians. The 35K column measures the total time to finish the pair.

| Profile | Engine | Simultaneous 4K clients | Aggregate output (tok/s) | First token (s) | Two 35K requests (s) |
| --- | --- | ---: | ---: | ---: | ---: |
| Original one slot | 0.1.79 | 1 | 33.6 | 1.79 | — |
| Original two slots | 0.1.79 | 2 | 14.0 | 11.15 | 105.68 |
| Original four slots | 0.1.79 | 4 | 13.9 | 20.52 | Timed out |
| Updated one slot, queued | 0.1.84 | 2 | 32.4 | 3.64 | 28.37 |
| Updated two slots, 768 MiB reserve | 0.1.84 | 2 | 15.4 | 9.98 | 106.04 |
| **Tuned two slots, 512 MiB reserve** | **0.1.84** | **2** | **36.5** | **3.00** | **28.36** |

On the updated two-slot profile, lowering only the VRAM reserve from **768 to 512 MiB** restored **205 GPU expert-cache slots**. That explains the largest measured throughput gain. The two-slot profile kept 8,192 KV tokens resident in VRAM. The updated one-slot profile kept 32,768 and used a 1,150 MiB reserve.

## Long-context tool calls

| Workload | Profile | Elapsed time (s) | Tool checks passed |
| --- | --- | ---: | ---: |
| One 121,090-token request | Original one slot, 4,096 prefill, direct SSD PLE | 46.68 | 1/1 |
| One 121,090-token request | Original one slot, 4,096 prefill, RAM PLE | 46.82 | 1/1 |
| One 121,092-token request | Original one slot, 8,192 prefill, direct SSD PLE | 133.78 | 1/1 |
| Two 121,091-token requests | Tuned two slots | 95.78 | 2/2 |

These fixtures forced a file-read tool call and checked its arguments. Total completion time is the useful measure here because a streaming event can announce the tool name before prompt ingestion finishes. The original two-slot paired long trial hit its benchmark time limit.

## OpenCode coding fixture

Two OpenCode clients ran a multi-file reading-list web app task on separate worktrees. Each client had a 175-second deadline. Acceptance checks ran on the resulting worktrees.

| Profile | Client outcomes at deadline |
| --- | --- |
| Updated one slot, queued | One worktree passed 15/15 checks. The other failed to start the app because of a missing import. |
| Updated two slots, 768 MiB reserve | Both worktrees passed 14/15 checks. |
| Tuned two slots, 512 MiB reserve | Both worktrees passed 14/15 checks. |

Both clients reached the deadline in all three profiles. The tuned two-slot profile is useful for overlapping requests. One slot remains the simpler choice for a single active coding agent.

## Tuned two-slot configuration

Set `--parallel 2` at the Strata serve layer. The resulting engine configuration used these options alongside the model-loading arguments.

```text
--batch 2
--max-context 131072
--kv int8
--kv-resident 8192
--vram-reserve-mib 512
--prefill 4096
--ple-io direct
--expert-cache auto
--no-prefill-borrow
--spec 2
```

Set `STRATA_BATCH_DECODE_SHARE=0` and `STRATA_ROUTE_TAIL_SKIP=0` in the engine environment. Keep vision and MTP disabled to match the benchmark. The profile was verified with two near-128K tool calls as well as the shorter serving and coding workloads. [Strata batching documentation](https://github.com/Niko1221/Strata/blob/v0.2.35/docs/BATCHING.md)
