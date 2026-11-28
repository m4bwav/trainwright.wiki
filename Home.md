# trainwright

trainwright is an agent plugin (Claude Code, Copilot, Codex, Cursor, Gemini CLI) for training your own models on a local GPU: image and video LoRAs (ai-toolkit, musubi-tuner, kohya), voice fine-tunes (VoxCPM) and small LLM fine-tunes (Unsloth, TRL QLoRA). Each run is kept as a JSON recipe you can rerun and compare.

The plugin is one skill and one script, `skills/trainwright/scripts/tw.py`. The script needs Python 3.9 or later and nothing outside the standard library; trainers run as subprocesses. Every verb prints JSON, and exit code 2 means a gate refused.

## Where to go

- [Getting started](Getting-Started): install the plugin and walk a recipe from `new` to a dry run.
- [Commands](Commands): every `tw.py` verb, its options and its output.
- [Recipe format](Recipe-Format): the fields of a recipe and the defaults for each kind.
- [Gates](Gates): what `check` refuses or warns about, with the messages.
- [FAQ](FAQ) and [Known issues](Known-Issues).
- [Versions and upgrading](Versions-and-Upgrading) and [Development](Development).

## What the README leaves out

- `tw.py new` writes `<name>.recipe.json`, and `config` names its file after the recipe: `my-style.ai-toolkit.yaml`, not `my-style.yaml` ([Getting started](Getting-Started)).
- `hash --manifest` hashes caption `.txt` files as well as images, so a caption edit also counts as a dataset change ([Commands](Commands#hash)).
- `check --shallow` skips the dataset hash check, the GPU probe and the disk floor ([Gates](Gates)).
- In 0.1.0, `config --trainer kohya` (or any trainer other than ai-toolkit) without `--out` overwrites the recipe ([Known issues](Known-Issues)).
