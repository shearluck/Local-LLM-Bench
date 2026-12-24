# Claude Code with Qwen4 on Strata

| Mode | Stages | Final checks | Seconds | Output | Reasoning | All tok/s | Non-reasoning tok/s | Peak input | Peak MiB |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| guard | 2/4 | 34/40 | 960.05 | 64779 | 27928 | 67.47 | 38.38 | 119295 | 7708 |
| on | 2/4 | 39/40 | 763.78 | 51980 | 17358 | 68.06 | 45.33 | 119218 | 7708 |

| Mode | Stage | Seconds | Checks | Tools | Denied | Warnings | Finish calls | Exit | Failed checks |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| guard | 1 | 389.123 | 10/10 | 51 | 8 | 2 | 0 | 0 | — |
| guard | 2 | 101.344 | 20/20 | 9 | 0 | 0 | 0 | 0 | — |
| guard | 3 | 336.836 | 26/30 | 29 | 1 | 0 | 0 | 0 | peak-distinct, peak-adjacent, peak-disjoint, peak-differential |
| guard | 4 | 132.748 | 34/40 | 29 | 1 | 0 | 0 | 0 | peak-distinct, peak-adjacent, peak-disjoint, peak-differential, planner-filters, planner-differential |
| on | 1 | 227.6 | 10/10 | 19 | 0 | 0 | 0 | 0 | — |
| on | 2 | 51.867 | 20/20 | 12 | 0 | 0 | 0 | 0 | — |
| on | 3 | 359.084 | 29/30 | 49 | 5 | 0 | 0 | 0 | peak-differential |
| on | 4 | 125.227 | 39/40 | 30 | 1 | 0 | 0 | 0 | peak-differential |

| Mode | Compactions | Recall | Native starts | Returned | Task overlap s | Reuse probes | Thinking on / calls | Overrides |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| guard | 1 | True | 2 | 2 | 277.993 | 5/5 | 108/108 | 0 |
| on | 1 | True | 2 | 2 | 302.839 | 5/5 | 93/93 | 0 |

## Findings

Always-on finished 196.27 seconds sooner and passed five more checks. Both sessions completed without timeouts. The guard issued two warnings in the cache stage. No stage reached the point where the 16K budget would disable thinking, so this trial measures guarded prompts and run variability. It does not demonstrate a benefit from switching thinking off or on again. Both sessions used two workers with distinct source edits and passed all five structural probes.

Repeated validation of each unchanged workspace reproduced the same failures five times. Guarded code returned objects instead of pairs for peak spans and pooled busy time across rooms. Always-on indexed a filtered ID list with original row indices. For example, in a window from 0 to 7, two excluded rows followed by two different bookings from 1 to 5 yielded a peak count of one instead of two.

## Method

Claude Code 2.1.355 was the client. A buffered local Messages adapter translated calls to Qwen4-35B-A3B GSQ-RCO IQ3_XXS on Strata 0.2.35. The RTX 2000 Ada had an 8 GiB software budget. Vision was off, MTP spec 3 on, INT8 KV, one slot, 131,072 context, 4,096 output tokens per request. Peaks include GPU used and reserved memory sampled every 250 ms.

One fresh session per mode, guarded first. Each session started with 3,040 synthetic archive rows. An 11% Claude Code auto-compaction override was used. Stages covered cache races, shared projection, delegated scheduling and planner integration. Stage three requested two concurrent native workers. Task overlap measures worker lifetimes, not simultaneous decoding. The final stage tested archive marker recall. The cumulative suite adds ten hidden checks each stage. Stage success also requires clean CLI completion, project tests including new tests, preserved smoke tests and model usage. Exit 124 is the 750-second stage deadline.

Always-on enabled thinking on every request. Guarded mode started each stage with 16,384 reasoning tokens shared across the parent and workers, switching off if fewer than 4,096 remained. Overrides allow extra reasoning for recovery and after recognized TAP test summaries. The proxy keyed stall counters by stage and first tool ID in the visible history. This is a heuristic and compaction may reset it. It tracks new source or test snapshots and exempts first reads of new files. It warns at six and eleven stalled results and removes tools at sixteen stalled or 48 total results. Thresholds apply between requests.

Elapsed times sum CLI turns including tool use and retries, excluding startup and external validation. Rates include tool calls and count completed upstream requests. In-flight output at timeouts may be missing. Single trials cannot isolate scheduling, ordering or sampling effects.
