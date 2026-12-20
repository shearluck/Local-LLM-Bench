# Qwen4 IQ3_XXS on a physical 8 GiB RTX 3070

RunPod Community, single RTX 3070, 31 GB host memory limit. Qwen4-35B-A3B GSQ-RCO IQ3_XXS. OpenCode 1.19.6 and Node 22.17.0. Temperature zero for synthetic requests. This is a proxy for the RTX 4060. Throughput depends on host RAM, PCIe and CPU performance.

[Request measurements (CSV)](strata-rtx3070-128k.csv) · [Earlier A4000 MTP run](strata-mtp-8gib.md)

## Decision

Use the safe profile for a single active agent. It passed three of three short runs with a median of 118.59 s. Tight saved 3.27 s at the median and used 512 MiB more. Both profiles used prefill borrowing. The matched 33K screen improved from 98.0 to 154.5 decode tok/s when borrowing was enabled at a 256 MiB reserve. End-to-end time fell from 14.56 to 12.85 s.

On a fresh launch of safe (verify), 128,036 input tokens took 44.446 s to first content and 47.142 s for all 384 generated tokens. Decode reached 141.8 tok/s, or 8.15 output tok/s including prefill. The 128,241-token tool follow-up reused 128,200 tokens and finished in 0.391 s. Sampled peak was 7,403 MiB including driver reservation. The synthetic coding test measured throughput only. Tool checks used a forced `read_file` call and checked for the expected path.

## Recommended single-session settings

Use Strata 0.2.35 with Qwen engine 0.1.84. Leave prefill borrowing enabled. It reuses expert-cache memory for prompt processing. Keep the 768 MiB reserve. With 256 MiB the engine warned about low free memory.

```sh
STRATA_ROUTE_TAIL_SKIP=0 STRATA_BATCH_DECODE_SHARE=0 strata launch \
  --family qwen4-35b-a3b --model GSQ-RCO-IQ3_XXS \
  --context 131072 --parallel 1 --vision off --mtp on --drafting mtp \
  --kv int8 --tune skip --access local --port 8080 \
  --set vram-reserve-mib=768 --set kv-resident=16384 \
  --set prefill=4096 --set ple-io=direct --set no-prefill-borrow=false
```

Verify that the engine loads the embedded Q4_K head, uses spec 3, and reports borrowing. Keep thinking off per request. For OpenCode use auto-compaction on, pruning off, context 131072, input 126976, output 4096.

## Screening

Two 4,261-token samples per row after warm-up, then one 33,060-token sample. Each generates 384 tokens. The 4K column reports the mean of two decode rates. Depth 3 was the engine default. The launcher silently overrode generic spec changes. The depth 2, 4 and 5 runs used a temporary Python launcher override of gguf_spec_args, verified in engine logs. The two ignored attempts are excluded. All finalists ran with the original launcher. Depth 1 was outside the native pack's documented minimum.

| ID | Depth | Reserve MiB | Resident KV | Prefill | Borrow | Slots | 4K tok/s | Draft % | 33K tok/s | 33K TTFT s |
|---|---|---|---|---|---|---|---|---|---|---|
| older | 3 | 384 | 32768 | 4096 | off | 117 | 75.4 | 71.7 | 83.3 | 10.779 |
| initial | 3 | 384 | 32768 | 4096 | off | 107 | 87.35 | 79.9 | 81.3 | 10.446 |
| real2 | 2 | 384 | 32768 | 4096 | off | 107 | 78.5 | 86.9 | 77.4 | 10.617 |
| real4 | 4 | 384 | 32768 | 4096 | off | 107 | 81.3 | 68.5 | 82.1 | 10.608 |
| real5 | 5 | 384 | 32768 | 4096 | off | 107 | 80.9 | 61.1 | 90.3 | 10.608 |
| r320 | 3 | 320 | 32768 | 4096 | off | 163 | 78.0 | 73.8 | 90.3 | 10.663 |
| r256 | 3 | 256 | 32768 | 4096 | off | 220 | 91.9 | 78.1 | 90.7 | 10.662 |
| r192 | 3 | 192 | 32768 | 4096 | off | 277 | 85.95 | 71.7 | 96.8 | 10.695 |
| k8192 | 3 | 256 | 8192 | 4096 | off | 440 | 95.4 | 74.8 | 94.9 | 10.652 |
| k16384 | 3 | 256 | 16384 | 4096 | off | 367 | 89.35 | 73.4 | 98 | 10.662 |
| k24576 | 3 | 256 | 24576 | 4096 | off | 293 | 85.3 | 67.7 | 96 | 10.633 |
| p2048 | 3 | 256 | 16384 | 2048 | off | 1573 | 121.7 | 81.6 | 124.3 | 13.191 |
| p8192 | 3 | 256 | 16384 | 8192 | off | 0 | 77.65 | 81.8 | 75.6 | 25.682 |
| p16384 | 3 | 256 | 16384 | 16384 | off | 0 | 74.25 | 75.9 | 76.9 | 25.884 |
| borrow | 3 | 256 | 16384 | 4096 | on | 2921 | 150.65 | 75.9 | 154.5 | 10.374 |

Older used Strata 0.2.30 and engine 0.1.79. Others used 0.2.35 and 0.1.84. Draft percentage is the engine's accepted drafts divided by checked drafts across the short pair. Prefill requests of 8192 and 16384 left zero slots. The runtime fell back to 512-token chunks. Small samples and variable clock speeds limit conclusions.

## Cold coding requests

Each cell gives first-token seconds / decode tok/s. Times include the first streamed content. Tool calls are measured separately by total wall time. The CSV contains 122 synthetic request rows, including warm-ups. Concurrent streams share the same group time and aggregate rate. Tool stream metadata can arrive before prefill finishes, so tool TTFT is omitted.

