Every verb prints one JSON object. Exit codes:

- 0: done.
- 1: wrong use or input that cannot be read (an unknown kind, an existing file, broken JSON). `slices` also exits 1 when it finds a weak value.
- 2: a gate refused, or `leak` found something. The reasons are listed under `fail` or `hits`.

The outputs below come from 0.6.0 on Windows, with a stand-in base file, two pictures and a small script in place of a trainer. The temporary folder is shown as `<tmp>`.

## new

`tw.py new <kind> <name> [--out FILE] [--force]`

Kinds: `image-lora`, `video-lora`, `voice`, `llm`. Writes `<name>.recipe.json` (or `--out`) and refuses to replace an existing file unless `--force` is given.

```sh
python tw.py new image-lora my-style
```

```text
{
 "ok": false,
 "error": "my-style.recipe.json exists; pick a new name or --force"
}
```

```sh
python tw.py new audio x
```

```text
{
 "ok": false,
 "error": "kind must be one of image-lora, video-lora, voice, llm"
}
```

The defaults per kind are on [Recipe format](Recipe-Format).

## hash

`tw.py hash <path> [--manifest] [--source TEXT] [--into RECIPE]`

Without `--manifest`: the sha256 of one file, or one hash for a whole model folder. `--into` writes the path and the hash into the recipe.

```sh
python tw.py hash base.safetensors --into my-style.recipe.json
```

```text
{
 "ok": true,
 "file": "base.safetensors",
 "sha256": "c2f1b96774221247cf2d2908709b53940b2a4c4b23ccc3c9dfad40f74a75c9b9",
 "filled": "base.path, base.sha256"
}
```

With `--manifest`: every picture, video, sound and caption file under the folder, subfolders included, with its hash. `--source` says where the files come from, and `check` fails a file without a source. Give `--into` and the list goes into the recipe; a source you wrote by hand for a single file stays.

```sh
python tw.py hash datasets/my-style --manifest --source "own photos" --into my-style.recipe.json
```

```text
{
 "ok": true,
 "root": "datasets\\my-style",
 "count": 4,
 "left_out": [],
 "filled": "dataset.root, dataset.items",
 "without_source": 0
}
```

`left_out` names files a trainer would not read. Without `--into` the list itself is printed:

```sh
python tw.py hash datasets/my-style --manifest --source "own photos"
```

```text
{
 "ok": true,
 "root": "datasets\\my-style",
 "count": 4,
 "left_out": [],
 "items": [
  {
   "file": "img1.png",
   "sha256": "3f0aadd1667d7b31846d4aa043295e21c03f791d7d4c10ff9a150a71a9d40ea2",
   "source": "own photos"
  },
  {
   "file": "img1.txt",
   "sha256": "80ab943597ec8dc055c3d1efd77b07acc2157f0de60b53ccab7375803a31ecb0",
   "source": "own photos"
  },
  {
   "file": "img2.png",
   "sha256": "7a5e9fd544fdc40e6697937f9fc33daf325ea54d86e8d50ef736fac8513cfad9",
   "source": "own photos"
  },
  {
   "file": "img2.txt",
   "sha256": "f8125d97960d2bea660de8f02d325b5b1b27cd49566ab7760f019036ed38a416",
   "source": "own photos"
  }
 ]
}
```

## check

`tw.py check <recipe> [--shallow]`

Runs the [gates](Gates). `--shallow` leaves out what reads files or the machine: the base and dataset files, the GPU and the free disk space.

## config

`tw.py config <recipe> [--trainer T] [--out FILE]`

For ai-toolkit it writes the trainer's own YAML file next to the recipe:

```sh
python tw.py config my-style.recipe.json
```

```text
{
 "ok": true,
 "trainer": "ai-toolkit",
 "config": "my-style.ai-toolkit.yaml",
 "proven_on_real_trainer": true,
 "chosen": {
  "quant": "qfloat8",
  "quant_te": "qfloat8",
  "noise_scheduler": "flowmatch",
  "timestep_type": "weighted"
 }
}
```

`chosen` lists the settings the recipe had left open. They are ai-toolkit's own defaults for this model, and they go into the recipe too, so the recipe stays the whole record. The file for that recipe:

```yaml
job: "extension"
config:
  name: "my-style"
  process:
    - type: "sd_trainer"
      training_folder: "<tmp>/output"
      training_seed: 42
      device: "cuda:0"
      trigger_word: "mystyle"
      network:
        type: "lora"
        linear: 16
        linear_alpha: 16
      save:
        dtype: "float16"
        save_every: 100
        max_step_saves_to_keep: 50
      datasets:
        - folder_path: "<tmp>/datasets/my-style"
          caption_ext: "txt"
          caption_dropout_rate: 0.05
          resolution:
            - 1024
      train:
        batch_size: 1
        steps: 1000
        gradient_accumulation: 1
        train_unet: true
        train_text_encoder: false
        gradient_checkpointing: true
        noise_scheduler: "flowmatch"
        optimizer: "adamw8bit"
        lr: 0.0001
        dtype: "bf16"
        disable_sampling: false
        timestep_type: "weighted"
      model:
        name_or_path: "<tmp>/base.safetensors"
        quantize: true
        qtype: "qfloat8"
        quantize_te: true
        qtype_te: "qfloat8"
        low_vram: true
        arch: "zimage"
      sample:
        sampler: "flowmatch"
        sample_every: 100
        width: 1024
        height: 1024
        seed: 42
        walk_seed: false
        sample_steps: 25
        guidance_scale: 4.0
        prompts:
          - "a photo"
meta:
  name: "my-style"
  version: "1.0"
  trainwright_recipe: true
```

