# Batch MTP for OpenCode and Strata

**Keep one serving slot for the fastest completion on this workload.** When two concurrent streams are needed, enabling batch MTP improved aggregate throughput by 10.8% over two ordinary slots in the matched probes. One slot remained 8.6% faster than two with batch MTP. The later request received its first content about 2.1 seconds sooner with two slots than with one.

[Request measurements](strata-batch-mtp-pairs.csv) · [OpenCode measurements](strata-batch-mtp-runs.csv)

## Matched concurrent requests

Medians include both batch MTP launches. All 32 requests completed with exactly 384 output tokens after 7,563 uncached input tokens each. Rates include prefill and queueing. Times are seconds.

| Slots | Batch MTP | Pairs | Combined tok/s | Pair time | Later first content | Stream overlap |
|---|---|---:|---:|---:|---:|---:|
| 1 | Off | 4 | 46.61 | 16.48 | 12.33 | 0.00 |
| 2 | Off | 4 | 38.72 | 19.84 | 10.15 | 8.89 |
| 2 | On | 8 | 42.90 | 17.90 | 10.27 | 6.75 |

The two batch MTP launches separately achieved 42.90 and 42.62 combined tok/s. Engine logs recorded 2,733 of 2,950 batch proposals accepted (92.6%) across the eight matched pairs. The initial expert cache held 2,744 entries for one slot, 2,121 for two and 2,029 for two with batch MTP.

## Coding sessions

All 16 checkpoints passed agent-written tests and independent assertions. The first session required intervention. These are single observations per uninterrupted configuration. The coding output and tool choices varied. The results do not show that batch MTP caused the loop or that changing the engine alone accounts for the wall-time differences.

| Run in order | Settings | Task pair s | Session s | Output tokens | Final tests | Peak MiB |
|---|---|---:|---:|---:|---:|---:|
| mtpon | 2 + batch MTP, assisted | 264.03 | 408.77 | 16,667 | 36 | 7,633 |
| dual | 2 | 108.60 | 281.68 | 14,104 | 52 | 7,682 |
| prefix | 1 | 67.11 | 174.63 | 10,904 | 41 | 7,617 |
| mtponB | 2 + batch MTP, uninterrupted | 134.59 | 312.61 | 16,342 | 45 | 7,726 |

During mtpon turn three, the operator manually stopped one looping child after 104 completed reads. OpenCode launched a replacement. Two of three task calls completed, and the parent finished the task. The repeat used two successful task calls with 43.02 seconds of task overlap and 35.93 seconds of concurrent output. Its delegated turn generated 6,907 tokens against 4,502 for ordinary two-slot serving. Peak input across all sessions was 47,595 tokens, below the configured context limit. Peak observed GPU usage was 7.54 GiB.

## Per-turn measurements

| Run | Turn | Wall s | Busy s | Requests | Output | Peak input | Parent tools | Tests | Passed |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| mtpon | Rendering fix | 28.22 | 24.04 | 7 | 1,064 | 10,989 | 8 | 3 | True |
| mtpon | Search | 80.08 | 76.75 | 14 | 4,569 | 24,077 | 14 | 12 | True |
| mtpon | Stats and labels | 264.03 | 250.95 | 131 | 9,024 | 47,595 | 4 | 26 | True |
| mtpon | Integration | 36.45 | 34.40 | 7 | 2,010 | 34,719 | 7 | 36 | True |
| dual | Rendering fix | 55.84 | 50.65 | 16 | 2,564 | 14,062 | 16 | 5 | True |
| dual | Search | 71.67 | 69.08 | 13 | 4,236 | 25,833 | 13 | 19 | True |
| dual | Stats and labels | 108.60 | 106.85 | 18 | 4,502 | 28,572 | 3 | 38 | True |
| dual | Integration | 45.56 | 43.63 | 7 | 2,802 | 34,521 | 7 | 52 | True |
| prefix | Rendering fix | 30.28 | 26.53 | 7 | 1,488 | 11,179 | 10 | 4 | True |
| prefix | Search | 24.37 | 22.59 | 6 | 1,478 | 17,170 | 6 | 12 | True |
| prefix | Stats and labels | 67.11 | 65.43 | 15 | 3,981 | 19,921 | 3 | 31 | True |
| prefix | Integration | 52.88 | 50.30 | 9 | 3,957 | 27,593 | 8 | 41 | True |
| mtponB | Rendering fix | 49.72 | 45.01 | 15 | 2,225 | 13,673 | 17 | 4 | True |
| mtponB | Search | 67.06 | 63.90 | 13 | 3,732 | 26,990 | 14 | 17 | True |
| mtponB | Stats and labels | 134.59 | 131.52 | 23 | 6,907 | 29,526 | 3 | 32 | True |
| mtponB | Integration | 61.25 | 57.97 | 11 | 3,478 | 40,481 | 12 | 45 | True |

## Method and reproducibility

The four launches used the same RunPod Secure Cloud RTX 2000 Ada 16 GB. The 8,700 MiB reserve targets an 8 GiB working budget. Used plus driver-reserved GPU memory was sampled at 250 ms intervals. Short peaks can be missed. These measurements do not establish native RTX 4060 speed or enforce a hardware ceiling.

Each launch started a fresh engine and ran four synchronized pairs of text-only coding requests at temperature zero. Each request read 7,563 uncached tokens and completed the 384-token output allowance. The prompts matched across configurations. Combined throughput is 768 output tokens divided by the interval between the earlier request start and the later completion. This includes queueing and prompt processing. First-content times are sorted within each pair. The fixed-length test measured speed only.

Each engine then ran a new four-turn OpenCode session in a fresh Git working tree. Source files come from [TodoMVC JavaScript ES6](https://github.com/tastejs/todomvc/tree/ff43b02e59dfa604386bb382034b2cd07c2bcd8a/examples/javascript-es6). The tasks covered a real rendering mutation bug, search and filtering, two delegated changes to completion statistics and accessible labels, and a final progress display integration. The client used an attached OpenCode server, cached plugin dependencies, automatic pruning and compaction. The harness reran Node tests and independent checks after each turn. Browser behavior and web search were outside this test.

The per-turn times include CLI startup, agent tools and model calls but exclude engine startup, client provisioning and independent verification. Busy is wall time inside one or more proxy requests. Overlap measures the intersection of streaming intervals from the first to last token-bearing events, including tool deltas. A parent task event can arrive only after the subagent finishes. Parent tool counts exclude child tools. Total output includes child requests. Each session followed its own tool path, so a single faster task does not demonstrate a reliable coding speedup.

### Settings

Strata 0.2.35, Qwen CUDA 0.1.84, Qwen4 GSQ-RCO IQ3_XXS. Context 131,072, 4,096 output allowance, vision off, thinking requested off, INT8 KV, 8,192 resident KV tokens, prefill 6,144, direct PLE, route-tail skip 0, MTP on with spec 3. OpenCode 1.19.6, Node 22.17.0. All controls retained ordinary MTP. Batch MTP was selected with the engine's equivalent setting `--set STRATA_BATCH_MTP=1` alongside `--parallel 2`. This allows each active slot to verify a draft proposal. The engine logged two per-slot drafters sharing weights, using 88.3 MiB for their private state. The launcher displayed a generic single-request warning. The engine logs, batch proposal counts and measured overlapping streams confirmed concurrency.
