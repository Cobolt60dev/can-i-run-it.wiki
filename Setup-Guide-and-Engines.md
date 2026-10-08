# Setup Guide and Engines

The **Setup guide** tab turns your GPU into concrete advice. The rules live in [`public/advisor.js`](https://github.com/Cobolt60dev/can-i-run-it/blob/main/public/advisor.js).

## What it shows

- **Verdict**: "Fully supported", "Works, but legacy", "Usable, pick the right engine", or "Action needed".
- **Architecture**: the GPU family (Blackwell, Ada, Ampere, RDNA 4…), compute capability or ROCm `gfx` target, and features: Tensor cores, BF16, FP8, FP4, FlashAttention-2, ROCm support, Metal.
- **Checks**: driver version against what current builds need, legacy warnings, Windows/WSL notes, AVX2, and mixed vendors in a pool.
- **Which engine to use**: each engine rated **Recommended**, **Works**, **Limited** or **Not supported**, with the exact build to download.
- **Set it up**: copy-paste commands for your OS. Tools you already have (Ollama, llama.cpp) are ticked off.
- **This machine**: OS, CPU, RAM, GPUs with driver/CUDA/compute capability, and installed tools.

If you pick hardware that isn't in this PC, the guide gives advice for *that* hardware. Apple selections always get macOS instructions.

## Engines by vendor

### NVIDIA

| Engine | When |
|---|---|
| **Ollama** | Recommended for compute capability 5.0+ (Maxwell and newer). Older cards (Maxwell, Pascal, Volta) use its CUDA 12 runtime. |
| **llama.cpp** | **CUDA 13.x build** for Turing (RTX 20) and newer when your driver supports CUDA 13. **CUDA 12.4 build** for Maxwell, Pascal and Volta. **Vulkan build** for Kepler. |
| **LM Studio** | A desktop app that picks its own CUDA runtime. |
| **vLLM** | Compute capability 7.0+, Linux (WSL2/Docker on Windows). Best on Ampere and newer. Blackwell needs CUDA 12.8+ wheels. |
| **ExLlamaV2 / V3** | Ampere and newer: the fastest single-user GPU inference (EXL2/EXL3 quants). |

### AMD

| Engine | When |
|---|---|
| **Ollama** | Recommended on RDNA 4, RDNA 3, RX 6800/6900 and Strix Halo. On Linux, RX 6700/6600 need `HSA_OVERRIDE_GFX_VERSION=10.3.0`. Older cards fall back to CPU unless Ollama's Vulkan backend is enabled. |
| **llama.cpp** | The **Vulkan build** works on every Radeon with a current driver, is the best choice on Windows and for older cards, and is often fastest on Strix Halo. The **ROCm/HIP build** (Linux) suits supported cards. |
| **LM Studio** | Has Vulkan and ROCm runtimes; pick Vulkan if ROCm fails. |
| **vLLM** | ROCm, Linux only: RX 7900, RX 9070 and Instinct cards. |

### Intel Arc

| Engine | When |
|---|---|
| **llama.cpp** | Recommended. The **SYCL build** (oneAPI) is fastest; Vulkan is simpler to set up. |
| **Ollama** | Limited: official builds don't accelerate Intel. Use the IPEX-LLM "Ollama portable" zip, or `OLLAMA_VULKAN=1` on recent builds. |
| **OpenVINO** | Intel's own runtime, good on Arc and Core Ultra NPUs. |
| **LM Studio** | Uses its Vulkan runtime. |

Arc cards need **Resizable BAR** turned on in the BIOS.

### Apple Silicon

| Engine | When |
|---|---|
| **MLX** (`mlx-lm`) | Usually the fastest on a Mac. M5/M6 GPU Neural Accelerators speed up prompt processing. |
| **Ollama** | Recommended: Metal out of the box. |
| **LM Studio** | Runs both GGUF and MLX models. |
| **llama.cpp** | `brew install llama.cpp`, with Metal. |

By default, macOS lets the GPU use about two-thirds to three-quarters of your RAM. The guide shows a `sudo sysctl iogpu.wired_limit_mb=…` command to raise that (the change resets on reboot).

### CPU only

**llama.cpp's CPU build** (it picks AVX2 / AVX-512 / AMX kernels at runtime) or Ollama. Stick to small or MoE models (gpt-oss:20b, qwen3:30b-a3b) and K-quants. LM Studio needs AVX2.

## Example commands

Serve a downloaded GGUF with an OpenAI-compatible API:
```
llama-server -m "llms/huggingface/<repo>/<model>.gguf" -ngl 99 -c 8192 -fa on --port 8080
```
For multi-GPU and cluster commands, see [[Multi-GPU and Clusters]].
