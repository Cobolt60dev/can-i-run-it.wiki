# Multi-GPU and Clusters

![Multi-GPU pool](https://raw.githubusercontent.com/Cobolt60dev/can-i-run-it/main/docs/screenshots/pool-dark.png)

## Building a pool

1. In **Graphics / accelerator**, choose **Multi-GPU pool…** (under *Other*).
2. Add each GPU model and set the count with **− / +**. You can mix models, e.g. 2× RTX 4090 + 1× RTX 3090, up to 16 cards.
3. Choose the **Connection**:
   - **Same PC (PCIe / NVLink)**
   - **Separate PCs (networked cluster)**

**Detect** builds the pool automatically when it finds more than one GPU.

## How a pool is modelled

- **Memory adds up.** Each card's usable VRAM is its total minus about 0.8 GB for the display card, or about 0.5 GB for each other card (driver context).
- **A model that fits on one card stays on the fastest card that can hold it.** Ollama does this too.
- **Bigger models are split by layers** across all the cards in proportion to their memory, and the cards run one after another. Each card's time adds up, so **a slower card drags the average down**.
- **Each extra card adds a small fixed cost per token**: about 1.5 ms over PCIe, or about 12 ms over a network.
- **The pool is only as capable as its oldest card** for engine support. A 3090 + P40 pool follows the Pascal rules (CUDA 12.4 build, no vLLM).

Example: **2× RTX 4090 + RTX 3090** (about 70 GB usable) runs **70B models fully on GPU at ~13 tok/s**. A single 16 GB card can't fit them at all.

## Warnings the app shows

- **Mixed vendors** (NVIDIA + AMD/Intel): Ollama and CUDA/ROCm builds can only use one vendor. llama.cpp's **Vulkan build** can use them all together.
- **Separate PCs**: Ollama can't split one model across machines (see below).

## Running it: one PC

**Ollama** splits large models across all GPUs automatically. Set `OLLAMA_SCHED_SPREAD=1` to always spread them, and `CUDA_VISIBLE_DEVICES` to choose which cards it uses.

**llama.cpp**: control the split yourself:
```
llama-server -m model.gguf -ngl 99 --split-mode layer --tensor-split 24,24,24
```

**vLLM** (Linux, identical GPUs) uses tensor parallelism, which is faster for many users at once:
```
vllm serve Qwen/Qwen3-32B-AWQ --tensor-parallel-size 2
```

## Running it: several PCs

Use **llama.cpp RPC** (llama.cpp built with `-DGGML_RPC=ON`):

On each worker:
```
rpc-server -H 0.0.0.0 -p 50052
```
On the main PC:
```
llama-server -m model.gguf -ngl 99 --rpc 192.168.1.11:50052,192.168.1.12:50052
```
Only do this on a **trusted network**: the RPC server has no authentication.

Other options are **exo** and **GPUStack**. The GGUF files in `llms/huggingface` work with all of them as-is.
