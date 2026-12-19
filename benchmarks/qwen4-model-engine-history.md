# Qwen4 model and engine benchmark history

**IQ3_XXS on Strata was the fastest measured near-128K OpenCode setup that completed the coding fixture.** On an RTX 3070 with 8 GiB of physical VRAM, it passed 9/9 acceptance checks in 220.2 seconds with automatic compaction enabled. IQ3_XXS on the 1Cat-vLLM fork also passed 9/9, in 1,668.4 seconds on a capped V100. NVIDIA NVFP4 on SGLang completed at 48K with a smaller starting history. NVIDIA NVFP4 on vLLM reached near-128K but timed out.

## OpenCode comparison

All rows used OpenCode 1.19.6 and the multi-file Reading List web-app fixture. The first three rows used roughly 124K initial input tokens and automatic compaction. SGLang used a shorter starting history after its 128K startup failed.

| Checkpoint | Engine | GPU | Context limit / first input | First output | Agent decode | Session output / wall time | Elapsed | Acceptance / repository tests | Peak VRAM |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: |
| GSQ-RCO IQ3_XXS GGUF | Strata 0.2.30 / engine 0.1.79 | RTX 3070, physical 8 GiB | 131,072 / 123,711 | 44.13 s | 90.36 tok/s | 26.38 tok/s | 220.2 s | 9/9 / 10/10, completed | 6.08 GiB |
| GSQ-RCO IQ3_XXS GGUF | 1Cat-vLLM 1.6.1 + CUDA 12.8 | V100, capped | 131,072 / 123,714 | 270.09 s | 4.58 tok/s | 2.73 tok/s | 1,668.4 s | 9/9 / 11/11, completed | 7.88 GiB |
| NVIDIA NVFP4 | vLLM 0.35.0 | RTX 5080, capped | 131,072 / 123,723 | 1,095.71 s | 3.31 tok/s | 0.99 tok/s | 1,700.0 s | 7/9 / 1/1, timed out | 6.85 GiB |
| NVIDIA NVFP4 | SGLang CUDA 13 nightly, build `42783e2d` | RTX 5080, capped | 49,152 / 43,734 | 246.38 s | — | — | 929.8 s | 9/9 / 10/10, completed | 7.84 GiB |

