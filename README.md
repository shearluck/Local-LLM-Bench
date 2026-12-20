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
