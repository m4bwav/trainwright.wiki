New to this? Do these in order, skipping any you already have.

1. Python 3.9 or later, for `tw.py`. Skip if `python --version` prints 3.9 or later; otherwise see [Install Python](Install-Python).
2. To train for real: an NVIDIA card with a current driver, [Git](Install-Git), and a trainer such as [ai-toolkit](Install-AI-Toolkit). Recipes, hashes, gates and dry runs work without them.
3. Optional, for small LLMs only: [Ollama](Install-Ollama), to load the result.
4. The plugin, as in [Install](#install) below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

```sh
claude plugin marketplace add m4bwav/trainwright
claude plugin install trainwright@trainwright
```

Then ask your agent things like "train a style LoRA on this folder" or "redo that training run exactly", and the skill drives `tw.py`. You can also run the script yourself, as below. This walk-through was run with 0.6.0 on Windows and Python 3.14, against a stand-in base file and two pictures. No trainer ran in it.

## Private settings

Facts about your machine live outside the repository, in the folder named by `TRAINWRIGHT_HOME` (default `~/.trainwright`):

- `hosts.json`: where ai-toolkit is (`trainers.ai-toolkit.python` and `.entry`) and how much disk space must stay free (`disk_floor_gb`, default 20). Two lists are optional: `banned_for_sale`, bases you never sell with, and `avoid_bases`, bases you would rather not use.
- `leak-terms.txt`: one private term per line, for `tw.py leak`.

The walk-through used this `hosts.json`:

```json
{"disk_floor_gb": 1, "trainers": {"ai-toolkit": {"python": "/opt/ai-toolkit/venv/bin/python", "entry": "/opt/ai-toolkit/run.py"}}}
```

## 1. A recipe

```sh
python tw.py new image-lora my-style
```

```text
{
 "ok": true,
 "recipe": "my-style.recipe.json",
 "next": "write use, base.name, base.licence, base.arch and output.dir (<folder>/<name>); tw.py hash --into fills base and dataset; then tw.py check"
}
```

A fresh recipe fails `check`, and the messages say what is missing:

```sh
python tw.py check my-style.recipe.json --shallow
```

```text
{
 "ok": false,
 "fail": [
  "base.name is empty",
  "base.path is empty",
  "base.licence is empty",
  "base.sha256 is empty (tw.py hash <file or folder> --into <recipe>; for a Hugging Face id write the commit into base.revision)",
  "dataset.items is empty (tw.py hash <folder> --manifest --source \"<where from>\" --into <recipe> fills it)",
  "output.dir is empty: write <folder>/<name>. Without it the trainer uses its own default folder, where an older run of this name would be resumed"
 ],
 "warn": [
  "dataset.licence is empty: the run stays personal until it says what the data allows",
  "base.arch is empty: ai-toolkit then loads the base as SD 1.5; write zimage, flux2_klein_4b, sdxl ... (references/image.md)"
 ]
}
```

## 2. Hash the base and the pictures

```sh
python tw.py hash base.safetensors --into my-style.recipe.json
python tw.py hash datasets/my-style --manifest --source "own photos" --into my-style.recipe.json
```

`--into` writes path and hashes into the recipe. Both outputs are on [Commands](Commands#hash).

## 3. Fill in the rest by hand

Open `my-style.recipe.json` and write:

- `use`: `personal`, `sellable` or `public-release`. The licence gate depends on it.
- `base.name`, `base.licence` and `base.arch`. For Z-Image that is `Z-Image`, `apache-2.0` and `zimage`; more names are in the skill's [image page](https://github.com/m4bwav/trainwright/blob/main/skills/trainwright/references/image.md).
- `dataset.licence`: `own` for your own pictures, else the licence they came under.
- `output.dir`: a folder that ends in the name of the run, `output/my-style`.

A dataset of a real person also needs `dataset.subject` and `dataset.consent` ([Gates](Gates#consent)).

```sh
python tw.py check my-style.recipe.json --shallow
```

```text
{
 "ok": true,
 "fail": [],
 "warn": []
}
```

## 4. Write the trainer's config and try it

```sh
python tw.py config my-style.recipe.json
python tw.py run my-style.recipe.json my-style.ai-toolkit.yaml --dry
```

`config` writes `my-style.ai-toolkit.yaml` and tells which settings it chose. The dry run prints the command it would start, and starts nothing. Both outputs are on [Commands](Commands#config).

Before a run of hours, train a few steps in a copy:

```sh
python tw.py rerun my-style.recipe.json my-style-smoke --steps 5
python tw.py config my-style-smoke.recipe.json
python tw.py run my-style-smoke.recipe.json my-style-smoke.ai-toolkit.yaml
```

Then start the real one the same way. `run` refuses when a gate fails, writes the trainer's output to `my-style.recipe.log` and adds the run to the recipe.

## 5. Pick a checkpoint and record it

The trainer saves every 100 steps. Render the same prompts with each saved step and with the base alone, and pick by eye: the best one is often early. Then write it down:

```sh
python tw.py record my-style.recipe.json --score style_match=0.82 --score "note=best at 300" --pick step_300 --files output/my-style/my-style.safetensors
```

Next: [Comparing runs](Comparing-Runs), or [Commands](Commands) for the rest.