Agent decode is output divided by accumulated decode time where available. Session output divided by wall time includes prompt ingestion, tools, compaction, and waits. Reported GPU peaks in this table include driver reservations. GPU, checkpoint format, kernel, offload mechanism, and engine differ across rows, so the table compares tested configurations. It does not isolate an engine or quantization effect. The Qwen4 model family was shared across the checkpoints. [IQ3_XXS checkpoint](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) · [NVFP4 checkpoint](https://huggingface.co/nvidia/Qwen4-35B-A3B-NVFP4) · [1Cat-vLLM release](https://github.com/1CatAI/1CatRT/releases/tag/v1.6.1) · [vLLM release](https://github.com/vllm-project/vllm/releases/tag/v0.35.0)

## Strata on the physical 8 GiB RTX 3070

Vision and MTP were disabled in the serving sweep. All rows used the IQ3_XXS GGUF, with a 131,072-token limit and `STRATA_ROUTE_TAIL_SKIP=0`. Peak GPU memory, including driver reservation, was 6,227 MiB.

| Serving request | Input tokens | Cached tokens | Output tokens | First output | Total | Decode |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Short decode | 71 | 0 | 256 | 0.32 s | 4.17 s | 66.2 tok/s |
| Cold tool call | 128,111 | 0 | 27 | 44.82 s | 45.12 s | 67.1 tok/s |
| Appended tool result | 128,166 | 128,137 | 256 | 0.27 s | 4.30 s | 63.3 tok/s |
| Early edit in history | 128,112 | 0 | 35 | 45.54 s | 46.06 s | 64.8 tok/s |

Appending the tool result retained almost the full cached prefix. An early edit invalidated that prefix and brought back the cold-prefill cost. The tool-result validation passed.

| OpenCode run | Initial input | First output | Decode | Session tok/s | Elapsed | Result |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Short history | 7,930 | 3.69 s | 80.25 tok/s | 64.61 | 53.75 s | Completed, 9/9 acceptance and 8/8 repository tests |
| Near cap, compaction disabled | 123,711 | 41.48 s | 86.64 tok/s | 41.11 | 95.45 s | Context overflow after edits, 9/9 acceptance and 9/9 repository tests on the resulting files |
| Smaller starting history, compaction disabled | 119,711 | 40.52 s | 86.80 tok/s | 48.06 | 117.62 s | Completed, 9/9 acceptance and 10/10 repository tests |
| Near cap, automatic compaction | 123,711 | 44.13 s | 90.36 tok/s | 26.38 | 220.16 s | Completed, 9/9 acceptance and 10/10 repository tests |

The overflow run reached a 130,389-token request with 675 tokens left after overhead, below the configured 1,024-token response minimum. The successful compaction run reduced the next prompt from 126,576 to 11,605 tokens. The intermediate summary request read 116,399 tokens, produced 430, and took 47.70 seconds. The later A4000 concurrency experiment used a different two-client fixture and is documented separately. [Strata concurrency report](strata-8gib.md)

## IQ3_XXS on 1Cat-vLLM

The 100K serving test used a capped RTX 2000 Ada, 1Cat-vLLM 1.6.1, an SM89 core-extension rebuild, and a synchronous expert-cache patch. It used eager execution, int8 per-token-head KV, prefix caching, and PLE disk offload. Sampled peak inference GPU use was 7,554 MiB for this serving test.

| Serving request | Input tokens | Cached input | First output | Total |
| --- | ---: | ---: | ---: | ---: |
| Fresh tool call | 97,972 | 0 | 319.53 s | 322.46 s |
| Appended tool result | 98,018 | 97,008 | 3.40 s | 4.22 s |
| Early edit in history | 97,972 | 0 | 319.63 s | 322.48 s |

On the V100 at 128K, an initial expert-paging attempt recorded four finished inference requests, a 98.1% KV-cache usage sample, and no completed coding session at capture. The modified run in the main table completed all checks. Its automatic summary used 116,399 input tokens, generated 373, and took 326.25 seconds.

## NVIDIA NVFP4 on vLLM and SGLang

- **vLLM, 128K** — The capped RTX 5080 used FP8 KV, prefix caching, CPU weight offload, and PLE disk offload. The run performed automatic compaction and finished 7/9 acceptance checks by the 1,700-second deadline. The initial cold request took 1,095.71 seconds to produce output.
- **SGLang, 128K** — The engine profiled capacity for 64,960 KV tokens and failed at startup on a 384 MiB CUDA allocation under the cap. It used FP8 E4M3 KV and indexer caches, eight resident experts per layer, a 24 GiB host expert budget, PLE embedding offload, and no speculative decoding.
- **SGLang, 48K** — An expandable-allocator fallback started, but the oversized history overflowed and could not be compacted into the smaller context. With a reduced seed, the first accepted coding prompt contained 43,734 tokens. An intermediate 850-second observation hit its time limit, and the continued session reached a normal stop at 929.8 seconds with 9/9 acceptance and 10/10 final repository checks.

The NVFP4 results show a capacity and latency trade-off between the two tested configurations. The vLLM row admitted a longer prompt, and the SGLang row completed the smaller-context task. The change in starting history prevents a direct speed comparison.

## Coverage and compatibility checks

The earlier native Strata Balanced work explored SSD-backed serving and a 64K target. The retained measurements do not provide a verified Balanced throughput row for this comparison. Likewise, the earlier web-search workflow has no retained comparable throughput row here.

TriAttention was evaluated as a cache-integration preflight. With the 1Cat Qwen4 tensor binding, it resolved zero cache groups. A list adapter parsed the main five-dimensional KV cache but rejected both raw and compressed four-dimensional indexer caches. The preflight produced no serving throughput measurement. [TriAttention project](https://weianmao.github.io/tri-attention-project-page/)
