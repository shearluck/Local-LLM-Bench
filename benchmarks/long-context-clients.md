# Long-context TodoMVC with Qwen4 and Strata

| Client | Pass | Time s | Output | End-to-end tok/s | Stream tok/s | ≥100K stream tok/s | Peak input | Peak MiB | Recall |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Pi | 4/4 | 174.79 | 8332 | 47.67 | 140.27 | 125.61 | 122296 | 7654 | True |
| OpenCode | 2/4 | 341.07 | 21473 | 62.96 | 168.67 | 114.74 | 118767 | 7819 | True |
| Claude Code 55% | 0/4 | 134.44 | 8775 | 65.27 | 142.68 | 142.8 | 129647 | 7654 | False |
| Claude Code 11% | 4/4 | 162.32 | 12536 | 77.23 | 139.83 | 126.57 | 119436 | 7654 | True |

## Observations

| Client | Native compaction evidence | Input before → after | Summary call time |
|---|---|---:|---:|
| Pi | Persisted compaction entry, stage 2 | 122,296 peak → 9,717 | 34.92 s |
| OpenCode | Compaction part and summary message, stage 1 | 118,767 peak → 7,034 | 35.74 s |
| Claude Code 55% | No boundary | Nine HTTP 400 responses | — |
| Claude Code 11% | Compact boundary, stage 1 | 119,436 → 8,672 | 19.21 s |

Claude Code reported 1,000,000 tokens for the unrecognized Qwen model. With the initial 55% override, nine attempts in stages 1, 2 and 4 hit the server limit at 130,282–130,615 input tokens. Peak input in the tables includes only successful requests with reported usage. Failed calls count toward elapsed time. Missing usage is shown as zero or None. The fresh 11% retry targeted approximately 110K on that specific client setup. Future configurations should verify the reported context window first.

OpenCode's label worker made 115 tool calls without editing. The operator stopped that worker after repeated status and test commands. Its CLI exited zero but the session reported an error. The final prompt assumed both workers completed, so it did not request a repair. All other cumulative assertions passed when tested separately without the two label checks. Failed trial durations are time spent, not valid completion times.

The benchmark measures performance on synthetic history with a cold or partially cached first prompt. Subsequent requests may reuse the prefix and summary requests can use a different prefix. Rates at long context are based on relatively few calls. These data do not establish sustained 128K speed or physical RTX 4060 performance.

## Concurrent child sessions

| Client | Time s | Worker overlap s | HTTP overlap s | Stream overlap s | Output | Combined tok/s | CLI exits with status 0 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Pi | 47.861 | 30.845 | 29.536 | 0 | 3036 | 63.43 | 2 |
| OpenCode | 139.036 | 39.256 | 36.244 | 0 | 7461 | 53.66 | 2 |
| Claude Code 55% | 46.22 | 45.12 | 42.465 | 0 | 3972 | 85.94 | 2 |
| Claude Code 11% | 45.589 | 41.816 | 40.393 | 0 | 3899 | 85.53 | 2 |

## Turn measurements

| Client | Stage | Time s | First delta s | First input | Peak input | Last input | ≥100K calls | Output | Tests | Pass |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Pi | 1 | 44.621 | 32.35 | 114029 | 119599 | 119599 | 7 | 911 | 3 | True |
| Pi | 2 | 61.976 | 1.098 | 119807 | 122296 | 13807 | 3 | 2527 | 13 | True |
| Pi | 3 | 47.861 | 1.824 | 1502 | 17680 | 17680 | 0 | 3036 | 25 | True |
| Pi | 4 | 20.334 | 1.5 | 14051 | 22459 | 22459 | 0 | 1858 | 36 | True |
| OpenCode | 1 | 96.812 | 37.26 | 118767 | 118767 | 12142 | 2 | 2267 | 5 | True |
| OpenCode | 2 | 67.019 | 1.293 | 12341 | 33391 | 33391 | 0 | 7879 | 17 | True |
| OpenCode | 3 | 139.036 | 2.662 | 6225 | 55674 | 55674 | 0 | 7461 | 27 | False |
| OpenCode | 4 | 38.207 | 1.999 | 33641 | 44966 | 44966 | 0 | 3866 | 42 | False |
| Claude Code 55% | 1 | 87.032 | 34.598 | 117394 | 129647 | None | 32 | 4803 | 7 | False |
| Claude Code 55% | 2 | 0.617 | None | None | 0 | None | 0 | 0 | 7 | False |
| Claude Code 55% | 3 | 46.22 | 1.807 | 4874 | 15114 | 15114 | 0 | 3972 | 23 | False |
| Claude Code 55% | 4 | 0.566 | None | None | 0 | None | 0 | 0 | 23 | False |
| Claude Code 11% | 1 | 77.965 | 32.634 | 117395 | 119436 | 12581 | 3 | 4561 | 5 | True |
| Claude Code 11% | 2 | 19.411 | 0.645 | 12785 | 19693 | 19693 | 0 | 1971 | 15 | True |
| Claude Code 11% | 3 | 45.589 | 1.62 | 4882 | 14200 | 14200 | 0 | 3899 | 32 | True |
| Claude Code 11% | 4 | 19.36 | 0.901 | 19940 | 22692 | 22692 | 0 | 2105 | 39 | True |

## Method

One fresh TodoMVC JavaScript ES6 repository per client, using [the same source](https://github.com/tastejs/todomvc/tree/ff43b02e59dfa604386bb382034b2cd07c2bcd8a/examples/javascript-es6) and four cumulative checks. One trial per configuration. Each primary session starts with 3040 synthetic catalog rows via stdin, fixes rendering, adds filtered search, and resumes for progress integration after two workers implement percentage and accessibility features. The final turn asks for the original verification word in a separate file. Recall tests a single detail. It does not establish complete summary fidelity.

The harness launches two independent child CLI sessions simultaneously for stage 3, sharing the repository and owning disjoint files. Workers start with fresh context. This controls dispatch timing across clients and does not test autonomous delegation. Worker overlap measures simultaneous processes, HTTP overlap measures outstanding requests, and stream overlap measures concurrent response deltas.

RunPod RTX 4000 Ada, software reservation targeting 8 GiB, Strata 0.2.35, Qwen4-35B-A3B GSQ-RCO IQ3_XXS, context 131072, one slot, MTP spec 3, INT8 KV, resident 8192, prefill 6144, direct PLE, route tail skip 0, vision off. The proxy requests thinking off and caps output at 4096 per call. Peak MiB includes driver-reserved memory sampled every 250 ms during turns.

Claude Code 2.1.355 uses a buffered local Messages adapter and CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=55 and then 11 on a separate retry. Pi 1.10.0 has 20480 reserve tokens and 8000 recent tokens. OpenCode 1.19.6 uses a running server, auto compaction, pruning and a 20480-token reserve. Client policies, prompts and permissions differ. The model server stays up, so cache reuse varies.

Times sum CLI durations, including tools and automatic summaries inside turns. Startup of the model and OpenCode server and independent validation are excluded. End-to-end rate uses all completion tokens over CLI time. Streaming estimates use summed first-to-last delta times upstream of the adapter. The ≥100K subset includes only requests with at least 100000 prompt tokens including cached input. A stage passes when client and HTTP checks, generated Node tests and independent assertions all pass. Recall is scored separately. No browser build or web search.

[Per-turn CSV](long-context-clients.csv) uses cc for Claude Code, pi for Pi and oc for OpenCode. L marks the first trial and R the Claude Code retry. Recall is scored on stage 4. Times are in seconds. Peak is measured in MiB. Checks, tests and exit are exit codes with zero indicating success.
