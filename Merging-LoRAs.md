Two LoRAs of one base model, both loaded at strength 1, disturb each other. Each one changes the same layers, and what the first adds also acts on the inputs of the second. With five small classifier LoRAs loaded together, one of them lost nearly everything it had learned. `tw.py merge` (since 0.7.0) writes one LoRA file in which every LoRA keeps most of its own effect.

It works for text models, and since 0.8.0 for [image LoRAs](#image-loras) in ComfyUI. Video LoRAs are not tested.

## What you need

- Two or more plain LoRAs of the same base, as `.safetensors` (PEFT folders or kohya files). DoRA, LoHa, LoKr, convolution layers, trained biases and trained embeddings are refused.
- numpy for `merge`; torch and transformers for recording the inputs.
- About 32 prompts per LoRA, written as that LoRA sees them in use. No answers. Leave out the items you want to score later.

## 1. Record the inputs, once per LoRA

`bank.jsonl` holds one object per line, `{"text": "..."}`. `lora_inputs.py` sits beside `tw.py`.

```sh
python lora_inputs.py --base Qwen/Qwen2.5-0.5B-Instruct --lora bank --prompts bank.jsonl --out x/bank.safetensors
python lora_inputs.py --base Qwen/Qwen2.5-0.5B-Instruct --lora news --prompts news.jsonl --out x/news.safetensors
```

Add `--chat` when the texts are bare questions that still need the model's chat template. Add `--all-layers` when the LoRAs change different layers.

## 2. Merge

```sh
python tw.py merge bank news --inputs x/bank.safetensors x/news.safetensors --out both/adapter_model.safetensors
```

```text
{
 "ok": true,
 "file": "both\\adapter_model.safetensors",
 "bytes": 70430072,
 "layers": 168,
 "rank": 32,
 "how": "flow, tau 100",
 "warn": [],
 "off_target": [
  {
   "lora": "bank",
   "plain_sum": 0.511,
   "merged": 0.2061
  },
  {
   "lora": "news",
   "plain_sum": 1.4923,
   "merged": 0.4846
  }
 ],
 "next": "score the merged file on every LoRA's own held-out items beside that LoRA alone; a weaker task means fewer LoRAs per file"
}
```

- The inputs go in the same order as the LoRAs.
- `off_target` is how far each LoRA is moved off its own answers, against the size of its own effect, for adding up and for the merge. Lower is better. It is a hint and does not replace scoring.
- The rank is the sum of the ranks, here 16 + 16. [`shrink`](Comparing-Runs#shrink) cuts it.
- This one took a minute and a half. Five LoRAs took between half a minute and 7 minutes, depending on the layers and on what else the computer was doing.
- `--sum` writes the plain sum, to compare against. `--tau` sets how far the fit goes; 100 is the tested value.

## 3. Score it

Run the merged file on every LoRA's own test items and put the score beside that LoRA alone. If one task got weaker, put fewer LoRAs in the file.

## What to expect

Measured on 0.5B text models. The figure is the share of its own score that the worst-off LoRA kept.

| LoRAs in the file | added up | added at 0.7 | `merge` |
|---|---|---|---|
| 2 (average of 10 pairs) | 0.88 | 0.91 | 0.99 |
| 3 (average of 10) | 0.56 | 0.72 | 0.94 |
| 4 (average of 5) | 0.34 | 0.59 | 0.90 |
| 5 | 0.02 | 0.23 | 0.86 |
| 5 by five other authors | 0.79 | 0.86 | 0.93 |

It is not better every time: in one of 26 combinations, and for one LoRA in the last row when it was scored on new items, adding up did slightly better.

## Image LoRAs

Try the free way first: load each LoRA at strength 0.7. Merge when one of them still loses its effect.

1. Copy the folder [`trainwright_nodes`](https://github.com/m4bwav/trainwright/tree/main/skills/trainwright/comfyui/trainwright_nodes) into ComfyUI's `custom_nodes` and restart ComfyUI.
2. In the workflow you use, put the node "trainwright: record what reaches a LoRA" where the LoRA loader stands. It loads that one LoRA at strength 1.
3. Run it with 8 prompts of that LoRA's kind. Each run adds an equal share to `output/trainwright/<save_as>.safetensors`; with another number of prompts, set `prompts` on the node to it.
4. Do the same for every other LoRA, each with its own `save_as`.
5. `python tw.py merge a.safetensors b.safetensors --inputs x-a.safetensors x-b.safetensors --out both.safetensors`, and load `both.safetensors` at strength 1. Give `--inputs` in the order of the LoRAs: each file names its LoRA, and `merge` refuses a swap.

The recorded files are big, 1.2 GB per LoRA for FLUX.2 klein 4B and 2 GB for 9B. Delete them afterwards.

Measured with five public LoRAs, four test prompts each. The figure is how far the picture is from the one the LoRA makes alone, as a share of the distance with no LoRA. Lower is better.

| LoRA, loaded with the others of its set | added up | added at 0.7 | `merge` |
|---|---|---|---|
| klein 4B: sprite sheet | 0.34 | 0.63 | 0.32 |
| klein 4B: 360 degree panorama | 0.95 | 0.87 | 0.55 |
| klein 9B: sun direction | 0.48 | 0.31 | 0.39 |
| klein 9B: character consistency | 0.92 | 0.53 | 0.57 |
| klein 9B: eyes direction | 0.62 | 0.56 | 0.46 |

The merge beat adding up every time. Against 0.7 it won clearly for the 4B pair only: adding up lost the panorama and 0.7 lost both, while the merged file kept both. For the set of three, 0.7 was as good, and in a second run on new pictures it was a little better. Treat a gap under 0.1 as a tie. The figure misses things: on three faces the turned gaze of the eyes LoRA was mostly gone all three ways, so look at your own pictures.

The method is a version for LoRAs of the one in [CalibFlow](https://arxiv.org/abs/2612.38977), which merges whole models. A licence carries over from every LoRA that goes in.
