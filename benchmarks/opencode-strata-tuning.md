# OpenCode startup and Strata tuning on 8 GiB

One RunPod Community RTX 3070 with 8 GiB physical VRAM, EPYC 7B12 host, 31 GB RAM limit. Strata v0.2.35 with Qwen CUDA engine 0.1.84, Qwen4-35B-A3B GSQ-RCO IQ3_XXS, OpenCode 1.19.6 and Node 22.17.0. The RTX 4060 remains untested. Results depend on host load and PCIe bandwidth.

[Synthetic measurements, 124 streams](opencode-strata-tuning.csv) · [Previous RTX 3070 benchmark](strata-rtx3070-128k.md)

All 30 OpenCode trials completed and passed the independent checks. Reusing installed dependencies reduced median task time from 116.24 s with fresh state outside the project to 36.09 s over three trials per configuration. Two subsequent attachments to a persistent server had a median of 31.78 s. These timings cover one small multi-file task.

## Operational recommendation

Keep OpenCode's installed dependencies between tasks. A persistent loopback server also works. The first attached trial with an empty home still paid startup costs. Avoid recreating the user home and dependency directories in each ephemeral workspace. No project history or credentials need to be copied. For long user inputs, assign an explicit title.

```sh
# With an existing OpenCode configuration pointing at Strata
opencode run --title "Reading Shelf" "Implement the task in README.md"

# Optional persistent process, then attach from a separate terminal
opencode serve --hostname 127.0.0.1 --port 4096
opencode run --attach http://127.0.0.1:4096 --dir "$PWD" --title "Reading Shelf" "Implement the task in README.md"
```

Keep the single-session Strata settings from the [previous run](strata-rtx3070-128k.md). Use a 131072 context, INT8 KV, 16384 resident, 4096 prefill, borrowing enabled, 768 MiB reserve, direct PLE I/O, automatic workers and PCIe scheduling. MTP depth 3 with 0.5 minimum confidence, route tail skip zero, vision and thinking off.

## OpenCode client comparison

Each fresh project used the same Reading Shelf task with independent Node assertions covering filtering, invalid status, escaping, HTML controls and rendering. The wall clock includes CLI startup and tools, excluding project creation, starting the persistent server and the independent checks. A loopback timing proxy recorded model request timing. First tool means the first tool event observed by the client. Different generated tool sequences can affect elapsed time.

| Client | All wall times s | Median s | First tool median s | Longest event gap s | Completed and passed |
|---|---|---|---|---|---|
| Fresh CLI, local state | 127.4, 118.67 | 123.03 | 7.06 | 86.496 | 2/2 |
| Fresh CLI, state outside project | 115.84, 116.24, 132.81 | 116.24 | 5.26 | 88.938 | 3/3 |
| CLI, reused home | 30.52, 37.02 | 33.77 | 4.97 | 6.333 | 2/2 |
| Server, first attach | 148.6 | 148.6 | 5.53 | 87.115 | 1/1 |
| Server, later attaches | 32.66, 30.9 | 31.78 | 3.73 | 8.314 | 2/2 |
| CLI, installed config only | 40.8, 36.09, 32.3 | 36.09 | 5.53 | 9.023 | 3/3 |
| CLI, npm cache only | 31.82 | 31.82 | 6.32 | 7.587 | 1/1 |
| Server, preinstalled config | 37.77, 23.44, 35.27 | 35.27 | 3.81 | 7.077 | 3/3 |
| CLI, named short task | 32.69 | 32.69 | 5.41 | 8.885 | 1/1 |
| Long auto-title | 171.57 | 171.57 | 95.38 | 46.597 | 1/1 |
| Long explicit title | 134.54 | 134.54 | 52.34 | 46.067 | 1/1 |

In the first cold CLI trial, a model request finished in 0.915 s. About 84.5 s elapsed before the next shell tool started. The command itself took 17 ms. Fresh CLI state outside the project still showed 85–89 s event gaps. Reusing the installed XDG config tree alone, including the @opencode-ai/plugin 1.19.6 dependency, removed the gap in three trials. A separate npm-cache-only run also avoided it. These observations point to dependency setup as a likely cause. The exact operation remains unconfirmed. CLI trials used fresh projects and isolated homes except for the stated reuse. The three preinstalled server trials include the first attachment.

### Automatic compaction and session titles

With automatic compaction enabled, pruning off and the same synthetic long history, the automatic title request processed 120,085 tokens in 45.35 seconds. The main request had 126,516 tokens. The summary request processed 119,978 tokens and work resumed at 7,983 tokens. With an explicit title the main request had 126,514 tokens, followed by a 119,978-token summary request and 7,755 tokens on resumption. The title request disappeared. Time to the first tool fell from 95.38 to 52.34 seconds and total elapsed time from 171.57 to 134.54 seconds. Both passed. Each was one run with different generated output. A title can save substantial time when the initial user message contains a large history. Normal short prompts have much lower title overhead.

## Engine sweep

Each variant changes one parameter from base. Control and finalist are fresh launches of the defaults. Temperature zero, 384 generated tokens, one warm-up, three short samples and one medium sample. The 4K figures are medians. Depth and confidence changes used a temporary override of gguf_spec_args in the Python launcher. Active arguments were checked in engine logs. The default launcher was restored for validation. The small gains from lowering the confidence threshold to 0.4 were within the variation between baseline runs.

