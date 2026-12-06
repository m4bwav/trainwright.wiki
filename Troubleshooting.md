Errors a missing or wrong prerequisite gives, and their fixes. For gate failures from `tw.py check`, see [Gates](Gates); for bugs, [Known issues](Known-Issues).

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` when `tw.py` starts.** The Python is older than 3.9. Install a newer one.

## Trainer not set up

- **`no install for trainer 'ai-toolkit' in ...hosts.json (trainers.ai-toolkit.python and .entry)`.** trainwright does not know where the trainer is. Create `hosts.json` as in [Tell trainwright where it is](Install-AI-Toolkit#tell-trainwright-where-it-is). Recipes, hashes and `check --shallow` work without it.

## ai-toolkit

- **`torch.cuda.is_available()` prints `False`.** The CPU-only PyTorch got installed, or the NVIDIA driver is missing. Run `nvidia-smi`; if it fails, install the driver from <https://www.nvidia.com/en-us/drivers/> and restart. Otherwise, in the venv, uninstall `torch torchvision torchaudio` and run the README's `torch` line again, with its `--index-url`.
- **`'git' is not recognized`.** See [Install Git](Install-Git), then open a new terminal.
- **Out of memory (`CUDA out of memory`) during training.** The model is too big for the card at these settings. Try a smaller base, a lower resolution, or ai-toolkit's low-memory options; stop other GPU jobs first (trainwright warns when the card is busy).
- **The trainer downloads nothing and fails on the base model.** The base may need a Hugging Face login and an accepted licence; see [Models](Install-AI-Toolkit#models).

## Ollama

- **`'ollama' is not recognized`.** See [Install Ollama](Install-Ollama). Only LLM shipping needs it.
- **`ollama create` cannot connect on Windows.** Use `127.0.0.1` rather than `localhost` in any URL; Ollama listens on IPv4.
