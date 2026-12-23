# Adaptive thinking in OpenCode

| Client and thinking | Stages | Final hidden | Time s | Output | Reasoning | All tok/s | Non-reasoning tok/s | Peak input | Peak MiB | Recall |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| OpenCode adaptive | 0/4 | 39/40 | 724.22 | 42663 | 24878 | 58.91 | 24.56 | 119637 | 7704 | True |
| OpenCode on | 4/4 | 40/40 | 1216.71 | 91713 | 64413 | 75.38 | 22.44 | 119637 | 7708 | True |

## Findings

Adaptive took 40.5% less wall time and used 61.4% fewer reasoning tokens. It enabled reasoning for 22 of 53 requests. Both sessions passed the final project tests, but adaptive missed the expiry boundary. The generated cache used `now() <= hit.until` despite the exclusive expiry requirement. Every cumulative stage included this check, explaining the 0/4 stage score.

Ten additional runs of the hidden suite on each unchanged final workspace found 10 exact-expiry failures and five zero-TTL failures for adaptive. Always-on passed all 40 checks every time. These are repeated validations of the same code, not independent generations.

Adaptive child tasks overlapped for 210.5 seconds while always-on ran them sequentially. Both workers returned in each trial. The edit/write audit confirmed both adaptive source edits and only free.js for always-on. The other source file appeared in child shell commands with redirection, so the audit cannot conclusively attribute it. Timing differences include scheduling and generated workload differences.

The [follow-up review experiment](opencode-review.md) tested a mandatory review turn on another GPU.

## Four cumulative tasks

The tasks cover cache races, shared event projection, two delegated scheduling modules and planner integration. The hidden suite grows by ten checks per stage. Final coverage is 40 distinct checks. Each stage must also finish cleanly, pass the project tests, preserve the smoke tests and report model usage. Recall tests retention of a marker from the initial synthetic archive.

| Trial | Stage | Time s | Output | Reasoning | Limit stops | Node tests | Cumulative hidden | Failed checks |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| OpenCode adaptive | 1 | 204.409 | 6251 | 2586 | 0 | 15 | 8/10 | cache-dedupe, cache-resolution-ttl |
| OpenCode adaptive | 2 | 76.397 | 5924 | 3089 | 0 | 34 | 19/20 | cache-resolution-ttl |
| OpenCode adaptive | 3 | 320.484 | 22429 | 14619 | 0 | 64 | 28/30 | cache-dedupe, cache-resolution-ttl |
| OpenCode adaptive | 4 | 122.93 | 8059 | 4584 | 0 | 74 | 39/40 | cache-resolution-ttl |
| OpenCode on | 1 | 324.005 | 21132 | 15615 | 2 | 16 | 10/10 | — |
| OpenCode on | 2 | 156.142 | 12370 | 9245 | 0 | 36 | 20/20 | — |
| OpenCode on | 3 | 471.107 | 37442 | 24365 | 4 | 68 | 30/30 | — |
| OpenCode on | 4 | 265.458 | 20769 | 15188 | 2 | 81 | 40/40 | — |

## Native delegation and structural checks

| Trial | Compactions | Native children | Returned OK | Delegation s | Child overlap s | Reuse probes |
| --- | --- | --- | --- | --- | --- | --- |
| OpenCode adaptive | 1 | 2 | 2 | 320.484 | 210.516 | 5/5 |
| OpenCode on | 1 | 2 | 2 | 471.107 | 0 | 5/5 |

Overlap measures simultaneous task tool lifetimes. The server has one inference slot. The reuse probes check that board and stats use project and that the planner uses project, createCache and freeStarts.

## Request routing

| Mode | Route | Requests | Thinking enabled | Output | Reasoning |
| --- | --- | --- | --- | --- | --- |
| OpenCode adaptive | after_edit | 22 | 0 | 9806 | 0 |
| OpenCode adaptive | analysis | 7 | 7 | 10766 | 9502 |
| OpenCode adaptive | debug | 6 | 6 | 9630 | 7039 |
| OpenCode adaptive | handoff | 1 | 1 | 248 | 143 |
| OpenCode adaptive | planning | 8 | 8 | 10998 | 8194 |
| OpenCode adaptive | routine | 4 | 0 | 598 | 0 |
| OpenCode adaptive | verified | 5 | 0 | 617 | 0 |
| OpenCode on | fixed | 62 | 62 | 91713 | 64413 |

The proxy decides before generation. It enables reasoning for new prompts, failure signals, delegated results, unknown tools and substantive reads or shell results of at least 800 characters. It disables reasoning after shorter routine results, successful writes and passing test summaries. A tool result can be an imperfect predictor of what the model needs to do next. Requests with reasoning detected while disabled totaled 0. The bundled tokenizer provided fallback reasoning counts on 0 requests.

## Method

One adaptive session followed by one fixed-on session with fresh working directories on the same RTX 2000 Ada. Both used OpenCode 1.19.6, Strata 0.2.35, Qwen4-35B-A3B GSQ-RCO IQ3_XXS, a 131,072-token window, auto-compaction with 20,480 tokens reserved, vision disabled, MTP spec 3, INT8 KV, 8,192 resident tokens, prefill 6,144, direct PLE I/O, route tail skip 0 and a 4,096-token generation limit per request. Each first prompt includes 3,040 synthetic catalog rows. The CLI deadline is 750 seconds per stage.

Wall time sums CLI turns including model, tool and client overhead. It excludes startup and independent scoring. Output includes reasoning and tool calls. The non-reasoning rate subtracts reasoning tokens and includes tool calls. Peak GPU memory adds used and reserved memory sampled every 250 ms during turns. The 8 GiB budget is software configured. The GPU has additional physical memory. These results cannot establish RTX 4060 speeds or isolate order, caching and sampling effects.
