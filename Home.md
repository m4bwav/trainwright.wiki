# trainwright

trainwright is an agent plugin (Claude Code, Copilot, Codex, Cursor, Gemini CLI) for training your own models on a local GPU: image and video LoRAs (ai-toolkit, musubi-tuner, kohya), voice fine-tunes (VoxCPM) and small LLM fine-tunes (Unsloth, TRL QLoRA). Each run is kept as a JSON recipe you can rerun and compare.

The plugin is one skill and one script, `skills/trainwright/scripts/tw.py`. The script needs Python 3.9 or later and nothing outside the standard library, except numpy for `shrink`, `merge` and `diff --weights`. Trainers run as subprocesses. Every verb prints JSON, and exit code 2 means a gate refused.

## Where to go

- [Getting started](Getting-Started): install the plugin and take a recipe from `new` to a dry run.
- [Commands](Commands): every `tw.py` verb, its options and its output.
- [Merging LoRAs](Merging-LoRAs): several LoRAs in one file without one spoiling the other.
- [Command list](Command-List): every command of `tw.py` 0.8.0 with its options, from the tool's own help.
- [Comparing runs](Comparing-Runs): are two runs the same, is a checkpoint better, where does it fail, how small can it get.
- [Recipe format](Recipe-Format): the fields of a recipe and the defaults for each kind.
- [Gates](Gates): what `check` refuses or warns about, licences included.
- [Training on ComfyUI's queue](ComfyUI-Queue): let a training run wait its turn behind renders.
- [FAQ](FAQ) and [Known issues](Known-Issues).
- [Versions and upgrading](Versions-and-Upgrading) and [Development](Development).

## Good to know

- If you trained with ai-toolkit through a version before 0.6.0, that run had no fixed seed. [Versions and upgrading](Versions-and-Upgrading#to-060) says what to do.
- A caption is part of the dataset: change one, and `check` refuses until you hash the folder again.
- `config` writes the settings it chose back into the recipe. The recipe is the record, the YAML file only its copy.
