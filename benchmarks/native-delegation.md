# Native delegation on Strata

| Client and slots | Pass | Time s | Output | End-to-end tok/s | Stream tok/s | Peak input | Peak MiB | Recall |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| OpenCode 1 | 4/4 | 328.99 | 8615 | 26.19 | 69.81 | 119634 | 7667 | True |
| OpenCode 2 | 4/4 | 584.25 | 11784 | 20.17 | 32.31 | 119634 | 7801 | True |
| Claude Code 2 | 4/4 | 759.91 | 23575 | 31.02 | 37.96 | 119224 | 7845 | True |
| Claude Code 1 | 4/4 | 415.19 | 13938 | 33.57 | 59.25 | 119035 | 7667 | True |

## Stage 3 with native delegation

| Client and slots | Calls | Returned OK | Time s | Native overlap s | HTTP overlap s | Stream overlap s | Output | Combined tok/s | Checks pass |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| OpenCode 1 | 2 | 2 | 69.264 | 40.679 | 41.669 | 0 | 2980 | 43.02 | True |
| OpenCode 2 | 2 | 2 | 162.276 | 78.641 | 111.377 | 65.539 | 3886 | 23.95 | True |
| Claude Code 2 | 2 | 2 | 284.715 | 166.846 | 164.04 | 99.387 | 8274 | 29.06 | True |
| Claude Code 1 | 2 | 2 | 167.715 | 91.664 | 90.109 | 0 | 6530 | 38.94 | True |

## Findings

Use one Strata slot for these coding sessions. Two slots enabled concurrent generation but reduced combined delegation throughput by 44% in OpenCode and 25% in Claude Code. The two-slot sessions also generated more tokens, so elapsed time differences cannot be attributed to serving settings alone. The trials do not isolate batch MTP from the slot count.

All 16 stages of the four complete trials passed. Each session compacted once and recovered the verification word. Child records confirm separate model.js and template.js changes by two native workers in every completed trial. Claude Code reported one permission denial across the one-slot repeat and six during two-slot delegation. The two-slot engine logged two drafters and accepted 3,858 of 4,200 batch proposals. All peak memory samples were below 8 GiB. This GPU is a proxy for the target RTX 4060.

## Design

Each client gets a fresh copy of the [TodoMVC ES6 example](https://github.com/tastejs/todomvc/tree/ff43b02e59dfa604386bb382034b2cd07c2bcd8a/examples/javascript-es6) for each setting. The harness sends four prompts to the same parent session. An initial synthetic archive with 3,040 records exercises auto-compaction. The agent fixes rendering, implements search, delegates two independent changes, then integrates progress and recalls a verification word. Independent Node assertions and generated tests run after each stage. Recall is scored separately.

The third prompt requests two simultaneous native tool calls. One child owns completion percentages and the other owns accessible labels, with disjoint files and tests. The harness launches no child processes on behalf of the parent. Claude Code 2.1.355 gets a foreground coder role via its Agent tool, with six tools and no recursive delegation. OpenCode 1.19.6 uses its general agent via task. Pi 1.10.0 requires an extension for delegation and is excluded. Claude Code uses the local buffered Messages adapter and an 11% auto-compaction override. OpenCode uses its attached CLI with pruning and 20,480 tokens reserved.

RunPod RTX A4000 with an 8 GiB software budget. Strata 0.2.35 serves Qwen4-35B-A3B GSQ-RCO IQ3_XXS, context 131072, MTP spec 3, INT8 KV with 8192 resident tokens, prefill 6144, direct PLE, route tail skip 0, vision and thinking off, 4096 maximum output per call. One slot uses standard MTP. Two slots use STRATA_BATCH_MTP=1. Execution order is shown above. The server restarts when switching slot settings. Peak MiB sums used and driver-reserved VRAM sampled at 250 ms during turns.

Time includes CLI startup, prefill, compaction, generation and tool execution, excluding server startup and independent checks. End-to-end rates divide completion tokens by elapsed client time. Stream rates divide them by summed first-to-last content or tool delta intervals upstream of any adapter. Native overlap uses Claude task events or OpenCode task intervals. HTTP overlap includes queueing. Stream overlap measures concurrent response intervals. Tool success alone does not prove correct edits. One trial per setting gives descriptive results only.

[Per-turn measurements](native-delegation.csv)

## Interrupted run

The first Claude Code one-slot attempt (cc1) stopped because the harness tried to parse a string status message as structured data after stage 3. Its first two measured turns remain in the CSV. The two native children made the two source changes, returned successfully and overlapped for 85.47 s. Request intervals overlapped for 83.97 s, with 0 s of stream overlap. Independent tests and assertions passed. The third turn generated 6,370 tokens and took approximately 133.79 s, estimated from the last CLI log write. Both tables exclude this incomplete session. The corrected one-slot retry is cc1b. The run order started with the interrupted attempt, followed by OpenCode on one and two slots, Claude Code on two slots and the Claude Code retry.

CSV arm prefixes identify clients (cc or oc), followed by the slot count. The errors, checks and tests columns use zero for success. Tasks and completed count parent delegation calls and successful tool returns. A successful return does not guarantee a correct edit.
