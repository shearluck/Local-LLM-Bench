# Bounded reasoning for mandatory OpenCode review

| Mode | Cases passed | Wall s | Output | Reasoning | All tok/s | Non-reasoning tok/s | Peak MiB |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 16K | 2 | 2316.42 | 153108 | 54542 | 66.1 | 42.55 | 7819 |
| 32K | 2 | 2479.97 | 140222 | 102817 | 56.54 | 15.08 | 7819 |

| Case | Mode | Initial /40 | Final /40 | Seconds | Reasoning | Calls with thinking off | Tools | Shell | Node tests | Exit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Cache expiry | 16K | 38 | 38 | 750.359 | 13105 | 90 | 110 | 99 | 2 | 124 |
| Cache expiry | 32K | 38 | 40 | 597.112 | 18004 | 0 | 33 | 12 | 24 | 0 |
| Clean | 32K | 40 | 40 | 750.075 | 24393 | 0 | 27 | 14 | 2 | 124 |
| Clean | 16K | 40 | 40 | 518.013 | 12943 | 39 | 72 | 39 | 48 | 0 |
| Revision ties | 16K | 38 | 38 | 750.373 | 14227 | 262 | 284 | 276 | 2 | 124 |
| Revision ties | 32K | 38 | 38 | 750.339 | 29854 | 10 | 47 | 22 | 2 | 124 |
| Adjacent bookings | 32K | 35 | 40 | 382.447 | 30566 | 6 | 38 | 21 | 26 | 0 |
| Adjacent bookings | 16K | 35 | 40 | 297.671 | 14267 | 34 | 77 | 59 | 28 | 0 |

## Findings

32K repaired cache expiry and adjacent bookings. 16K repaired adjacent bookings alone. Both missed equal-revision ordering. Both clean workspaces retained the original source and passed all 40 checks, but the 32K clean review timed out. Both budgets therefore completed two of four cases successfully. The reported wall totals include two timeouts per mode.

Five extra validations of each unchanged workspace confirmed every successful repair and both clean scores. Both revision cases missed the same two checks five times. Exact expiry failed all five times at 16K and the timing-sensitive zero-TTL check failed three times. These repetitions measure code stability rather than independent agent performance.

The 16K revision review issued 276 shell calls and made 262 model requests with thinking disabled. A reasoning cap alone does not constrain tool use. Keep always-on reasoning for high-stakes final review pending further tests with a separate limit on repetitive tool calls.

## Historical results

The earlier RTX A5000 ran the same tasks. With an 8,192-token budget, it repaired one of three defects in 658.0 seconds across all four cases. Always-on repaired all three in 1,369.62 seconds. Both passed all clean-case checks. The changed GPU and single generation per condition prevent attributing differences in speed or correctness solely to budget.

## Method

Both modes received the same mandatory review instruction, without a screening step or defect hints. Each started from a fresh workspace with two passing smoke tests. Three independent changes allowed cache reuse at expiry, ignored later equal revisions, or excluded slots ending exactly when a booking starts. One workspace was clean. The zero-TTL cache check uses wall time and can vary even on identical buggy code. Forty hidden behavioral checks ran outside the agent session. A pass also requires the project tests, original smoke tests and clean CLI completion.

The proxy meters reasoning per workspace. Each call can generate 4,096 tokens. If fewer than 4,096 of the 16,384 or 32,768 reasoning tokens remain, the proxy disables thinking for subsequent calls while keeping the same output limit. This conservative rule leaves some budget unused. Both have a 750-second CLI timeout per case. Exit 124 means timeout. Reported output and reasoning counts include completed model calls only. Interrupted calls may consume additional tokens.

One trial per case and mode on the same RTX 4000 Ada. First mode alternated by case. OpenCode 1.19.6, Strata 0.2.35, Qwen4-35B-A3B GSQ-RCO IQ3_XXS, vision off, MTP spec 3, INT8 KV, one slot, 131,072 context. These are short review tasks. Wall time includes model, tools and CLI overhead, excluding provisioning, server startup and independent scoring. Non-reasoning output includes tool calls. The 8 GiB budget is software configured. Peak GPU usage includes reserved memory sampled every 250 ms.
