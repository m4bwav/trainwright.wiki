<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `tw.py` 0.8.0, printed from the tool's own help.

| command | what it does |
|---|---|
| [`new`](#new) | write a new recipe record to fill in |
| [`hash`](#hash) | SHA-256 of a file or folder; --into adds it to a recipe |
| [`check`](#check) | gates before a run: licence, consent, hashes, output folder, disk, GPU |
| [`config`](#config) | write the trainer's config file from a recipe |
| [`run`](#run) | start the trainer for a recipe and record how the run ended |
| [`record`](#record) | add scores, the picked checkpoint and file hashes to a recipe |
| [`rerun`](#rerun) | a new recipe with the same settings, to repeat or lengthen a run |
| [`diff`](#diff) | what differs between two recipes; --weights asks whether two files are the same run |
| [`compare`](#compare) | two models on the same items: McNemar's test on the per-item results |
| [`slices`](#slices) | pass rate per attribute value with 95 percent intervals; names the weak ones |
| [`shrink`](#shrink) | smaller copies of a LoRA by rank, with size and error of each |
| [`merge`](#merge) | several LoRAs of one base in one file, fitted on measured layer inputs |
| [`leak`](#leak) | search the tracked files for names and paths that must stay private |

## new

Write a new recipe record to fill in

<details><summary>Usage and options</summary>

```text
usage: tw.py new [-h] [--out OUT] [--force] kind name

positional arguments:
  kind
  name

options:
  -h, --help  show this help message and exit
  --out OUT
  --force
```

</details>

## hash

SHA-256 of a file or folder; --into adds it to a recipe

<details><summary>Usage and options</summary>

```text
usage: tw.py hash [-h] [--manifest] [--source SOURCE] [--into INTO] path

positional arguments:
  path

options:
  -h, --help       show this help message and exit
  --manifest
  --source SOURCE
  --into INTO
```

</details>

## check

Gates before a run: licence, consent, hashes, output folder, disk, GPU

<details><summary>Usage and options</summary>

```text
usage: tw.py check [-h] [--shallow] recipe

positional arguments:
  recipe

options:
  -h, --help  show this help message and exit
  --shallow
```

</details>

## config

Write the trainer's config file from a recipe

<details><summary>Usage and options</summary>

```text
usage: tw.py config [-h] [--trainer TRAINER] [--out OUT] recipe

positional arguments:
  recipe

options:
  -h, --help         show this help message and exit
  --trainer TRAINER
  --out OUT
```

</details>

## run

Start the trainer for a recipe and record how the run ended

<details><summary>Usage and options</summary>

```text
usage: tw.py run [-h] [--dry] recipe [config]

positional arguments:
  recipe
  config

options:
  -h, --help  show this help message and exit
  --dry
```

</details>

## record

Add scores, the picked checkpoint and file hashes to a recipe

<details><summary>Usage and options</summary>

```text
usage: tw.py record [-h] [--score SCORE] [--pick PICK] [--files [FILES ...]] [--vocab VOCAB]
                    recipe

positional arguments:
  recipe

options:
  -h, --help           show this help message and exit
  --score SCORE
  --pick PICK
  --files [FILES ...]
  --vocab VOCAB
```

</details>

## rerun

A new recipe with the same settings, to repeat or lengthen a run

<details><summary>Usage and options</summary>

```text
usage: tw.py rerun [-h] [--steps STEPS] recipe name

positional arguments:
  recipe
  name

options:
  -h, --help     show this help message and exit
  --steps STEPS
```

</details>

## diff

What differs between two recipes; --weights asks whether two files are the same run

<details><summary>Usage and options</summary>

```text
usage: tw.py diff [-h] [--weights] a b

positional arguments:
  a
  b

options:
  -h, --help  show this help message and exit
  --weights
```

</details>

## compare

Two models on the same items: McNemar's test on the per-item results

<details><summary>Usage and options</summary>

```text
usage: tw.py compare [-h] [--paired] [--pairs PAIRS] a b

positional arguments:
  a
  b

options:
  -h, --help     show this help message and exit
  --paired
  --pairs PAIRS
```

</details>

## slices

Pass rate per attribute value with 95 percent intervals; names the weak ones

<details><summary>Usage and options</summary>

```text
usage: tw.py slices [-h] [--min-n MIN_N] [--z Z] [--threshold THRESHOLD] [--save-to SAVE_TO]
                    results

positional arguments:
  results

options:
  -h, --help            show this help message and exit
  --min-n MIN_N
  --z Z
  --threshold THRESHOLD
  --save-to SAVE_TO
```

</details>

## shrink

Smaller copies of a LoRA by rank, with size and error of each

<details><summary>Usage and options</summary>

```text
usage: tw.py shrink [-h] [--rank RANK] [--dtype {bf16,fp16,fp32}] [--out OUT] lora

positional arguments:
  lora

options:
  -h, --help            show this help message and exit
  --rank RANK
  --dtype {bf16,fp16,fp32}
  --out OUT
```

</details>

## merge

Several LoRAs of one base in one file, fitted on measured layer inputs. How to use it: [Merging LoRAs](Merging-LoRAs)

<details><summary>Usage and options</summary>

```text
usage: tw.py merge [-h] [--inputs INPUTS [INPUTS ...]] [--sum] [--tau TAU]
                   --out OUT [--dtype {fp32,fp16,bf16}]
                   loras [loras ...]

positional arguments:
  loras

options:
  -h, --help            show this help message and exit
  --inputs INPUTS [INPUTS ...]
  --sum
  --tau TAU
  --out OUT
  --dtype {fp32,fp16,bf16}
```

</details>

## leak

Search the tracked files for names and paths that must stay private

<details><summary>Usage and options</summary>

```text
usage: tw.py leak [-h] [--root ROOT] [--allow-no-terms]

options:
  -h, --help        show this help message and exit
  --root ROOT
  --allow-no-terms
```

</details>
