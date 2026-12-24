# Conditional reasoning review in OpenCode

| Case | Initial /40 | Gate | Gate s | Full review s | Conditional /40 | Mandatory /40 |
| --- | --- | --- | --- | --- | --- | --- |
| Cache expiry | 38 | SKIP | 1.716 | 308.615 | 38 | 40 |
| Clean | 40 | SKIP | 1.996 | 51.721 | 40 | 40 |
| Revision ties | 38 | SKIP | 1.492 | 717.715 | 38 | 40 |
| Adjacent bookings | 35 | SKIP | 2.664 | 321.023 | 35 | 40 |

Across 4 cases, conditional review used 7.87 seconds versus 1399.07 seconds for mandatory review. The gate skipped all four cases, missing every seeded defect. Full review repaired all three and preserved the clean case. Each reviewed workspace passed all 40 checks five additional times without regeneration. The only correct skip saved 49.725 seconds. Keep reasoning-enabled review for correctness-sensitive work. Peak GPU usage during full reviews was 7835 MiB including reserved memory.

## Protocol

Each fresh workspace started from the reference library with two passing smoke tests. The clean case had no mutation. The other cases separately allowed a cache hit at exact expiry, ignored a later equal revision, or excluded a slot ending at the next booking. Forty external checks scored the code before and after each full review. The agent received no scores, mutation labels or expected fixes.

A single temperature-zero Strata request with thinking disabled read the requirements and all source files. Only an explicit SKIP bypasses review. A fresh OpenCode session with thinking enabled reviewed each workspace, including skipped cases for comparison. The reviewer received no gate output. The conditional score uses the initial code when skipped and the same reviewed code as mandatory otherwise. Times are reconstructed from measured gate and CLI calls. They exclude provisioning, OpenCode server startup and external scoring. These are short review tasks in a 131,072-token window, not a full long-context development session. One clean case and three mutations do not establish a general detection rate.

RTX A4000 with an 8 GiB software budget, Strata 0.2.35, IQ3_XXS Qwen4-35B-A3B GSQ-RCO, OpenCode 1.19.6, vision off, MTP spec 3, INT8 KV, one slot.
