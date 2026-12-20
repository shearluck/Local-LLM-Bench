# Nemotron-Labs Cascade 3 under an 8 GiB GPU budget

**Neither tested path yielded a throughput measurement.** vLLM 0.25.1 recognized the official checkpoint and loaded all weights on its second attempt, but the engine failed before serving requests. The Strata 0.2.35 importer rejected the Cascade 3 GGUF architecture.

## Test setup

- Checkpoint — NVIDIA Nemotron-Labs Cascade-3-30B-A3B, revision `69f8b672dd1512d2c3025183798d2276ef400c52`. The 13 original safetensor shards total 63.16 GB (58.82 GiB). The model architecture is `NemotronHForCausalLM`. [NVIDIA model card](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B)
- Hardware — A RunPod RTX A4000 with 16 GiB physical VRAM and an effective 8 GiB limit enforced by a separate CUDA allocation. CUDA had 7,558 MiB free after the reservation. Host memory was capped at about 81 GiB.
- Target — 131,072 tokens, one sequence, BF16, prefix caching, 1,024-token prefill chunks, eager execution, FlashAttention 2, and Triton MoE. The serving fixture covered short decode, a roughly 4K prompt, and short and near-128K tool calls.

## Verified outcomes

| Engine and attempt | Configuration | Observed outcome | Decode tok/s |
| --- | --- | --- | ---: |
| vLLM 0.25.1, pinned CPU offload | 57 GiB offload budget, 0.44 GPU utilization | The pod recorded a host-memory OOM kill during model startup. The API did not become ready. | — |
| vLLM 0.25.1, pageable CPU offload | 58.5 GiB offload budget, 0.445 GPU utilization, UVA and host pinning disabled, lazy safetensor loading | Loaded all 13 shards and reported 57.52 GiB of offloaded parameters and 1.31 GiB of GPU memory for model loading. Initialization subsequently failed during startup, after entering Mamba2 Triton warmup. The underlying failure message was not retained. | — |
| Strata 0.2.35, import preflight | Native import plan against a community Q4_K_M GGUF header and tensor directory | The importer recognized `nemotron_h_moe` and returned `unsupported_architecture`. The metadata-only probe did not launch inference. | — |

The 1.31 GiB figure is vLLM's model-loading allocation, excluding the rest of the serving footprint such as KV cache and inference workspaces. The requested 128K context and coding performance remain unverified for Cascade 3 under this budget. NVIDIA documents a vLLM deployment for the checkpoint, but this particular offloaded configuration did not reach a usable endpoint. Strata offers a custom API route to an external server for unsupported models, which would measure that external engine. [NVIDIA vLLM setup](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B#vllm-setup) · [Strata release](https://github.com/Niko1221/Strata/releases/tag/v0.2.35)

The [Qwen4 benchmark history](qwen4-model-engine-history.md) has completed runs under a comparable GPU memory budget. Cascade 3 has no comparable speed result from these attempts.

## Instance closure

RunPod reported the benchmark pod as stopped (`EXITED`). It remained billable until the scheduled stop after the startup attempts failed. RunPod recorded $0.3126 in GPU charges and $0.0234 in disk charges, about $0.34 total.
