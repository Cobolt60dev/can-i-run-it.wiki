# Older GPUs

Older cards often still run local LLMs well. Pick the right build and the right quant, and the Setup guide flags all of the issues below automatically.

## NVIDIA

| Architecture | Examples | Compute | Status |
|---|---|---|---|
| **Kepler** | GTX 680/780, Tesla K40/K80 | 3.x | ❌ No support in current CUDA, Ollama or PyTorch. Use **llama.cpp's Vulkan build** with the **470 legacy driver**, or run on CPU. |
| **Maxwell** | GTX 970/980, Tesla M40 | 5.x | ⚠️ Works with Ollama. Use **CUDA 12.x builds** of llama.cpp/PyTorch, because **CUDA 13 dropped Maxwell, Pascal and Volta**. |
| **Pascal** | GTX 1060–1080 Ti, Titan Xp, Tesla P40/P100 | 6.x | ⚠️ As for Maxwell. **FP16 is very slow**, especially on the P40/P4. llama.cpp uses FP32/int8 paths automatically. Avoid FP16 / BF16 / AWQ / GPTQ models and use GGUF K-quants. |
| **Volta** | Titan V, V100 | 7.0 | ⚠️ CUDA 12.x builds. vLLM works (no BF16 or FlashAttention-2, so use FP16 models). |
| **Turing** | RTX 20, GTX 16 | 7.5 | ✅ CUDA 13 builds. No BF16 or FlashAttention-2 for vLLM / ExLlama. |

**Driver branch:** NVIDIA's **580** driver branch is the last one that supports Maxwell, Pascal and Volta. Stay on 580.xx with those cards.

## AMD

| Cards | ROCm target | Status |
|---|---|---|
| RX 6800 / 6900 / 6950 | gfx1030 | ✅ ROCm and Ollama |
| RX 6700 / 6600 | gfx1031 / gfx1032 | ⚠️ Linux: set `HSA_OVERRIDE_GFX_VERSION=10.3.0` for Ollama/ROCm. Windows: use llama.cpp Vulkan. |
| RX 5700 (RDNA 1) | gfx1010 | ⚠️ Not supported by ROCm. Use llama.cpp Vulkan or LM Studio (Vulkan). |
| Radeon VII, Instinct MI50/MI60 | gfx906 | ⚠️ End-of-life in ROCm; older builds work. **Vulkan llama.cpp** is the safe route. |
| RX 580 / 480, Vega 56/64 | gfx803 / gfx900 | ⚠️ Vulkan only |

## Intel

Arc A-series works best with llama.cpp's **SYCL** or **Vulkan** builds. Turn on **Resizable BAR**.

## Quants on older hardware

On Pascal and older, RDNA 2 and older, Intel and CPUs, the app **prefers K-quants** (Q4_K_M, Q5_K_M, Q6_K) over **I-quants** (IQ3/IQ4). I-quants need more compute and run noticeably slower there. Speed estimates also use a lower bandwidth efficiency for older generations (see [[How the Estimates Work]]).

## A note on the P40

24 GB for little money makes the P40 popular for multi-GPU builds. It's great for **GGUF with llama.cpp or Ollama** (Q4/Q5 K-quants). Avoid engines that need fast FP16 (vLLM won't run on it at all), and remember it needs active cooling in a desktop case.
