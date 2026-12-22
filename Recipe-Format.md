A recipe is one JSON file. `tw.py new` writes this skeleton, shown for `image-lora`:

```json
{
 "trainwright": 1,
 "name": "my-style",
 "kind": "image-lora",
 "use": "personal",
 "trainer": {
  "name": "ai-toolkit",
  "version": ""
 },
 "base": {
  "name": "",
  "path": "",
  "arch": "",
  "sha256": "",
  "licence": "",
  "terms_ok": "",
  "gated": false
 },
 "dataset": {
  "root": "",
  "items": [],
  "captions": "",
  "subject": "",
  "consent": "",
  "licence": ""
 },
 "config": {
  "rank": 16,
  "alpha": 16,
  "lr": 0.0001,
  "steps": 1000,
  "batch": 1,
  "resolution": 1024,
  "save_every": 100,
  "seed": 42,
  "quant": "auto",
  "low_vram": true,
  "trigger": ""
 },
 "eval": {
  "sheet": [],
  "strengths": [
   0.0,
   0.6,
   0.8,
   1.0
  ],
  "judge": "artwright-judge",
  "scores": {},
  "picked": ""
 },
 "runs": [],
 "output": {
  "dir": "",
  "files": []
 }
}
```

| field | meaning |
|---|---|
| `trainwright` | format version, `1` in every release so far |
| `name`, `kind` | name of the run and its kind |
| `use` | `personal`, `sellable` or `public-release`; the [licence gate](Gates#licences) depends on it |
| `trainer` | `name`, and `version`: the commit of the trainer at the last run, written by `run` |
| `base` | the model you train on. `arch` is ai-toolkit's name for it; `hash --into` fills `path` and `sha256`; `terms_ok` holds what you checked in its licence |
| `dataset` | `root` and `items` come from `hash --manifest --into`; `subject` and `consent` are for a real person; `licence` is what the data allows |
| `config` | training settings |
| `eval` | `sheet` (test prompts that are no captions), `strengths` to render at, `judge`, then `scores` and `picked` from `record` |
| `runs` | one entry per `run`: command, log, start, end, exit code, hash of the config file |
| `output` | `dir`, a folder that ends in the run's name; `files` from `record` |

## Per kind

| kind | default trainer | other trainers | changes to the defaults |
|---|---|---|---|
| `image-lora` | ai-toolkit | musubi-tuner, kohya | none |
| `video-lora` | musubi-tuner | ai-toolkit | resolution 512, 33 frames, block swap 20 |
| `voice` | voxcpm | none | batch 2, gradient accumulation 8, no resolution, quant or strengths |
| `llm` | unsloth | trl | lr 2e-4, 500 steps, 4-bit, sequence length 2048, no resolution or strengths |

## Settings a recipe may add

These are not in the skeleton. The ai-toolkit config takes them from `config`:

| key | meaning |
|---|---|
| `quant` | `auto` (default) takes ai-toolkit's own choice for the model; else `""` for none, or a type such as `qfloat8`, `convrot8`, `uint3` |
| `quant_te` | the same for the text encoder |
| `noise_scheduler`, `timestep_type` | `auto` or missing: ai-toolkit's own choice for the model |
| `grad_accum` | gradient accumulation, default 1 |
| `frames` | frames per clip for a video LoRA, default 33 |
| `sample_steps`, `guidance` | for the sample pictures the trainer makes on the way |
| `disable_sampling` | `true` to make none |
| `extra` | any other setting of ai-toolkit, in the trainer's own structure |

`config` writes what it chose for the first three rows back into the recipe.

`extra` is merged into the config last. To train a turbo model through an adapter, or to go on from an older LoRA on purpose:

```json
"extra": {
  "model": {"assistant_lora_path": "ostris/zimage_turbo_training_adapter/zimage_turbo_training_adapter_v2.safetensors"},
  "network": {"pretrained_lora_path": "output/my-style/my-style_000000300.safetensors"}
}
```

Outside `config`:

- `base.revision`: the commit of a model that is named by its Hugging Face id.
- `dataset.terms_ok`: like `base.terms_ok`, for the data.
- `eval.vocab`: vocabulary size of a language model, written by `record --vocab`.
- `eval.window`, `eval.stride`, `eval.tokens_hash`, `eval.tokenizer`, `eval.decode`: how scores were measured. `diff` refuses to compare scores when these differ.
- `eval.slices`: written by `slices --save-to`.
