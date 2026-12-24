# OpenCode and Pi on Qwen4 with Strata

| Mode | Stages | Final checks | Seconds | Output | Reasoning | All tok/s | Non-reasoning tok/s | Peak input | Peak MiB |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| OpenCode on | 3/4 | 40/40 | 1635.57 | 114301 | 86148 | 69.88 | 17.21 | 119637 | 7708 |
| OpenCode guard | 2/4 | 39/40 | 1261.55 | 90146 | 52186 | 71.46 | 30.09 | 119637 | 7708 |
| Pi on | 4/4 | 40/40 | 1493.97 | 72018 | 46708 | 48.21 | 16.94 | 119639 | 7840 |
| Pi guard | 4/4 | 40/40 | 1226.41 | 67778 | 44502 | 55.27 | 18.98 | 122463 | 7840 |

| Mode | Stage | Seconds | Checks | Parent tools | Limit stops | Warnings | Finish calls | Exit | Failed checks |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| OpenCode on | 1 | 394.571 | 10/10 | 18 | 1 | 0 | 0 | 0 | — |
| OpenCode on | 2 | 237.259 | 20/20 | 12 | 1 | 0 | 0 | 0 | — |
| OpenCode on | 3 | 750.067 | 30/30 | 2 | 3 | 0 | 0 | 124 | — |
| OpenCode on | 4 | 253.668 | 40/40 | 13 | 1 | 0 | 0 | 0 | — |
| OpenCode guard | 1 | 268.581 | 10/10 | 20 | 0 | 0 | 0 | 0 | — |
| OpenCode guard | 2 | 113.205 | 20/20 | 12 | 0 | 0 | 0 | 0 | — |
| OpenCode guard | 3 | 627.997 | 29/30 | 6 | 1 | 0 | 0 | 0 | peak-differential |
| OpenCode guard | 4 | 251.77 | 39/40 | 18 | 1 | 0 | 0 | 0 | peak-differential |
| Pi on | 1 | 385.264 | 10/10 | 18 | 1 | 0 | 0 | 0 | — |
| Pi on | 2 | 222.199 | 20/20 | 12 | 0 | 0 | 0 | 0 | — |
| Pi on | 3 | 578.358 | 30/30 | 7 | 1 | 0 | 0 | 0 | — |
| Pi on | 4 | 308.149 | 40/40 | 11 | 1 | 0 | 0 | 0 | — |
| Pi guard | 1 | 204.913 | 10/10 | 13 | 0 | 0 | 0 | 0 | — |
| Pi guard | 2 | 217.091 | 20/20 | 17 | 0 | 0 | 0 | 0 | — |
| Pi guard | 3 | 388.231 | 30/30 | 2 | 0 | 0 | 0 | 0 | — |
| Pi guard | 4 | 416.178 | 40/40 | 18 | 0 | 1 | 0 | 0 | — |

| Mode | Compactions | Recall | Workers | Returned | Task overlap s | Reuse probes | Thinking on / calls | Overrides |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| OpenCode on | 1 | True | 2 | 1 | 467.074 | 5/5 | 63/63 | 0 |
| OpenCode guard | 1 | True | 2 | 2 | 535.367 | 5/5 | 84/92 | 23 |
| Pi on | 1 | True | 2 | 2 | 377.655 | 5/5 | 61/61 | 0 |
| Pi guard | 1 | False | 2 | 2 | 323.648 | 5/5 | 69/69 | 6 |

## Findings

Pi always-on was the only session to pass all code checks, finish every stage on time, return both workers and write the correct archive marker. The guarded Pi session took 17.9% less time but did not create the marker file. This is a failure of the requested recall action. It does not establish why the file was absent. The marker is scored separately from the code stage totals. Pi guarded mode kept thinking on for every request, including six overrides.

OpenCode always-on timed out during scheduling despite passing the hidden checks. Both workers edited their assigned files, but one task was interrupted. OpenCode guarded mode took 22.9% less time and finished without timeouts but missed the peak scheduling differential check. That failure repeated on five additional validations of its unchanged final code. The other three workspaces passed all 40 checks on each of five reruns. Reruns measure stability, not independent generations.

## Method

Concurrent RunPod instances ran OpenCode 1.19.6 on an RTX 2000 Ada and Pi 1.10.0 on an RTX A4500. Different hardware, clients, prompts and a single trial per condition limit comparisons. The clients used separate Strata 0.2.35 servers, Qwen4-35B-A3B GSQ-RCO IQ3_XXS, vision off, MTP spec 3, INT8 KV, one slot, 131,072 context and 4,096 output tokens per model request. Peaks include driver-reserved memory sampled every 250 ms under a software 8 GiB budget.

Each fresh session starts with a synthetic archive of 3,040 rows. Four stages cover cache races, shared projection, delegated scheduling and planner integration. The clients use their own compaction strategies with 20,480 tokens reserved. Final marker recall tests retention. OpenCode uses its native task tool. Pi uses a custom extension that asks one tool call to launch two Pi processes in parallel. Worker overlap measures task lifetimes from OpenCode task records or Pi process timestamps. It includes interrupted work. Each engine has one inference slot. Child generation is included in totals. Parent tool counts exclude child tools.

Both clients run always-on first and guarded second. The local proxy controls thinking at the model server, overriding client defaults. Guarded mode starts with a shared 16,384-token reasoning allowance per stage, switching off if fewer than 4,096 tokens remain. Recovery and verification can exceed it. The proxy tracks stall counts by the first tool ID in each visible history. After six or eleven stalled tool results it warns the model. At sixteen stalled or 48 total results it removes tool definitions. The guard enables thinking after a recognized test summary.

Each stage adds ten cumulative hidden checks. A pass also requires clean client completion, intact smoke tests, new tests, usage metrics and passing project tests. Exit 124 indicates the 750-second stage deadline. Time sums CLI calls including tools and retries but excludes installation, server launch and external scoring. End-to-end rates include tool calls and count completed model requests. Non-reasoning rates subtract reasoning tokens.
