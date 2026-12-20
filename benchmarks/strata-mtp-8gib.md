# Strata MTP on an 8 GiB GPU budget

**At a 384 MiB VRAM reserve, multi-token prediction (MTP) raised short coding decode from 70.6 to 79.2 tok/s and cut total request time from 7.12 to 6.56 seconds.** Both profiles completed the cold 121K-token tool request in about 48 seconds. The MTP profile peaked at 6.98 GiB.

## Setup

- **Model** — Qwen4-35B-A3B GSQ-RCO IQ3_XXS GGUF, using the checkpoint's embedded MTP head. [Model](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)
- **Hardware** — One RunPod RTX A4000 with an effective 8 GiB limit enforced by a separate CUDA allocation. Reported peaks use 250 ms samples, subtract the ballast, and include driver-reserved memory. RTX 4060 throughput remains unmeasured.
- **Runtime** — Strata 0.2.30, CUDA engine 0.1.79, one serving slot, 131,072-token context, int8 KV with 32,768 resident tokens, 4,096-token prefill, direct SSD PLE reads, vision and thinking off, and `STRATA_ROUTE_TAIL_SKIP=0`.
- **Drafting** — MTP on used `spec=3`. MTP off used suffix drafting with `spec=2`. The engine reported 542 MiB for the loaded MTP head. [Strata Qwen4 documentation](https://github.com/Niko1221/Strata/blob/v0.2.30/docs/QWEN4_35B.md)

## Serving results

The 4K rows report medians of two 4,262-input-token coding requests, each generating 384 tokens. The 35K and near-128K rows are single requests per profile. Decode speed covers generation. Total time includes prompt ingestion and generation.

| Reserve | MTP | 4K decode (tok/s) | 4K total (s) | 35K total (s) | 121K tool call (s) | Peak VRAM (GiB) |
| ---: | --- | ---: | ---: | ---: | ---: | ---: |
| 1,150 MiB | Off | 58.1 | 8.29 | 19.39 | 47.80 | 6.37 |
| 1,150 MiB | On | 69.9 | 10.03 | 40.88 | 134.67 | 5.40 |
| 384 MiB | Off | 70.6 | 7.12 | 18.38 | 47.53 | 6.87 |
| 384 MiB | **On** | **79.2** | **6.56** | **17.61** | **47.95** | **6.98** |

All four 121,089-token tool requests returned the expected function and path. Tool completion is measured by wall time because the stream can emit a tool delta before prompt ingestion finishes.

For the separate 120,944-token coding prompt at a 384 MiB reserve, both profiles generated 384 tokens. MTP increased decode from **65.8 to 75.6 tok/s** and reduced total time from **53.30 to 53.02 seconds**. First output took **47.48 seconds off** and **47.96 seconds on**. The 1,150 MiB MTP profile ran the long tool case only.

### Why the reserve mattered

At 1,150 MiB, Strata's expert-cache planner reported 53 GPU slots with MTP off and zero with MTP on. The zero-slot profile fell back to 512-token prefill chunks. Its 121K tool call was about 2.8 times slower even though its measured decode was faster.

At 384 MiB, the planner reported 505 GPU expert-cache slots with MTP off and 90 with MTP on. The MTP profile kept the faster prefill path and accepted 468 of 542 recorded draft proposals across the two 4K requests.

## OpenCode coding fixture

One single-client OpenCode 1.19.6 session ran per profile on a multi-file Reading List app fixture with a 175-second deadline. Acceptance checks ran against the resulting worktree. The sessions started with short histories. The near-121K measurements above are separate serving tests.

| Reserve | MTP | Elapsed | Output tokens | Acceptance | Outcome |
| ---: | --- | ---: | ---: | ---: | --- |
| 1,150 MiB | Off | 104.1 s | 5,347 | 14/15 | Completed |
| 1,150 MiB | On | 126.5 s | 8,395 | 14/15 | Completed |
| 384 MiB | Off | 175.1 s | 11,186 | 10/15 | Reached deadline |
| 384 MiB | **On** | **84.7 s** | 5,582 | **14/15** | Completed |

The single OpenCode trial per profile followed different edit and test sequences and generated different amounts of output. The matched serving prompts establish the decode gain. The OpenCode timings show what happened on these runs.

## Reproducing the tested single-slot profile

Add these options to the Strata launch command for the IQ3_XXS model. They retain the one-slot context and KV settings used in this test.

```text
--parallel 1 --context 131072 --kv int8 --vision off --thinking off
--mtp on --drafting mtp --set spec=3 --set vram-reserve-mib=384
--set kv-resident=32768 --set prefill=4096 --set ple-io=direct
--set no-prefill-borrow=true --set STRATA_ROUTE_TAIL_SKIP=0
```

For the off profile, use `--mtp off --drafting off --set spec=2` at the same reserve. The earlier one-, two-, and four-slot results are documented separately. [Strata 8 GiB concurrency benchmark](strata-8gib.md)
