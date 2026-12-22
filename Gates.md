`tw.py check`, `run` and `rerun` run the same gates. A failure makes `ok` false and exits 2. A warning is printed and stops nothing.

## Base

Fails when:

- `base.name`, `base.path` or `base.licence` is empty;
- there is no `base.sha256`. For a model named by its Hugging Face id (`org/model`), write the commit into `base.revision` instead;
- the base file is missing, or changed since its hash was recorded (full check only).

Warns when:

- `base.gated` is true: whoever repeats the run needs an account and has to accept the terms first;
- `base.arch` is empty or no model name of ai-toolkit. Left empty, ai-toolkit loads the base as SD 1.5.

## Licences

A trained model carries the terms of its base and of its data. The gate reads `base.name`, `base.path`, `base.licence` and `dataset.licence`, and what it does depends on `use`.

| `use` | non-commercial | with conditions, or unknown |
|---|---|---|
| `personal` | passes | passes |
| `public-release` | warns: free of charge, same licence | fails until `terms_ok` is filled |
| `sellable` | fails | fails until `terms_ok` is filled |

A non-commercial base cannot be sold with:

```text
{
 "ok": false,
 "fail": [
  "base is under the Qwen Research License, which is non-commercial: what is trained on it cannot be sold; a commercial licence you hold is written as base.licence 'licensed: <reference>'"
 ],
 "warn": []
}
```

A licence with conditions asks you to check them and to write down that you did:

```text
{
 "ok": false,
 "fail": [
  "Krea 2 Community License: commercial use, outputs included, only under $1M yearly revenue; a shared model's name begins with 'Krea'. Check each condition and write into base.terms_ok what you checked and when"
 ],
 "warn": []
}
```

A licence the gate has never heard of stops a sale as well:

```text
{
 "ok": false,
 "fail": [
  "base licence 'house-licence' is not one this check knows: read it, then write into base.terms_ok what it allows and when you read it"
 ],
 "warn": []
}
```

`terms_ok` is a sentence of your own, such as `"revenue under $1M, checked 2026-12-22"`. The gate reads that it is there, not whether it is true.

More rules:

- A commercial licence you hold is written as `licensed: <reference>` and passes.
- An empty `dataset.licence` warns for a personal run and fails for the other two.
- "No derivatives" fails for anything that leaves your machine; share-alike warns.
- Some licences leave out whole countries. That is a warning in every case, private use included.
- A base on your own `banned_for_sale` list in `hosts.json` fails when `use` is `sellable`; one on `avoid_bases` always warns.

What the gate knows was read from the licence files on 2026-12-22. The skill's [licence page](https://github.com/m4bwav/trainwright/blob/main/skills/trainwright/references/licences.md) lists it per model. Licences change: open the file again before you sell or publish.

## Dataset

Fails when:

- `dataset.items` is empty, or a file has no `source`;
- a file is missing, changed since it was hashed, or lies in the folder without being on the list (full check only). The trainer would read it, and the recipe would not know.

```text
{
 "ok": false,
 "fail": [
  "1 dataset files changed since the manifest: ['img1.txt']",
  "1 dataset files are in the folder but not in the manifest, and the trainer would read them: ['img3.png']"
 ],
 "warn": []
}
```

Hash the folder again with `--into` after a change you meant.

## Consent

A dataset of a real person's face or voice names that person in `dataset.subject` and says who agreed in `dataset.consent`:

- `self`
- `granted:YYYY-MM-DD <who>`
- `public-domain`
- `licensed:<terms>`
- `synthetic`

```text
{
 "ok": false,
 "fail": [
  "dataset subject 'a friend' has no consent record (self | granted:YYYY-MM-DD <who> | public-domain | licensed:<terms> | synthetic)"
 ],
 "warn": []
}
```

A date in the future does not count. A `voice` recipe always needs a subject. For someone who has died, the estate or the next of kin gives the consent.

## Output folder

Fails when `output.dir` is empty, when it does not end in the name of the run (ai-toolkit writes to `<folder>/<name>`), or when it already holds files:

```text
{
 "ok": false,
 "fail": [
  "output.dir output/my-style is not empty: ai-toolkit and VoxCPM resume a run of the same name, other trainers overwrite its files; use a new name (tw.py rerun)"
 ],
 "warn": []
}
```

This one matters most. ai-toolkit and VoxCPM go on with a run whose folder exists instead of starting over, so a "new" LoRA under an old name is silently the old one, trained further. Use `tw.py rerun <recipe> <new-name>`.

## Settings

- No `config.seed`: fails. A run without a seed cannot be repeated.
- `eval.strengths` without `0.0` (image and video): fails. Without a picture at strength 0 you cannot tell whether the LoRA or the prompt did the work.
- `save_every` above 250 (image and video): warns. The best step often comes early.
- A VoxCPM recipe with a seed other than 42: warns, because VoxCPM reads no other.

## Machine

Only in the full check, which `run` and `rerun` always do:

- Free space under `disk_floor_gb` (default 20) on the drive of the output folder: fails.
- The GPU is busy, over 10 % load or over 6000 MB in use, as `nvidia-smi` reports: warns. An idle program that holds memory counts too, so the warning can appear at 0 % load. Without `nvidia-smi` there is no warning.
