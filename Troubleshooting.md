# Troubleshooting

### Windows says "Windows protected your PC"
The builds aren't code-signed yet. Click **More info**, then **Run anyway**.

### macOS says the app "can't be opened" or "is damaged"
It's quarantined because it was downloaded from the internet. Right-click the file and choose **Open**, or run:
```
xattr -d com.apple.quarantine can-i-run-it-macos-*
```

### The browser didn't open
Go to **http://localhost:5180** yourself. On Linux without a desktop, start it with `--no-open`.

### "Port 5180 is in use by another program"
Something else is using that port. Start the app on another one, e.g. `PORT=5190` (PowerShell: `$env:PORT=5190`), then run it again.

### The header says "Ollama offline"
- Click **Start** in the header, or start Ollama yourself.
- If Ollama isn't installed: **Windows** `winget install --id Ollama.Ollama`, **macOS** `brew install ollama`, **Linux** `curl -fsSL https://ollama.com/install.sh | sh`.

### My Ollama models don't show up
Ollama is probably using a different model folder from the one your models are in. Check `OLLAMA_MODELS`, then fully quit and restart Ollama (including the tray app) so it picks the setting up.

### The Ollama tab says "Offline catalog only"
ollama.com couldn't be reached, or its page layout has changed. The app falls back to its built-in list. Click **Retry**, and if it keeps happening, please open an issue.

### A download stalls or fails
- Click **Retry** or **Resume**. Partial data is kept.
- **"Access denied (HTTP 401/403)"**: the repo is gated or no longer exists. Accept the licence on huggingface.co and set `HF_TOKEN`.
- **"Ollama is not running…"**: start Ollama, then click Retry.

### My AMD GPU runs on CPU
Ollama only accelerates supported cards. Check the **Setup guide**. RX 6700/6600 on Linux need `HSA_OVERRIDE_GFX_VERSION=10.3.0`. For other cards, use **llama.cpp's Vulkan build** or **LM Studio (Vulkan)**.

### Detect picked the wrong GPU or showed no VRAM
Choose your GPU from the list, or use **Custom…** and type in its VRAM and bandwidth. Please also open an issue with the GPU name that Detect showed.

### I closed the app partway through a download
Start it again. Unfinished downloads resume automatically.

### Speeds are very different from the estimate
That's possible. See [[How the Estimates Work]], and consider sharing your numbers in an issue so the estimates can be calibrated.
