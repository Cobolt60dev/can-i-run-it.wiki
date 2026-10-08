# How the Estimates Work

These are deliberately simple models that are right in most cases. Real numbers depend on the engine, the driver, the quant, and whatever else is using your GPU.

## Will it fit?

```
needed  = weights + KV cache + 0.4 GB
KV cache ≈ 0.35 × √(weights GB) × (context ÷ 8192) GB
```

At 8K context, that gives roughly 1 GB of KV cache for an 8B model, 1.5 GB for 32B and 2.3 GB for 70B. Models known to use sliding-window attention (gpt-oss) get a smaller KV estimate.

The result is compared with the **usable memory**:

| Hardware | Usable |
|---|---|
| Discrete GPU | VRAM − 0.8 GB (display card) or − 0.5 GB (each other card in a pool) |
| CPU offload (if allowed) | + 60% of system RAM |
| Apple / unified memory | ~72% of RAM (Strix Halo 96 of 128 GB; DGX Spark 112 of 128 GB) |
| CPU only | 70% of RAM |

| Result | Badge |
|---|---|
| Fits in GPU memory | **Full GPU** |
| Fits in GPU + allowed RAM | **GPU + CPU** |
| CPU-only machine, fits in RAM | **CPU** |
| Doesn't fit | **Too large** |

## How fast?

Generating text is **limited by memory bandwidth**: every token reads all of the model's active weights once.

```
tokens/s ≈ 1 ÷ ( GPU part ÷ (GPU bandwidth × efficiency)
               + CPU part ÷ (64 GB/s × 0.55)
               + 1 ms + per-extra-GPU cost )
```

- **Active weights**: for MoE models only the active experts count. gpt-oss:20b reads about 3.6B of its 21B, and qwen3:30b-a3b about 3B of 30B. That's why MoE models stay fast even with offload.
- **Efficiency** is how much of the theoretical bandwidth each GPU generation actually reaches:

| Generation | Efficiency |
|---|---|
| NVIDIA Turing and newer, Apple | 0.65 |
| NVIDIA Volta | 0.60 |
| AMD RDNA 3/4, CDNA 2/3 | 0.55 |
| NVIDIA Pascal, AMD RDNA 2 | 0.50 |
| NVIDIA Maxwell, older AMD, Intel | 0.45 |
| NVIDIA Kepler | 0.35 |

- **Per-extra-GPU cost**: about 1.5 ms over PCIe, or about 12 ms between networked PCs.
- In a pool, the GPU bandwidth is the fastest single card if the model fits on one, otherwise a weighted mix of all the cards (see [[Multi-GPU and Clusters]]).

## Which quant gets picked (Hugging Face)

1. The **highest-quality** quant at 4-bit or above that fits **fully on GPU**.
2. If none does, the quant **closest to Q4_K_M** that still runs at 8+ tok/s with offload. Bigger quants rarely pay off once you're offloading.
3. Otherwise, anything that fits on GPU, then anything that runs at all.

On older hardware, I-quants (IQ*) are ranked lower (see [[Older GPUs]]).

## Help make them better

Got real numbers? Open an issue with your GPU, model, quant, context length and measured tok/s. Calibration data is the most useful contribution there is.
