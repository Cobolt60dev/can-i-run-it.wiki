# Using the App

![Setup guide](https://raw.githubusercontent.com/Cobolt60dev/can-i-run-it/main/docs/screenshots/guide-dark.png)

## Your hardware (left panel)

| Control | What it does |
|---|---|
| **Detect** | Reads the GPU(s), VRAM, driver and RAM from this machine. It runs automatically the first time. If it finds several GPUs, it builds a [[multi-GPU pool|Multi-GPU and Clusters]] for you. |
| **Graphics / accelerator** | About 140 GPUs, Macs and accelerators, plus **Multi-GPU pool…**, **No GPU (CPU only)** and **Custom…** (type in your own VRAM and memory bandwidth). Pick any of them to ask "what if?" about hardware you don't own. |
| **System RAM** | Used for CPU offload, when part of a model runs from normal RAM. It's hidden for Apple/unified-memory machines. |
| **Context length** | 4K / 8K / 16K / 32K. Longer context needs more memory (the KV cache), so some models drop from *Full GPU* to *GPU + CPU*. |
| **Allow CPU offload** | Turn this off to see only what fits entirely in VRAM. |

The **usable VRAM** card shows how much memory models can use, the largest model that runs at full speed, and the largest that runs at all (at Q4).

## Tabs

### Setup guide
Explains which engine and build to use on this hardware, flags driver problems and legacy-GPU caveats, and gives copy-paste setup commands. See [[Setup Guide and Engines]].

### Ollama library
The 80 most popular Ollama model families, synced live from ollama.com, with real download sizes. Every variant shows:

- its **parameters** and **download size**;
- a **memory bar**: the marker shows your VRAM limit, and the bar is the memory the model needs;
- a **badge**: **Full GPU** (fast), **GPU + CPU** (runs, but slower), **CPU**, or **Too large**;
- an **estimated speed** in tokens/sec;
- **✓ Installed** if you already have it.

Use the category chips (Chat, Reasoning, Code, Vision, Embedding, Small, Uncensored) and the fit filter to narrow the list. **Select smart picks** ticks the recommended models, and **Select everything that fits on GPU** ticks the lot. You can also type any Ollama tag at the bottom, including `hf.co/user/repo:Q4_K_M`.

### Hugging Face GGUF
Searches Hugging Face for GGUF models. For each repo, the app picks the best **quant** that fits, and you can change it in the dropdown (● fits, ◐ offload, ✕ too big). Choose whether files go to the `llms/` folder or straight into Ollama. **Scan for uncensored models** searches uncensored, abliterated, heretic and Dolphin builds, which are saved in their own folder (see [[Downloads and Storage]]).

### Downloads
Progress, speed and time left for every download. **Pause** keeps the partial file, and **Resume** carries on from where it stopped. The queue survives closing the app.

### Installed
Your Ollama models and downloaded GGUF files, with their folders.

## Auto-pull best models

The big button picks the **newest, largest variant of each recommended model family that runs well on your hardware**:

- "Runs well" means at least 12 tok/s fully on GPU, or at least 25 tok/s with offload (fast MoE models). On CPU-only machines it means at least 4 tok/s.
- Only the newest generation of each line is chosen, e.g. qwen3.6 rather than qwen3, and gemma4 rather than gemma3.
- Models you already have are skipped, and it picks at most 8.
- You always see the list and total size before anything downloads.
- Uncensored models are never auto-pulled.

## The selection bar

Tick models in either tab, and a bar at the bottom shows how many you've selected, their total size, and your free disk space. Click **Download selected** to queue them.
