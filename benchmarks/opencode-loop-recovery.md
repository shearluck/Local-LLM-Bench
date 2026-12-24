# OpenCode tool-loop recovery

| Mode | Cases passed | Wall s | Output | Reasoning | All tok/s | Non-reasoning tok/s | Peak MiB |
| --- | --- | --- | --- | --- | --- | --- | --- |
| control | 3 | 1939.1 | 141638 | 54756 | 73.04 | 44.81 | 7833 |
| guard | 4 | 1406.15 | 108334 | 91149 | 77.04 | 12.22 | 7833 |

| Case | Mode | Initial /40 | Final /40 | Seconds | Reasoning | Tools | Shell | Warnings | Overrides | Finish calls | Exit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Cache expiry | guard | 39 | 40 | 331.873 | 23697 | 25 | 10 | 1 | 8 | 0 | 0 |
| Cache expiry | control | 38 | 39 | 750.112 | 12402 | 554 | 542 | 0 | 0 | 0 | 124 |
| Clean | control | 40 | 40 | 340.866 | 13172 | 35 | 24 | 0 | 0 | 0 | 0 |
| Clean | guard | 40 | 40 | 211.658 | 13379 | 22 | 9 | 2 | 2 | 0 | 0 |
| Revision ties | guard | 38 | 40 | 341.875 | 20408 | 24 | 6 | 0 | 9 | 0 | 0 |
| Revision ties | control | 38 | 40 | 378.434 | 14997 | 53 | 32 | 0 | 0 | 0 | 0 |
| Adjacent bookings | control | 35 | 40 | 469.686 | 14185 | 59 | 30 | 0 | 0 | 0 | 0 |
| Adjacent bookings | guard | 35 | 40 | 520.743 | 33665 | 37 | 12 | 1 | 16 | 0 | 0 |

## Findings

Guarded review fixed all three bugs and preserved the clean source. The control missed cache expiry and timed out. Every guarded workspace and the other three control workspaces passed all 40 checks on five additional validations of unchanged code. The cache control missed exact expiry five times and zero-TTL reuse once. These repetitions measure code stability, not independent generations.

The guard reduced total time by 27.5% and tool calls from 701 to 108 while using 66.5% more reasoning tokens. Cache expiry accounted for 418 seconds of the 533-second difference. Scheduling took 51 seconds longer with the guard. Four warnings fired, including two on clean code. No review reached forced tool removal. The benchmark combines warnings and reasoning overrides, so it cannot establish which caused the improvements. The next comparison should isolate verification overrides from warnings on repeated fixtures.

## Protocol

Fresh OpenCode 1.19.6 sessions reviewed identical workspaces on one RTX A4000, alternating which mode ran first. Each defect was seeded independently. The clean case had none. Forty hidden checks ran outside each session. One run per condition cannot isolate sampling, order or cache effects. The zero-TTL check is sensitive to clock timing. A case passes when the client finishes cleanly with the original smoke tests intact, all project tests passing and 40/40 hidden checks. Exit 124 means the 750-second review deadline expired. Timing includes CLI and tools but excludes setup and external validation. Tokens count completed model calls. Non-reasoning output includes tool calls.

The control stops enabling thinking once fewer than 4,096 tokens remain of a 16,384-token reasoning allowance. The guard uses that policy initially but permits overrides for recovery and test verification. An override is a thinking-enabled request the control rule would have disabled given the tokens spent so far. Each response can contain 4,096 tokens. The guard has no hard aggregate reasoning cap.

A new snapshot of JavaScript source and tests resets the stall count. First reads of distinct paths are exempt. After six stalled results the proxy requests reassessment and enables thinking. After eleven it asks for a fix or conclusion. Thinking stays on after a recognized TAP summary. At sixteen stalled or 48 total tool results it removes tool definitions and requests a final answer. Batched calls may cross a threshold. The heuristic can interrupt useful exploration and cannot ensure a fix. No hidden scores feed the proxy.

Strata 0.2.35, Qwen4-35B-A3B GSQ-RCO IQ3_XXS, one slot, MTP spec 3, INT8 KV, vision off, 131,072 context. These are short review tasks. Used plus reserved memory was sampled every 250 ms under a software 8 GiB budget.
