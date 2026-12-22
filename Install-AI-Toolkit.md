trainwright writes the training config and runs the trainer, but the training itself is done by a separate program. **ai-toolkit** (by Ostris, MIT licensed) is the one trainwright writes a ready config for. musubi-tuner, kohya, Unsloth, TRL and VoxCPM are set up from their own guides and started with `tw.py run <recipe> -- <command>` ([Commands](Commands#run)). You can write recipes, hash datasets and run `check` without any trainer.

## What you need first

- **An NVIDIA graphics card.** ai-toolkit trains on NVIDIA cards with CUDA. How much memory the card needs depends on the model: the image LoRA runs here used a 16 GB RTX 5060 Ti. Cards with less memory may work on smaller models or with low-memory settings, not tested here. A Mac (Apple Silicon) is experimental upstream and not tested here; AMD cards are not supported by the steps below.
- **A current NVIDIA driver.** Check with `nvidia-smi` (below). If it is missing or old, get the driver for your card from <https://www.nvidia.com/en-us/drivers/> and restart. You do not install CUDA itself: the PyTorch download below brings what it needs.
- **[Git](Install-Git)** and **[Python](Install-Python)**: ai-toolkit wants Python 3.10 or later, 3.12 recommended (the trainwright script alone is happy with 3.9).
- **Disk space.** trainwright's disk gate refuses a run with less than 20 GB free by default (`disk_floor_gb` in `hosts.json`). Base models alone are tens of gigabytes.

## Check the card

```sh
nvidia-smi --query-gpu=name,driver_version,memory.total --format=csv
```

<!-- outputs: skip (each computer prints its own) -->
```text
name, driver_version, memory.total [MiB]
NVIDIA GeForce RTX 5060 Ti, 621.47, 16311 MiB
```

That is from Windows 11 on 2026-12-06. trainwright calls the same command before a run to warn when another job is using the card.

## Windows

These steps follow the manual install in ai-toolkit's README (<https://github.com/ostris/ai-toolkit#manual-installation>, read 2026-12-06). The README also offers a newer one-click manager (`run_windows.bat`), marked experimental there and not tested here.

1. Open PowerShell in the folder that should hold ai-toolkit (for example `D:\AI`).
2. Download it and make its own Python environment:

   ```sh
   git clone https://github.com/ostris/ai-toolkit.git
   cd ai-toolkit
   python -m venv venv
   .\venv\Scripts\activate
   ```

3. Install PyTorch with CUDA first, then the rest. Copy the exact `torch` line from the README, since its versions change; on 2026-12-06 it read:

   ```sh
   pip install --no-cache-dir torch==2.13.0 torchvision==0.28.0 torchaudio==2.11.0 --index-url https://download.pytorch.org/whl/cu130
   pip install -r requirements.txt
   ```

   This downloads several gigabytes.

## macOS

Not tested on macOS. ai-toolkit's README marks Apple Silicon support experimental, through its manager script `run_mac.zsh`; read <https://github.com/ostris/ai-toolkit#installation>, 2026-12-06.

## Linux

Not tested on Linux; written from the same README, read 2026-12-06. The steps match Windows with `python3` and `source venv/bin/activate` in place of `.\venv\Scripts\activate`.

## Check the install

With the environment active, ask PyTorch whether it sees the card:

```sh
python -c "import torch; print(torch.__version__, torch.cuda.is_available(), torch.cuda.get_device_name(0))"
```

<!-- outputs: skip (each computer prints its own) -->
```text
2.13.0+cu130 True NVIDIA GeForce RTX 5060 Ti
```

That is from this PC on 2026-12-06 (Python 3.12.14 in the venv). `False` means PyTorch cannot use the card; see [Troubleshooting](Troubleshooting#ai-toolkit).

## Tell trainwright where it is

trainwright reads trainer locations from `hosts.json` in the folder named by `TRAINWRIGHT_HOME` (default `~/.trainwright`, so `C:\Users\<you>\.trainwright\hosts.json` on Windows). Create it with the venv's Python and ai-toolkit's `run.py`, using forward slashes:

```json
{"trainers": {"ai-toolkit": {"python": "D:/AI/ai-toolkit/venv/Scripts/python.exe", "entry": "D:/AI/ai-toolkit/run.py"}}}
```

On Linux and macOS the Python is `venv/bin/python`. Then a dry run shows the command trainwright would start, and starts nothing:

```sh
python tw.py run my-style.recipe.json my-style.ai-toolkit.yaml --dry
```

```text
{
 "ok": true,
 "fail": [],
 "warn": [],
 "dry": true,
 "would_run": [
  "/opt/ai-toolkit/venv/bin/python",
  "/opt/ai-toolkit/run.py",
  "<tmp>\\my-style.ai-toolkit.yaml"
 ]
}
```

That comes from the walk-through on [Getting started](Getting-Started), whose `hosts.json` names a made-up Linux path. Yours shows the two paths you wrote.

## Models

ai-toolkit downloads the base model the config names the first time it trains, often from Hugging Face. Some bases need you to accept a licence on Hugging Face and log in first (`hf auth login`); check the base's licence before training, since trainwright's licence gate carries it into the recipe.
