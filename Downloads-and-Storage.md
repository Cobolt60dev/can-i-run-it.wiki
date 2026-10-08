# Downloads and Storage

## Where models go

| What | Folder |
|---|---|
| Hugging Face GGUF files | `<LLMS_DIR>/huggingface/<user>__<repo>/` |
| Uncensored GGUF files | `<LLMS_DIR>/uncensored/<user>__<repo>/` |
| Ollama models | Ollama's own store (see below) |
| Download queue | `<LLMS_DIR>/.queue.json` |
| ollama.com catalogue cache | `<LLMS_DIR>/.cache/ollama-library.json` (refreshed every 24 h) |

`LLMS_DIR` defaults to a `llms/` folder next to the program. Point it at a bigger drive with the `LLMS_DIR` environment variable (see [[Installation]]).

GGUF files work with **llama.cpp, LM Studio, KoboldCpp, Jan** and others. Vision models also get their `mmproj` projector file.

## Ollama's model store

Ollama keeps every model in a single store, so Ollama pulls can't be sorted into sub-folders.

- If `OLLAMA_MODELS` is set, Ollama uses that folder.
- If Ollama **isn't running** when the app starts (or when a pull begins), the app starts `ollama serve` itself, using `OLLAMA_MODELS` or `<LLMS_DIR>/ollama`. That Ollama keeps running after you close the app. Set `AUTO_START_OLLAMA=0` to turn this off.
- If Ollama is already running (e.g. the tray app), it uses its own configured folder.

**Moving Ollama's models to another drive**: quit Ollama, move the `models` folder (`%USERPROFILE%\.ollama\models` on Windows, `~/.ollama/models` on macOS/Linux), set `OLLAMA_MODELS` to the new location, then start Ollama again.

## Uncensored models

Repos whose names contain **uncensored, abliterated, heretic, nsfw, unfiltered, unaligned, dolphin** or **lexi-** are tagged **Uncensored**, and their GGUF files are saved to `uncensored/`, separate from mainstream models. They're **never auto-pulled**. Use **Scan for uncensored models** in the Hugging Face tab, or the **Uncensored** filter in the Ollama tab.

## The download queue

- Two downloads run at once (`MAX_PARALLEL`).
- **Pause** stops a download and keeps the partial file (`.part` for GGUF, partial blobs for Ollama). **Resume** continues from the same point.
- The queue is saved to `.queue.json`. If you close the app, reboot, or it crashes, **unfinished downloads resume automatically** the next time it starts.
- Hugging Face downloads use HTTP range requests, so a resumed download doesn't start over.
- **Gated repos** (some Llama and Gemma originals) need you to accept the licence on huggingface.co and start the app with `HF_TOKEN` set.

## Disk space

The header shows the free space on the drive holding `LLMS_DIR`. The selection bar and the confirmation dialog warn you if your downloads won't fit.
