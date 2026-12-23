# Adaptive thinking with a mandatory final review

The run met the 15-minute target with 40/40 in 11m 09s. Review added 66.4 seconds (11.0%) and 5,110 reasoning tokens. The implementation already passed all checks, so this trial does not establish whether review catches defects. Both native agents edited their assigned modules and ran sequentially. All five module reuse checks passed.

| Trial | Seconds | Hidden checks | Output | Reasoning | Total tok/s | Non-reasoning tok/s | Peak MiB |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Previous adaptive | 724.22 | 39/40 | 42663 | 24878 | 58.91 | 24.56 | 7704 |
| Previous always-on | 1216.71 | 40/40 | 91713 | 64413 | 75.38 | 22.44 | 7708 |
| Before review | 602.78 | 40/40 | 59879 | 31095 | 99.34 | 47.75 | 7843 |
| Including review | 669.18 | 40/40 | 67808 | 36205 | 101.33 | 47.23 | 7843 |

The two current rows measure the same OpenCode workspace before and after one additional review turn. The first four prompts and the adaptive policy are unchanged. The proxy forces thinking for the entire fifth turn. Hidden scores stay outside the agent session. Historical trials used an RTX 2000 Ada. The new run used an RTX A5000. Differences across GPUs and single generations limit speed comparisons.

| Stage | Seconds | Thinking on / requests | Reasoning tokens | Node tests | Hidden | Missed |
| --- | --- | --- | --- | --- | --- | --- |
| Cache | 108.386 | 6/12 | 2742 | 15 | 10/10 | — |
| Projection | 45.53 | 5/14 | 1280 | 28 | 20/20 | — |
| Scheduling | 377.584 | 24/47 | 23684 | 78 | 30/30 | — |
| Planner | 71.283 | 7/14 | 3389 | 92 | 40/40 | — |
| Review | 66.4 | 9/9 | 5110 | 92 | 40/40 | — |

The review emitted reasoning on 8 of 9 requests. Repeating the 40 hidden checks ten times on the same final code gave these failure counts per check — none. These repetitions measure stability of the generated code.

## Execution

OpenCode 1.19.6 and Strata 0.2.35 ran Qwen4-35B-A3B GSQ-RCO IQ3_XXS with a software budget of 8 GiB, vision off, MTP on, spec 3, INT8 KV, resident 8192, prefill 6144, direct PLE, route tail skip 0, one slot and 4096 output tokens per call. Peak observed input reached 119,637 tokens within a 131,072-token window. The first prompt includes a synthetic archive. OpenCode compacted 1 time(s) with a 20,480-token reserve. Final marker recall was True. Native children numbered 2 with 0 seconds of task overlap.

Time includes client, tools and model calls, excluding pod startup and external scoring. Output includes tool calls. GPU samples sum used and reserved memory every 250 ms during turns. The hardware has more than 8 GiB. The target is 40/40 within 900 seconds.
