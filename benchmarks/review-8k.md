# Bounded reasoning for mandatory OpenCode review

| Mode | Cases passed | Wall s | Output | Reasoning | All tok/s | Non-reasoning tok/s | Peak MiB |
| --- | --- | --- | --- | --- | --- | --- | --- |
| bounded | 2 | 658.0 | 70409 | 24924 | 107.01 | 69.13 | 7633 |
| on | 4 | 1369.62 | 161548 | 125071 | 117.95 | 26.63 | 7843 |

| Case | Mode | Initial /40 | Final /40 | Seconds | Reasoning | Calls with thinking off | Node tests |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Cache expiry | bounded | 39 | 40 | 137.765 | 6225 | 30 | 25 |
| Cache expiry | on | 39 | 40 | 296.503 | 26449 | 0 | 35 |
| Clean | on | 40 | 40 | 271.75 | 23208 | 0 | 23 |
| Clean | bounded | 40 | 40 | 135.495 | 6249 | 22 | 27 |
| Revision ties | bounded | 38 | 38 | 95.734 | 6217 | 15 | 20 |
| Revision ties | on | 38 | 40 | 396.296 | 37684 | 0 | 7 |
| Adjacent bookings | on | 35 | 40 | 405.075 | 37730 | 0 | 20 |
| Adjacent bookings | bounded | 35 | 35 | 289.002 | 6233 | 30 | 2 |

## Findings

Bounded review used 52.0% less wall time and 80.1% fewer reasoning tokens across four cases. It fixed only cache expiry. The two remaining bugs failed the same two revision and five scheduling checks on all five additional runs of each final workspace. All other workspaces passed five reruns. These repetitions check stability of the generated code, not independent repair attempts.

All project tests passed even in the two unsuccessful bounded reviews. The bounded clean run added an unrequested safe-integer TTL check to cache.js. Always-on retained the clean source. Prefer always-on final review for correctness-sensitive tasks. This small experiment cannot establish an optimal budget.

## Method

Both modes received the same mandatory review instruction, without a screening step or defect hints. Each started from a fresh workspace with two passing smoke tests. Three independent changes allowed cache reuse at expiry, ignored later equal revisions, or excluded slots ending exactly when a booking starts. One workspace was clean. The zero-TTL cache check uses wall time and can vary even on identical buggy code. Forty hidden behavioral checks ran outside the agent session. A pass also requires the project tests, original smoke tests and clean CLI completion.

The proxy meters reasoning per workspace. Each call can generate 4,096 tokens. If fewer than 4,096 of the 8,192 reasoning tokens remain, the proxy disables thinking for subsequent calls while keeping the same output limit. This conservative rule leaves some budget unused. The control enables thinking on every request. Both have a 750-second CLI timeout per case.

One trial per case and mode on the same RTX A5000. First mode alternated by case. OpenCode 1.19.6, Strata 0.2.35, Qwen4-35B-A3B GSQ-RCO IQ3_XXS, vision off, MTP spec 3, INT8 KV, one slot, 131,072 context. These are short review tasks. Wall time includes model, tools and CLI overhead, excluding provisioning, server startup and independent scoring. Non-reasoning output includes tool calls. The 8 GiB budget is software configured. Peak GPU usage includes reserved memory sampled every 250 ms.
