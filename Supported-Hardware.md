# Supported Hardware

The hardware list has about 140 entries, kept in [`data/hardware.json`](https://github.com/Cobolt60dev/can-i-run-it/blob/main/data/hardware.json). Each one stores its **VRAM** and **memory bandwidth**, which together decide what fits and how fast it runs.

| Family | Included |
|---|---|
| **NVIDIA GeForce** | RTX 50 (incl. laptop), RTX 40 (incl. laptop), RTX 30, RTX 20, GTX 16/10/9/700 |
| **NVIDIA workstation / data centre** | RTX PRO 6000 Blackwell, RTX 6000/5000/4000 Ada, RTX A6000/A5000/A4000, L40S, A100, H100, V100, P100, P40, M40, K80, DGX Spark |
| **AMD** | RX 9000, RX 7000, RX 6000, RX 5700, RX 580, Radeon VII, Radeon AI PRO R9700, Instinct MI100/MI50, Ryzen AI Max+ 395 (Strix Halo) |
| **Intel** | Arc B580/B570, A770/A750/A380 |
| **Apple** | M1 through **M6**, including Pro / Max / Ultra (M5 Pro, M5 Max, M5 Ultra up to 512 GB) |
| **Other** | **No GPU (CPU only)**, **Multi-GPU pool…**, **Custom…** |

## Not in the list?

- Click **Detect**. If your GPU isn't recognised but its VRAM can be read, it's set up as **Custom** automatically.
- Choose **Custom…** and enter the **VRAM (GB)** and **bandwidth (GB/s)** from the GPU's spec sheet.
- Or add it for everyone. See [[Contributing]].

## How detection works

| Platform | Source |
|---|---|
| NVIDIA (any OS) | `nvidia-smi`: name, VRAM, driver, compute capability, highest CUDA version |
| AMD / Intel on Windows | Display-adapter registry keys (the real VRAM; WMI caps it at 4 GB) |
| AMD on Linux | sysfs (`/sys/class/drm`) for VRAM, and `rocminfo` for names and `gfx` targets |
| Apple | `sysctl` chip name; unified memory = system RAM |
| CPU | Model, threads; on Linux the AVX2 / AVX-512 / AMX flags |

## Unified memory (Apple, Strix Halo, DGX Spark)

The GPU shares system RAM. By default the app assumes about **72%** of it is usable by the GPU on Macs, about **96 GB of 128 GB** on Strix Halo, and **112 GB of 128 GB** on DGX Spark. On those machines the System RAM setting is hidden, because there's no separate RAM to offload into.

See also [[Older GPUs]] and [[Multi-GPU and Clusters]].
