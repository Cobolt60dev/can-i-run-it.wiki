# Contributing

Pull requests and issues are welcome at **https://github.com/Cobolt60dev/can-i-run-it**.

## The most useful contributions

1. **Real speed numbers**: GPU, model, quant, context and measured tok/s. Open an issue.
2. **Missing GPUs**: add them to `data/hardware.json`.
3. **Engine support changes**: update the rules in `public/advisor.js` when vendors add or drop support.

## Adding a GPU

`data/hardware.json` groups GPUs by family. Each entry looks like this:

```json
{ "id": "rtx5080", "name": "RTX 5080", "vram": 16, "bw": 960, "kind": "gpu" }
```

| Field | Meaning |
|---|---|
| `id` | Unique, lowercase, no spaces |
| `name` | As people know it. Detection matches on it, so include the model number, e.g. `RTX 4060 Ti 16GB`, `RX 7900 XTX` |
| `vram` | GB |
| `bw` | Memory bandwidth in GB/s (from the spec sheet) |
| `kind` | `gpu` (discrete), `unified` (Apple / Strix Halo / DGX Spark) or `cpu` |
| `usable` | Optional, for `unified`: how many GB the GPU may use |

Laptop GPUs need "Laptop" in the name. If a new architecture also needs advisor rules (compute capability or ROCm `gfx` target), add a pattern to the `ARCH` table at the top of `public/advisor.js`.

## Project layout

```
server.js                 Node server: detection, ollama.com sync, HF search/scan, download queue
public/advisor.js         GPU architecture rules → engines, builds, drivers, setup steps
public/app.js             UI: fit/speed model, multi-GPU pool, model picks
public/index.html, styles.css
data/hardware.json        hardware list
data/ollama-catalog.json  curated notes merged into the live Ollama library
scripts/build.js          single-file executable builder (Node SEA)
.github/workflows/release.yml   builds and publishes all platforms on v* tags
```

There are no npm dependencies. Please keep it that way, because it's what lets the app run anywhere.

## Running and testing locally

```
node server.js --open
```

Use a separate port and folder so you don't disturb a copy you're actually using:
```
PORT=5181 LLMS_DIR=./llms-dev AUTO_START_OLLAMA=0 node server.js
```

## Building the standalone executable

```
npm run build        # → dist/can-i-run-it-<os>-<arch>[.exe]
```

This uses [Node.js Single Executable Applications](https://nodejs.org/api/single-executable-applications.html), and embeds `public/` and `data/*.json` in the file.

## Releasing

Push a tag:
```
git tag -a v1.0.1 -m "Can I Run It? 1.0.1"
git push origin v1.0.1
```

GitHub Actions builds Windows x64, Linux x64/ARM64 and macOS ARM64/x64, smoke-tests them, and publishes a Release. **Actions → Build & release → Run workflow** builds without releasing.
