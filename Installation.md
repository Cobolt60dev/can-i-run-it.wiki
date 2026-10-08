# Installation

There are two ways to run Can I Run It?:

- **Standalone download (recommended)**: one file with everything built in, nothing to install.
- **From source**: needs Node.js 20 or newer.

## Standalone download

Get the file for your system from the **[latest release](https://github.com/Cobolt60dev/can-i-run-it/releases/latest)**:

| System | File |
|---|---|
| Windows 10/11 (x64) | `can-i-run-it-windows-x64.zip` |
| Linux x64 | `can-i-run-it-linux-x64.tar.gz` |
| Linux ARM64 (DGX Spark, Jetson, Raspberry Pi 5…) | `can-i-run-it-linux-arm64.tar.gz` |
| macOS Apple Silicon (M1–M6) | `can-i-run-it-macos-arm64.tar.gz` |
| macOS Intel | `can-i-run-it-macos-x64.tar.gz` |

### Windows

1. Unzip `can-i-run-it-windows-x64.zip`.
2. Double-click `can-i-run-it-windows-x64.exe`.
3. If **SmartScreen** says "Windows protected your PC", click **More info**, then **Run anyway**. The builds aren't code-signed yet.

### macOS

1. Double-click the `.tar.gz` to unpack it.
2. Right-click `can-i-run-it-macos-arm64` (or `-x64`) and choose **Open**, then **Open** again.
   Or run this in Terminal:
   ```
   xattr -d com.apple.quarantine can-i-run-it-macos-*
   ./can-i-run-it-macos-arm64
   ```

### Linux

```
tar -xzf can-i-run-it-linux-x64.tar.gz
chmod +x can-i-run-it-linux-x64
./can-i-run-it-linux-x64
```

On a server without a desktop, add `--no-open` and browse to `http://<server>:5180`. Note that the app listens only on `127.0.0.1` (see [[FAQ]]).

### What happens on first run

- A console window opens and shows where models will be saved. **Keep it open** while you use the app; close it, or press Ctrl+C, to stop.
- Your browser opens at **http://localhost:5180**.
- A `llms/` folder is created **next to the program**, so you can run it from a USB stick. To use a different drive, set `LLMS_DIR` (see below).
- If you start it a second time while it's already running, it just opens the running copy.

## Run from source

Needs **Node.js 20+**. There are no npm packages to install.

```
git clone https://github.com/Cobolt60dev/can-i-run-it.git
cd can-i-run-it
node server.js --open
```

Or use the launchers:

| OS | Launcher |
|---|---|
| Windows | double-click `start.bat` |
| macOS | double-click `start.command` |
| Linux / macOS terminal | `sh start.sh` |
| Anywhere | `npm start` |

## Settings (environment variables)

| Variable | Default | What it does |
|---|---|---|
| `PORT` | `5180` | Port for the web page |
| `LLMS_DIR` | `llms/` next to the app | Where models are downloaded, e.g. `F:\llms` |
| `OLLAMA_MODELS` | Ollama's default | Where Ollama keeps its models (Ollama's own setting) |
| `HF_TOKEN` | — | Hugging Face token, needed for gated repos (some Llama / Gemma originals) |
| `MAX_PARALLEL` | `2` | How many downloads run at once |
| `OLLAMA_HOST` | `127.0.0.1:11434` | Address of the Ollama API |
| `AUTO_START_OLLAMA` | `1` | Set to `0` to stop the app starting Ollama for you |
| `OLLAMA_LIBRARY_SIZE` | `80` | How many ollama.com families to sync |

**Flags:** `--open` opens the browser (packaged builds do this by default), and `--no-open` doesn't.

### Making a setting permanent

- **Windows** (PowerShell): `[Environment]::SetEnvironmentVariable('LLMS_DIR','F:\llms','User')`, then restart the app.
- **macOS / Linux**: add `export LLMS_DIR=/data/llms` to `~/.zshrc` or `~/.bashrc`.

## Updating

Download the new release and replace the old file. Your models, download queue and settings are kept, because they live in the `llms/` folder and your browser, not inside the program.
