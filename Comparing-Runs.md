Four questions after a training run, and the verb that answers each:

- What differs between two recipes, and did both runs give the same LoRA? [`diff`](#diff)
- Is one checkpoint better than the other, or is it chance? [`compare`](#compare)
- Which kind of picture fails? [`slices`](#slices)
- How small can the LoRA get? [`shrink`](#shrink)

The outputs come from 0.6.0 with made-up results and a stand-in for the trainer, as on [Commands](Commands).

## diff

`tw.py diff <a> <b> [--weights]`

Compares two recipes: settings, dataset files and scores. Here the learning rate of the second one was halved:

```sh
python tw.py diff my-style.recipe.json my-style-r2.recipe.json
```

```text
{
 "ok": true,
 "same_recipe": false,
 "recipe_differences": {
  "config.lr": [
   0.0001,
   5e-05
  ]
 },
 "dataset_changes": {
  "added": [],
  "removed": [],
  "changed": []
 },
 "scores": {
  "note": [
   "best at 300",
   null
  ],
  "style_match": [
   0.82,
   null
  ]
 }
}
```

When the two were scored on different evaluation setups (`eval.window`, `eval.stride`, `eval.tokens_hash`, `eval.tokenizer`, `eval.decode`), `diff` refuses with `EVAL-MISMATCH` instead of setting the scores side by side.

`--weights` (needs numpy) also compares what the two LoRAs add to the model. `cosine` 1.0 means the same run; near 0 means two runs that share nothing. Two real runs of 200 steps from one recipe gave 0.9997. In this example the recipes agree, but the stand-in trainer got another seed:

```sh
python tw.py diff my-style.recipe.json my-style-r3.recipe.json --weights
```

```text
{
 "ok": true,
 "same_recipe": true,
 "recipe_differences": {},
 "dataset_changes": {
  "added": [],
  "removed": [],
  "changed": []
 },
 "scores": {
  "note": [
   "best at 300",
   null
  ],
  "style_match": [
   0.82,
   null
  ]
 },
 "weights": {
  "a": "output\\my-style\\my-style.safetensors",
  "b": "output\\my-style-r3\\my-style-r3.safetensors",
  "layers": 6,
  "only_in_one": 0,
  "cosine": -0.00207,
  "size_b_over_a": 1.0,
  "furthest_layer": [
   "lora_unet_block_3",
   -0.005492
  ]
 },
 "warn": [
  "the recipes agree and the weights do not: another trainer commit, a config edited by hand, or a seed the trainer never read"
 ]
}
```

Do this once for every trainer you use, with two short runs. It is the only way to notice a seed or a setting that never reached the trainer.

## compare

`tw.py compare --paired <a.jsonl> <b.jsonl> [--pairs K]`

Is one checkpoint better than the other, or is it chance? Each file has one line per item, `{"id": 1, "correct": true}`. The test (exact McNemar) looks only at the items where the two disagree. When you compare K pairs of checkpoints, `--pairs K` makes the threshold stricter.

```sh
python tw.py compare --paired step200.jsonl step600.jsonl
```

```text
{
 "ok": true,
 "items": 300,
 "acc_a": 0.7,
 "acc_b": 0.67,
 "only_a_right": 15,
 "only_b_right": 6,
 "p": 0.078354,
 "threshold": 0.05,
 "verdict": "not distinguishable",
 "warn": []
}
```

Three points better on 300 items, and still no proof. Under 200 items `warn` says that any ranking is only a hint.

## slices

`tw.py slices <results.jsonl> [--min-n 10] [--threshold 0.5] [--save-to RECIPE]`

Where does the model fail? Each line holds the attributes of one test picture and its verdict: `{"attrs": {"light": "night", "view": "front"}, "pass": false}`, or a `score` that counts as a pass from `--threshold` on. A value is `WEAK` when even the upper end of its 95 % interval lies below the overall rate; under `--min-n` items it is `too few`.

```sh
python tw.py slices sheet.jsonl
```

```text
{
 "ok": false,
 "items": 120,
 "overall": 0.8333,
 "z": 1.96,
 "slices": {
  "light=day": {
   "n": 90,
   "rate": 1.0,
   "ci": [
    0.9591,
    1.0
   ]
  },
  "light=night": {
   "n": 30,
   "rate": 0.3333,
   "ci": [
    0.1923,
    0.5122
   ],
   "flag": "WEAK"
  },
  "view=front": {
   "n": 115,
   "rate": 0.8348,
   "ci": [
    0.7563,
    0.8916
   ]
  },
  "view=side": {
   "n": 5,
   "rate": 0.8,
   "ci": [
    0.3755,
    0.9638
   ],
   "flag": "too few"
  }
 },
 "weak": [
  "light=night"
 ]
}
```

A weak value is a gap in the dataset: here, add pictures taken at night.

## shrink

`tw.py shrink <lora.safetensors> --rank 1,4,16 [--dtype bf16|fp16|fp32] [--out DIR]` (needs numpy)

Writes a smaller copy of a LoRA for each rank and says how much of its effect stays:

```sh
python tw.py shrink output/my-style/my-style.safetensors --rank 1,4,8 --out small
```

```text
{
 "ok": true,
 "source": "output\\my-style\\my-style.safetensors",
 "source_bytes": 272088,
 "modules": 6,
 "source_rank": 16,
 "dtype": "bf16",
 "ranks": [
  {
   "rank": 1,
   "file": "small\\my-style.r1.bf16.safetensors",
   "bytes": 10196,
   "energy_kept": 0.6975,
   "rel_error": 0.550004
  },
  {
   "rank": 4,
   "file": "small\\my-style.r4.bf16.safetensors",
   "bytes": 35572,
   "energy_kept": 0.991627,
   "rel_error": 0.091536
  },
  {
   "rank": 8,
   "file": "small\\my-style.r8.bf16.safetensors",
   "bytes": 69364,
   "energy_kept": 0.99993,
   "rel_error": 0.008696
  }
 ],
 "warn": [],
 "skipped_ranks": [],
 "next": "render the same seeds and prompts with each file and run tw.py compare; keep the smallest rank inside your quality loss"
}
```

These numbers come from a made-up LoRA; a real one loses more or less. Render the same prompts and seeds with each file and keep the smallest one you cannot tell apart. A rank above the source's is listed under `skipped_ranks`.