| Profile | Depth | Min p | Workers | PCIe fraction | 4K tok/s | 4K wall s | 33K tok/s | 33K wall s | Peak GiB |
|---|---|---|---|---|---|---|---|---|---|
| base | 3 | 0.5 | auto | auto | 140.8 | 4.52 | 141.5 | 14.137 | 7.23 |
| depth2 | 2 | 0.5 | auto | auto | 130.4 | 4.75 | 128.6 | 14.477 | 7.22 |
| depth4 | 4 | 0.5 | auto | auto | 131.2 | 4.81 | 145.2 | 14.124 | 7.24 |
| depth5 | 5 | 0.5 | auto | auto | 136.3 | 4.64 | 139 | 14.232 | 7.25 |
| conf3 | 3 | 0.3 | auto | auto | 134.4 | 4.7 | 134.2 | 14.349 | 7.23 |
| conf4 | 3 | 0.4 | auto | auto | 144.9 | 4.49 | 144.9 | 14.126 | 7.23 |
| conf6 | 3 | 0.6 | auto | auto | 146.2 | 4.61 | 137.5 | 14.282 | 7.23 |
| conf7 | 3 | 0.7 | auto | auto | 141.5 | 4.58 | 142.4 | 14.166 | 7.23 |
| workers4 | 3 | 0.5 | 4 | auto | 121.9 | 5.09 | 110.1 | 14.992 | 7.23 |
| workers6 | 3 | 0.5 | 6 | auto | 120.6 | 5.07 | 125.3 | 14.566 | 7.23 |
| workers8 | 3 | 0.5 | 8 | auto | 92.1 | 6.05 | 112 | 14.941 | 7.23 |
| workers10 | 3 | 0.5 | 10 | auto | 125.4 | 4.96 | 129.2 | 14.427 | 7.23 |
| workers12 | 3 | 0.5 | 12 | auto | 111.9 | 5.29 | 131.3 | 14.448 | 7.23 |
| pci20 | 3 | 0.5 | auto | 0.2 | 129.9 | 4.83 | 137.3 | 14.285 | 7.23 |
| pci35 | 3 | 0.5 | auto | 0.35 | 121.6 | 5.01 | 145.4 | 14.168 | 7.23 |
| pci0 | 3 | 0.5 | auto | 0.0 | 129.1 | 4.83 | 132 | 14.426 | 7.23 |
| control | 3 | 0.5 | auto | auto | 144.9 | 4.49 | 141.2 | 14.202 | 7.23 |
| finalist | 3 | 0.5 | auto | auto | 140 | 4.61 | 60.5 | 17.89 | 7.23 |

The host selected 12 workers automatically. Explicit 12 and automatic 12 produced different speeds, an indication of run variability. The medium finalist sample was unusually slow. In the separate 128,036-token coding request first content took 50.933 s, decode reached 128.6 tok/s and total time was 53.906 s. Synthetic output quality was not graded. The 128,181-token forced tool call passed. VRAM is sampled every 250 ms including driver reservation.

## Two active requests

In the CSV, `pair` enables borrowing with 768 MiB reserved. `prior` and `matched` disable borrowing with 256 and 768 MiB reserved, respectively. All pairs use batch MTP, 8192 resident KV, decode sharing disabled and 131072 context per slot. Borrowing at 768 MiB reserve requested 4096 prefill but the engine reduced the chunk to 2048. The other profiles requested 2048 directly. Short aggregate throughput includes both outputs and prompt processing. Each paired OpenCode test is a single trial.

- pair — 64.91 aggregate tok/s at 4K, 42.46 s at 33K and 150.898 s at 121K. Peak 7.25 GiB.
- prior — 59.38 aggregate tok/s at 4K, 42.749 s at 33K and 148.32 s at 121K. Peak 7.67 GiB.
- matched — 48.22 aggregate tok/s at 4K, 45.997 s at 33K and 153.198 s at 121K. Peak 7.17 GiB.

| Paired clients | Individual wall s | Median s | First tool median s | Longest event gap s | Completed and passed |
|---|---|---|---|---|---|
| Borrow 768 cold | 182.74, 183.08 | 182.91 | — | 31.337 | 2/2 |
| Borrow 768 warm | 101.66, 97.75 | 99.7 | 22.92 | 21.677 | 2/2 |
| Prior off 256 warm | 127.07, 142.84 | 134.95 | 32.54 | 34.416 | 2/2 |
| Matched off 768 warm | 123.96, 129.54 | 126.75 | 34.19 | 33.847 | 2/2 |
| Borrow 768 warm with titles | 91.17, 97.11 | 94.14 | 22.75 | 19.906 | 2/2 |

For one task, prefer one active slot. For two independent tasks with overlapping requests, the borrowing profile used STRATA_BATCH_MTP=1, STRATA_BATCH_DECODE_SHARE=0 and 768 MiB reserve. Peak memory reached 7.25 GiB. The named pair finished in 97.11 seconds overall, versus 101.66 seconds for the warm automatic-title pair. There was only one pair per condition. The two cold agents used the original CLI harness without first-tool timing. The warm runs used the instrumented client. All clients used loopback access.

Request CSV rows represent synthetic streams. Group timing and throughput repeat for each stream in a pair. Tool calls forced read_file and checked the path. Their first-token time is omitted because metadata can arrive before generation. Warm-ups are included. Synthetic coding tests measure speed separately from agent correctness.