| ID | Prefill / resident KV / reserve MiB / borrowing | 4K | 33K | 64K | 100K | 121K | Peak GiB |
|---|---|---|---|---|---|---|---|
| fast | 2048 / 16K / 256 / off | 2.54 / 106.2 | 13.17 / 114.4 | 25.84 / 104.4 | 42.16 / 126 | 52.80 / 110.3 | 7.21 |
| balanced | 4096 / 8K / 256 / off | 1.63 / 97.3 | 10.66 / 96.1 | 20.86 / 98.6 | 34.15 / 92.1 | 42.90 / 94.8 | 6.92 |
| safe | 4096 / 16K / 768 / on | 1.65 / 147.1 | 10.35 / 149.2 | 20.72 / 142.2 | 34.02 / 122.1 | 42.72 / 137.5 | 7.23 |
| tight | 4096 / 16K / 256 / on | 2.50 / 136.1 | 10.33 / 133.7 | 20.75 / 144.2 | 33.98 / 140.5 | 42.82 / 133.6 | 7.73 |

Peak includes driver reservation and is sampled every 250 ms. The `fast`, `balanced` and `dual` repeat and follow cases changed the first fixture label and cannot measure reuse. The paired safe, tight and verify prompts use matching prefixes.

| ID | Request | Input | Reused | Wall s | Tool correct |
|---|---|---|---|---|---|
| safe | repeat | 120943 | 120938 | 2.894 | — |
| safe | tool | 121084 | 0 | 43.738 | True |
| safe | follow | 121144 | 121103 | 0.48 | True |
| tight | repeat | 120943 | 120938 | 2.842 | — |
| tight | tool | 121084 | 0 | 44.474 | True |
| tight | follow | 121144 | 121103 | 0.458 | True |
| verify | code | 128036 | 0 | 47.142 | — |
| verify | tool | 128181 | 0 | 45.589 | True |
| verify | follow | 128241 | 128200 | 0.391 | True |

## OpenCode

All 12 short single-agent runs finished and passed. Median wall times were 118.59 s for `safe`, 115.32 s for `tight`, 123.99 s for `fast` and 132.84 s for `balanced`. Exit 124 marks a timeout. The two `dual0` rows and the two `pair` rows each represent one concurrent pair.

A fresh Reading Shelf Node project per run. The model edited multiple files and tests. Independent assertions checked filtering, invalid status handling, escaping, HTML controls and rendered output. These are limited functional checks. The fixture differs from the earlier A4000 task, so compare only within this run. A timeout can still leave passing files. The short limit was 200 seconds and long limit 360 seconds. Concurrent runs share the same server. Times include client startup, tools and generation.

| Run | Wall s | Exit | Checks passed | Output tokens | Tool calls |
|---|---|---|---|---|---|
| balanced0 | 132.84 | 0 | True | 3102 | 19 |
| balanced1 | 131.26 | 0 | True | 3587 | 21 |
| balanced2 | 151.51 | 0 | True | 5018 | 26 |
| compact | 186.56 | 0 | True | 2761 | 15 |
| compactwinner | 162.2 | 0 | True | 2818 | 14 |
| dual0 | 200.12 | 124 | True | 3013 | 19 |
| dual0 | 200.11 | 124 | True | 3170 | 20 |
| fast0 | 134.41 | 0 | True | 3294 | 20 |
| fast1 | 123.99 | 0 | True | 3362 | 21 |
| fast2 | 123.98 | 0 | True | 3500 | 22 |
| pair | 182.34 | 0 | True | 3996 | 21 |
| pair | 171.16 | 0 | True | 3031 | 18 |
| safe0 | 118.59 | 0 | True | 3323 | 16 |
| safe1 | 115.92 | 0 | True | 2913 | 20 |
| safe2 | 119.58 | 0 | True | 3857 | 20 |
| tight0 | 115.32 | 0 | True | 2495 | 15 |
| tight1 | 116.63 | 0 | True | 3223 | 20 |
| tight2 | 109.55 | 0 | True | 2729 | 17 |

Two separate long-history runs used synthetic archived data in the user turn. The fast profile reached 126,514 prompt tokens, then processed a summary and resumed at 7,837 tokens. The recommended profile (compactwinner) reached 126,516 tokens, processed a 119,978-token summary request and resumed at 7,960 tokens. It passed in 162.2 s. The short runs do not establish coding quality at 128K. Several short trials had an unexplained delay around 85 seconds before the first tool call. It limits how much faster decoding translates to a faster session.

## Concurrent serving

Two simultaneous requests on two slots, 8192 resident KV, 2048 prefill, 256 MiB reserve, borrowing off. Dual uses default scheduling with the MTP head loaded. `batchmtp` uses `STRATA_BATCH_MTP=1`. The engine verified two drafters and accepted 339 of 426 proposals at 4K. Both `dual0` agents timed out even though both sets of edits passed. Pair used batch MTP and both agents completed. Each configuration had one paired trial. Aggregate throughput includes prompt ingestion and both outputs.

| Profile | Case | Both wall s | Aggregate output tok/s | Peak GiB |
|---|---|---|---|---|
| dual | 4K | 12.32 | 62.34 | 7.63 |
| dual | 33K | 33.197 | 23.13 | 7.63 |
| dual | 121K | 109.461 | 7.02 | 7.63 |
| dual | 121K tool | 98.853 | 0.4 | 7.63 |
| batchmtp | 4K | 10.534 | 72.9 | 7.67 |
| batchmtp | 33K | 32.247 | 23.82 | 7.67 |
| batchmtp | 121K | 109.974 | 6.98 | 7.67 |
| batchmtp | 121K tool | 101.36 | 0.39 | 7.67 |
