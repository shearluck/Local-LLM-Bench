# Claude Code, Pi and OpenCode on Qwen4-35B-A3B

| Client | Pass | Mean wall s | Mean output tokens | End-to-end tok/s | Streaming tok/s | Peak input | Peak MiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Claude Code | 8/8 | 107.87 | 10290.0 | 95.40 | 127.22 | 33093 | 7653 |
| Pi | 8/8 | 83.2 | 8631.5 | 103.74 | 133.08 | 24793 | 7653 |
| OpenCode | 8/8 | 109.35 | 10185.0 | 93.14 | 129.50 | 46275 | 7841 |

Rates pool both sessions per client. Two repetitions per client are descriptive only. Sessions are in execution order.

## Interpretation

Pi had the shortest mean time. Claude Code and OpenCode finished within 1.5 seconds of each other on average, much less than their run-to-run variation. All 24 stages passed. These are client and adapter measurements on one GPU, with no hosted Claude inference. The largest Claude Code prompt was 33,093 tokens. This test does not establish speed at 128K or on a physical RTX 4060.

Claude Code recorded seven Bash denials in A and three in B. The first session left a temporary test/inspect.mjs file after denied cleanup. Functional checks do not score repository cleanliness. Denials were captured only for Claude Code. Counts of tool calls include attempted calls. An initial one-turn pilot was excluded after a logging error. A fresh repository and session were used for the restart on the warm server.

## Sessions

| Session | Pass | Wall s | Requests | Tool calls | Output tokens | End-to-end tok/s | Streaming tok/s | Peak input | Peak MiB | Final tests |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Claude Code A | 4/4 | 92.10 | 43 | 46 | 8820 | 95.76 | 127.09 | 25990 | 7653 | 31 |
| Pi A | 4/4 | 83.61 | 32 | 30 | 8611 | 103.00 | 130.50 | 23090 | 7653 | 45 |
| OpenCode A | 4/4 | 145.38 | 57 | 56 | 14062 | 96.72 | 131.55 | 46275 | 7841 | 60 |
| OpenCode B | 4/4 | 73.32 | 33 | 32 | 6308 | 86.04 | 125.16 | 24458 | 7653 | 30 |
| Pi B | 4/4 | 82.79 | 36 | 35 | 8652 | 104.50 | 135.75 | 24793 | 7653 | 31 |
| Claude Code B | 4/4 | 123.63 | 61 | 63 | 11760 | 95.12 | 127.32 | 33093 | 7653 | 35 |

## Turn results

| Session | Stage | Wall s | Output tokens | Tests | Independent checks | Turn |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| Claude Code A | 1 | 16.552 | 1435 | 5 | Pass | Pass |
| Claude Code A | 2 | 26.612 | 2732 | 15 | Pass | Pass |
| Claude Code A | 3 | 35.496 | 3331 | 26 | Pass | Pass |
| Claude Code A | 4 | 13.443 | 1322 | 31 | Pass | Pass |
| Pi A | 1 | 14.398 | 1229 | 5 | Pass | Pass |
| Pi A | 2 | 26.732 | 2840 | 15 | Pass | Pass |
| Pi A | 3 | 23.016 | 2472 | 31 | Pass | Pass |
| Pi A | 4 | 19.46 | 2070 | 45 | Pass | Pass |
| OpenCode A | 1 | 32.139 | 2533 | 4 | Pass | Pass |
| OpenCode A | 2 | 34.847 | 3432 | 20 | Pass | Pass |
| OpenCode A | 3 | 40.148 | 4337 | 41 | Pass | Pass |
| OpenCode A | 4 | 38.25 | 3760 | 60 | Pass | Pass |
| OpenCode B | 1 | 18.556 | 1194 | 3 | Pass | Pass |
| OpenCode B | 2 | 18.102 | 1728 | 11 | Pass | Pass |
| OpenCode B | 3 | 19.759 | 1810 | 22 | Pass | Pass |
| OpenCode B | 4 | 16.9 | 1576 | 30 | Pass | Pass |
| Pi B | 1 | 14.295 | 1340 | 4 | Pass | Pass |
| Pi B | 2 | 31.837 | 3308 | 11 | Pass | Pass |
| Pi B | 3 | 19.959 | 2202 | 22 | Pass | Pass |
| Pi B | 4 | 16.702 | 1802 | 31 | Pass | Pass |
| Claude Code B | 1 | 19.958 | 1775 | 5 | Pass | Pass |
| Claude Code B | 2 | 58.742 | 5394 | 15 | Pass | Pass |
| Claude Code B | 3 | 21.468 | 2307 | 29 | Pass | Pass |
| Claude Code B | 4 | 23.463 | 2284 | 35 | Pass | Pass |

## Method

- Claude Code 2.1.355 ran in print mode with a resumed session. A local adapter translated Anthropic Messages requests to OpenAI chat completions, with Qwen for all generation. It buffered each response before sending tool calls or text to Claude Code. Streaming speeds are measured upstream of the adapter. The CLI treated Qwen as an unrecognized model. The available tools were Read, Edit, Write, Glob, Grep and Bash with node --test allowed. Adapter behavior and tool permissions can affect results.
- [Pi](https://pi.dev/) 1.10.0 via Node 22.22.0 in JSON print mode with a persisted session file. OpenCode 1.19.6 used its attached CLI with a local server already running. CLI startup counts each turn. Installation, server startup and independent validation are excluded.
- Each session starts from a fresh copy of the [TodoMVC JavaScript ES6 example](https://github.com/tastejs/todomvc/tree/ff43b02e59dfa604386bb382034b2cd07c2bcd8a/examples/javascript-es6). Four consecutive prompts cover rendering without mutation, filtered search, completion percentages and accessibility labels, then progress integration. No delegation or web tasks. Client tools and system prompts differ. The model server stays up between sessions, so cache state may vary.
- RunPod RTX A4500, software VRAM reservation targeting 8 GiB. Strata 0.2.35, GSQ-RCO IQ3_XXS, one slot, 131072 context, INT8 KV, vision off, MTP on (spec 3), 8192 resident KV tokens, prefill 6144, direct PLE, route tail skip 0. The local HTTP proxy requests thinking off and 4096 maximum output tokens per model call. VRAM is the maximum observed sum of used and driver-reserved memory sampled at 250 ms intervals during turns.
- End-to-end throughput divides server-reported completion tokens by total client time including prompts, tool execution and startup. Streaming throughput divides those tokens by summed first-to-last content or tool delta intervals. Both are estimates. Peak input is the largest single prompt including cached tokens. Context capacity and sustained full-context speed are separate questions.
- A pass requires CLI success, no reported agent or HTTP error, passing node --test with at least one test, and independent cumulative assertions in checks.mjs. Validation uses Node 22.17.0 for both. Test counts vary with generated code. No browser rendering or production build was scored.

[Per-turn CSV](claude-code-strata.csv) uses cc for Claude Code, pi for Pi and oc for OpenCode. A and B identify repeats. Times are in seconds. Peak is measured in MiB. Checks, tests and exit are exit codes with zero indicating success.
