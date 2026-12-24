# Local-LLM-Bench

Local LLM benchmarks for tool use and agentic coding under an 8 GiB GPU memory budget.

## Model and engine comparison

| Model | Engine | Best documented coding outcome |
| --- | --- | --- |
| Qwen4-35B-A3B GSQ-RCO IQ3_XXS | Strata | Near-128K OpenCode run completed in 220.2 s, with 9/9 acceptance checks |
| Qwen4-35B-A3B GSQ-RCO IQ3_XXS | 1Cat-vLLM | Near-128K OpenCode run completed in 1,668.4 s, with 9/9 acceptance checks |
| Qwen4-35B-A3B NVFP4 | vLLM | Near-128K OpenCode run reached its 1,700 s deadline, with 7/9 acceptance checks |
| Qwen4-35B-A3B NVFP4 | SGLang | 48K OpenCode run completed in 929.8 s, with 9/9 acceptance checks |

The configurations differ in GPU, checkpoint format, and offloading. The SGLang completion also used a shorter starting history. The detailed comparison records the memory peaks, cold and cached prompt results, compaction behavior, and unsuccessful attempts. [Model and engine benchmark history](benchmarks/qwen4-model-engine-history.md)

The tuned two-slot Strata profile reached 36.5 aggregate output tok/s on paired 4K requests and completed two simultaneous 121K-token tool calls. [Strata 8 GiB concurrency benchmark](benchmarks/strata-8gib.md)

Cascade 3 was also tested under the 8 GiB cap. The vLLM attempts failed during startup, and the native Strata importer rejected the model architecture. [Cascade 3 compatibility and startup results](benchmarks/nemotron-cascade-3.md)

With a 384 MiB VRAM reserve, single-slot MTP raised 4K coding decode from 70.6 to 79.2 tok/s and lowered total request time from 7.12 to 6.56 seconds. [Strata MTP benchmark](benchmarks/strata-mtp-8gib.md)

## RTX 3070 tuning and 128K verification

On a physical 8 GiB RTX 3070, Strata decoded at **141.8 tok/s** after **44.45 s to first content** with 128,036 input tokens. The recommended profile peaked at 7.23 GiB and passed three short OpenCode trials with a median of 118.59 s. A separate long-history session compacted and passed in 162.2 s. This run used a different coding task from the comparison above.

[Settings, prefill borrowing, cache reuse and parallel MTP](benchmarks/strata-rtx3070-128k.md) · [Request measurements](benchmarks/strata-rtx3070-128k.csv)

## OpenCode startup and Strata tuning

All 30 OpenCode trials passed the Reading Shelf checks on the RTX 3070. Reusing installed dependencies reduced median CLI task time from **116.24 s to 36.09 s** across three trials per configuration. Two subsequent attachments to an already running server had a median of **31.78 s**. In a separate long-history comparison, an explicit session title skipped a 120,085-token title request.

[Client timing, engine settings and parallel agents](benchmarks/opencode-strata-tuning.md) · [Synthetic request measurements](benchmarks/opencode-strata-tuning.csv)

## Batch MTP and parallel OpenCode agents

On an RTX 2000 Ada with an 8 GiB working budget, batch multi-token prediction (MTP) raised two-slot throughput from **38.72 to 42.90 combined tokens/s**. One slot finished paired requests fastest at **46.61 tokens/s**. Two slots delivered the second response’s first content about two seconds sooner.

[Results and methods](benchmarks/strata-batch-mtp.md) · [Concurrent request pairs](benchmarks/strata-batch-mtp-pairs.csv) · [OpenCode turns](benchmarks/strata-batch-mtp-runs.csv)

## Pi and OpenCode on TodoMVC

Both clients passed all eight turns on single-slot Strata. Pi averaged **62.11 output tokens/s** end to end and OpenCode averaged **59.51**. OpenCode finished in **131.32 s** on average versus **138.77 s** for Pi. Peak input reached 30,085 tokens with 128K configured.

[Client comparison and methodology](benchmarks/pi-opencode-strata.md) · [Per-turn measurements](benchmarks/pi-opencode-strata.csv)

## Claude Code, Pi and OpenCode at short and long context

All three clients passed eight short-context turns each on the RTX A4500. In a separate RTX 4000 Ada trial with more than 100K input tokens, Pi and tuned Claude Code passed all four stages and recovered the original verification word. OpenCode passed two stages. Its accessibility worker stalled. The harness dispatched the concurrent workers directly.

[Short-context comparison](benchmarks/claude-code-strata.md) · [Short turns](benchmarks/claude-code-strata.csv) · [Long-context compaction and concurrency](benchmarks/long-context-clients.md) · [Long turns](benchmarks/long-context-clients.csv)

## Native subagent delegation on Strata

With two native subagents per session, one serving slot completed the delegated stage faster for both clients. OpenCode took **69.3 s** with one slot and **162.3 s** with two slots and batch MTP. Claude Code took **167.7 s** and **284.7 s**, respectively. All four completed trials passed the cumulative checks and stayed within the 8 GiB budget on an RTX A4000.

[Native delegation results and limitations](benchmarks/native-delegation.md) · [Per-turn measurements](benchmarks/native-delegation.csv)

## OpenCode adaptive thinking and final review

On the RTX 2000 Ada, adaptive thinking cut elapsed time by 40.5% and passed 39/40 checks. Always-on passed 40/40. In a separate RTX A5000 run the code passed 40/40 before and after a mandatory 66.4-second review.

[Adaptive thinking](benchmarks/opencode-adaptive.md) · [Adaptive measurements](benchmarks/opencode-adaptive.csv) · [Final review](benchmarks/opencode-review.md) · [Review measurements](benchmarks/opencode-review.csv)

## Reasoning budgets, tool recovery and coding clients

In the parallel OpenCode and Pi comparison, **Pi with always-on thinking** passed all 40 code checks, completed all four stages on time and retained the archive marker. Guarded Pi finished faster but missed the marker. OpenCode with always-on thinking passed all 40 checks after a scheduling timeout. Guarded OpenCode finished on time with 39/40. The clients ran on different GPUs, so their timings reflect both software and hardware.

The first two reports below cover full coding sessions. The remaining four use a clean workspace and three independently seeded defects to measure review quality.

| Report | Measurements |
| --- | --- |
| [OpenCode and Pi](benchmarks/opencode-pi-guard.md) | [CSV](benchmarks/opencode-pi-guard.csv) |
| [Claude Code](benchmarks/claude-code-guard.md) | [CSV](benchmarks/claude-code-guard.csv) |
| [OpenCode tool-loop recovery](benchmarks/opencode-loop-recovery.md) | [CSV](benchmarks/opencode-loop-recovery.csv) |
| [16K and 32K reasoning budgets](benchmarks/review-16k-32k.md) | [CSV](benchmarks/review-16k-32k.csv) |
| [8K reasoning budget](benchmarks/review-8k.md) | [CSV](benchmarks/review-8k.csv) |
| [Conditional review](benchmarks/conditional-review.md) | [CSV](benchmarks/conditional-review.csv) |
