# FAQ

**Is it free?**
Yes. It's open source under the Apache License 2.0.

**Does it send my data anywhere?**
No. It runs on your machine and only contacts ollama.com and huggingface.co to list and download models. There's no account and no telemetry.

**Do I need Ollama?**
No. Ollama is the easiest engine for most people, and the app can pull Ollama models. But Hugging Face GGUF files download straight to disk and work with llama.cpp, LM Studio, KoboldCpp, Jan and others. The Setup guide tells you which engine suits your GPU.

**Do I need Node.js?**
Only if you run from source. The standalone downloads have Node built in.

**Can I use it on a headless server?**
Yes. Start it with `--no-open`. It listens on `127.0.0.1` only, so to reach it from another machine use an SSH tunnel: `ssh -L 5180:localhost:5180 user@server`, then open http://localhost:5180 locally.

**Can I ask about hardware I don't own?**
Yes. Pick any GPU, Mac or multi-GPU pool from the list. It's a good way to plan an upgrade ("would a 3090 run 70B?").

**Why does a model show "GPU + CPU" when it's smaller than my VRAM?**
Context length needs memory too (the KV cache), and the desktop and driver use some VRAM. Try a shorter context, or see [[How the Estimates Work]].

**Why is gpt-oss / qwen3-30b fast even when it doesn't fit?**
They're MoE (mixture-of-experts) models. Only a few billion parameters are active for each token, so offloading hurts much less.

**What's a "quant"? Which one should I choose?**
A compressed version of the model. Q4_K_M is the usual sweet spot. Q5/Q6/Q8 are higher quality but bigger, and IQ quants are smaller but slower on older hardware. The app picks one for you, and you can change it.

**Will it run on my phone?**
No. It's for Windows, macOS and Linux PCs and servers.

**Where are my models?**
See [[Downloads and Storage]].

**How do I update?**
Download the new release and replace the old file. Your models and queue are kept.
