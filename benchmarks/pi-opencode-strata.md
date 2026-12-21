# Pi and OpenCode on Qwen4-35B-A3B

Both clients passed all eight turns. Pi delivered 4.4% more output tokens per second end to end, but generated 10.3% more tokens per session. OpenCode finished 7.45 seconds sooner on average. Pi recorded both the shortest and longest sessions, so these runs give little evidence of a consistent winner.

The largest prompt reached 30,085 tokens across both clients. Performance near 128K, automatic compaction and behavior on a physical RTX 4060 remain untested in this comparison.

[Per-turn measurements](pi-opencode-strata.csv) use `pi` for Pi and `oc` for OpenCode. Both validation exit codes are zero on success. Sessions appear in execution order.

| Client | Pass | Mean wall s | Mean output tokens | End-to-end tok/s | Streaming tok/s | Peak input | Peak MiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Pi | 8/8 | 138.77 | 8619.0 | 62.11 | 91.93 | 27877 | 7617 |
| OpenCode | 8/8 | 131.32 | 7814.5 | 59.51 | 91.87 | 30085 | 7708 |

Rates pool both sessions per client. Two repetitions per client are descriptive only.

## Sessions

| Session | Pass | Wall s | Requests | Tool calls | Output tokens | End-to-end tok/s | Streaming tok/s | Peak input | Peak MiB | Final tests |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Pi A | 4/4 | 155.47 | 39 | 35 | 9435 | 60.69 | 90.95 | 27877 | 7617 | 43 |
| OpenCode A | 4/4 | 130.38 | 29 | 33 | 7730 | 59.29 | 91.36 | 30085 | 7617 | 37 |
| OpenCode B | 4/4 | 132.27 | 34 | 32 | 7899 | 59.72 | 92.38 | 29868 | 7708 | 35 |
| Pi B | 4/4 | 122.06 | 36 | 35 | 7803 | 63.93 | 93.14 | 22170 | 7617 | 34 |

## Turn results

| Session | Stage | Wall s | Output tokens | Tests | Independent checks | Turn |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| Pi A | 1 | 24.933 | 1158 | 4 | Pass | Pass |
| Pi A | 2 | 52.611 | 3391 | 17 | Pass | Pass |
| Pi A | 3 | 39.42 | 2462 | 31 | Pass | Pass |
| Pi A | 4 | 38.504 | 2424 | 43 | Pass | Pass |
| OpenCode A | 1 | 30.994 | 1387 | 4 | Pass | Pass |
| OpenCode A | 2 | 38.604 | 2406 | 14 | Pass | Pass |
| OpenCode A | 3 | 30.638 | 2140 | 28 | Pass | Pass |
| OpenCode A | 4 | 30.14 | 1797 | 37 | Pass | Pass |
| OpenCode B | 1 | 28.231 | 1252 | 3 | Pass | Pass |
| OpenCode B | 2 | 37.923 | 2608 | 15 | Pass | Pass |
| OpenCode B | 3 | 38.112 | 2431 | 27 | Pass | Pass |
| OpenCode B | 4 | 27.999 | 1608 | 35 | Pass | Pass |
| Pi B | 1 | 23.772 | 1296 | 4 | Pass | Pass |
| Pi B | 2 | 35.757 | 2401 | 12 | Pass | Pass |
| Pi B | 3 | 35.001 | 2320 | 26 | Pass | Pass |
| Pi B | 4 | 27.534 | 1786 | 34 | Pass | Pass |

## Method

- [Pi](https://pi.dev/) 1.10.0 via Node 22.22.0 in JSON print mode with a persisted session file. OpenCode 1.19.6 used its attached CLI with a local server already running. CLI startup counts each turn. Installation, server startup and independent validation are excluded.
- Each session starts from a fresh copy of the [TodoMVC JavaScript ES6 example](https://github.com/tastejs/todomvc/tree/ff43b02e59dfa604386bb382034b2cd07c2bcd8a/examples/javascript-es6). Four consecutive prompts cover rendering without mutation, filtered search, completion percentages and accessibility labels, then progress integration. No delegation or web tasks. Client tools and system prompts differ. The model server stays up between sessions, so cache state may vary.
- RunPod RTX 2000 Ada, software VRAM reservation targeting 8 GiB. Strata 0.2.35, GSQ-RCO IQ3_XXS, one slot, 131072 context, INT8 KV, vision off, MTP on (spec 3), 8,192 resident KV tokens, prefill 6,144, direct PLE, route tail skip 0. The local HTTP proxy requests thinking off and 4096 maximum output tokens per model call. VRAM is the maximum observed sum of used and driver-reserved memory sampled at 250 ms intervals during turns.
- End-to-end throughput divides server-reported completion tokens by total client time including prompts, tool execution and startup. Streaming throughput divides those tokens by summed first-to-last content or tool delta intervals. Both are estimates. Peak input is the largest single prompt including cached tokens. Context capacity and sustained full-context speed are separate questions.
- A pass requires CLI success, no reported agent or HTTP error, passing node --test with at least one test, and independent cumulative assertions in checks.mjs. Validation uses Node 22.17.0 for both. Test counts vary with generated code. No browser rendering or production build was scored.
