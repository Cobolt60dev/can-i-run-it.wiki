# Can I Run It?

**Find out which local AI models your PC can actually run, how fast they'll go, and which engine to use. Then download them in one click.**

![Can I Run It? — every model rated for your GPU](https://raw.githubusercontent.com/Cobolt60dev/can-i-run-it/main/docs/screenshots/library-dark.png)

Can I Run It? is a free, open-source app for Windows, macOS and Linux. Run it on any machine, and it will:

1. **Detect the hardware**: GPU, VRAM, compute capability, driver, CUDA version, CPU, RAM, and which AI tools are installed.
2. **Rate every model** (the live Ollama library plus any Hugging Face GGUF) as **Full GPU**, **GPU + CPU**, **CPU** or **Too large**, with an estimated speed in tokens per second.
3. **Tell you how to set it up**: the right engine and build for that GPU, driver checks, and copy-paste commands.
4. **Download** the best models for you, with a queue that survives restarts.

It works with NVIDIA, AMD, Intel Arc, Apple Silicon (M1–M6), CPU-only machines, and multi-GPU rigs or clusters.

## Start here

| I want to… | Read |
|---|---|
| Download and run it | [[Installation]] |
| Learn my way around the app | [[Using the App]] |
| Know which engine/build my GPU needs | [[Setup Guide and Engines]] |
| Check if my GPU is supported | [[Supported Hardware]] · [[Older GPUs]] |
| Combine several GPUs | [[Multi-GPU and Clusters]] |
| Know where models are saved | [[Downloads and Storage]] |
| Understand the fit and speed numbers | [[How the Estimates Work]] |
| Fix a problem | [[Troubleshooting]] · [[FAQ]] |
| Add a GPU or help out | [[Contributing]] |

## Quick start

1. Download the file for your system from the **[latest release](https://github.com/Cobolt60dev/can-i-run-it/releases/latest)**.
2. Run it. Your browser opens at `http://localhost:5180`, and your hardware is detected.
3. Click **Auto-pull best models**, or browse the **Ollama library** and **Hugging Face GGUF** tabs and pick your own.

## Privacy

Everything runs on your machine. The app only contacts **ollama.com** and **huggingface.co** to list and download models. There is no account and no telemetry, and nothing about your hardware is sent anywhere.