Any other ai-toolkit setting goes into `config.extra` in the recipe ([Recipe format](Recipe-Format#settings-a-recipe-may-add)). Do not edit the YAML by hand: `run` warns when it differs from the recipe.

The other trainers do not read a recipe. For them `config` lists the settings, and the skill's reference pages say which flag each one becomes:

```sh
python tw.py config my-style.recipe.json --trainer kohya
```

```text
{
 "ok": true,
 "trainer": "kohya",
 "config": "my-style.kohya.json",
 "proven_on_real_trainer": false,
 "note": "a list of settings, not a file kohya reads: map them with references/image.md, smoke-test a few steps, start it with tw.py run <recipe> -- <command>"
}
```

## run

`tw.py run <recipe> <config> [--dry]` starts ai-toolkit. `tw.py run <recipe> -- <command ...>` starts any other trainer.

Both run the full gates first and refuse when one fails. The trainer's output goes to `<recipe>.log`. Command, log, start, end, exit code, the hash of the config file and the commit of the trainer go into the recipe's `runs`.

`--dry` shows the command and starts nothing:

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

ai-toolkit's Python and `run.py` come from `hosts.json` ([Install ai-toolkit](Install-AI-Toolkit#tell-trainwright-where-it-is)). With a command of your own, here a stand-in script:

```sh
python tw.py run my-style.recipe.json -- python train.py output/my-style/my-style.safetensors 42
```

```text
{
 "ok": true,
 "run": {
  "started": "2026-12-22T11:52:04",
  "cmd": [
   "python",
   "train.py",
   "output/my-style/my-style.safetensors",
   "42"
  ],
  "steps": 1000,
  "log": "my-style.recipe.log",
  "ended": "2026-12-22T11:52:05",
  "exit": 0
 },
 "warn": []
}
```

`run` has no `--steps`: a smoke run is a copy of the recipe, made with `rerun --steps`.

## rerun

`tw.py rerun <recipe> <new-name> [--steps N]`

Writes `<new-name>.recipe.json` beside the old one, with the same base, dataset, config and seed, no runs, scores or pick, and an output folder of its own. `rerun_of` points back to the first recipe. Then the gates run on the copy.

```sh
python tw.py rerun my-style.recipe.json my-style-r2
```

```text
{
 "ok": true,
 "recipe": "my-style-r2.recipe.json",
 "fail": [],
 "warn": [],
 "note": "same seed, config and dataset hashes; compare with tw.py diff after the run"
}
```

With `--steps` the copy trains only that many steps. Use it to prove a new setup before the long run:

```sh
python tw.py rerun my-style.recipe.json my-style-smoke --steps 5
```

```text
{
 "ok": true,
 "recipe": "my-style-smoke.recipe.json",
 "fail": [],
 "warn": [],
 "note": "a copy that trains 5 steps: tw.py config and tw.py run it to prove the setup"
}
```

## record

`tw.py record <recipe> [--score name=value ...] [--pick NAME] [--files FILE ...] [--vocab N]`

A score that looks like a number is stored as one, anything else as text; `nan` and `inf` are refused. `--files` stores each file with its hash. `still_missing` lists `picked` and `scores` while they are empty.

```sh
python tw.py record my-style.recipe.json --score style_match=0.82 --score "note=best at 300" --pick step_300 --files output/my-style/my-style.safetensors
```

```text
{
 "ok": true,
 "recipe": "my-style.recipe.json",
 "still_missing": [],
 "warn": []
}
```

For a language model, give the size of the vocabulary once. `record` then warns when the loss is no better than guessing:

```sh
python tw.py record my-style-r3.recipe.json --score eval_loss=10.9 --vocab 65536
```

```text
{
 "ok": true,
 "recipe": "my-style-r3.recipe.json",
 "still_missing": [
  "picked"
 ],
 "warn": [
  "LOSS-AT-CHANCE: eval_loss 10.9 >= 0.9 x ln(65536) = 9.98; nothing learned, or labels or template broken"
 ]
}
```

## diff, compare, slices, shrink

These four compare runs and results, and have a page of their own: [Comparing runs](Comparing-Runs).

## merge

Puts several LoRAs of one base into one file: [Merging LoRAs](Merging-LoRAs).

## leak

`tw.py leak [--root DIR] [--allow-no-terms]`

Scans the files git tracks under `DIR` (every file when it is no git repository) before you publish it, and reports:

- weights and media files, except pictures under `.github/images/` and `.claude-plugin/`;
- IPv4 addresses other than 127.0.0.1 and 0.0.0.0;
- a home folder with a user name in it;
- any term from your `leak-terms.txt`, by its line number only, so that the report never prints the term.

```sh
python tw.py leak --root repo
```

```text
{
 "ok": false,
 "files": 2,
 "terms_from": "<tmp>\\home\\leak-terms.txt",
 "hits": [
  {
   "file": "lora.safetensors",
   "why": "media or weights file"
  },
  {
   "file": "README.md",
   "why": "sidecar term #1"
  }
 ]
}
```

Without a term list it refuses instead of passing:

```text
{
 "ok": false,
 "fail": [
  "no leak-terms.txt in TRAINWRIGHT_HOME: the scan would prove nothing"
 ]
}
```

`--allow-no-terms` runs the other checks without a list.
