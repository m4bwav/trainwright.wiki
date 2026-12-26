| version | date | what changed |
|---|---|---|
| 0.8.0 | 2026-12-26 | `merge` works on image LoRAs, with a ComfyUI node that records what it needs ([Merging LoRAs](Merging-LoRAs#image-loras)) |
| 0.7.0 | 2026-12-25 | `merge`: several LoRAs in one file ([Merging LoRAs](Merging-LoRAs)) |
| 0.6.1 | 2026-12-22 | `--help` explains every command |
| 0.6.0 | 2026-12-22 | A rerun is the same run: the seed reaches ai-toolkit. Trainer defaults per model, licence gate for common bases, `diff --weights`, `run <recipe> -- <command>`, `hash --into`, `rerun --steps`, `config.extra` |
| 0.5.1 | 2026-12-12 | `shrink` skips ranks above the source |
| 0.5.0 | 2026-12-12 | `shrink`: smaller LoRA files |
| 0.4.0 | 2026-12-01 | `slices`: pass rate per attribute |
| 0.3.0 | 2026-11-27 | ComfyUI node; first short runs with musubi-tuner, VoxCPM and Unsloth |
| 0.2.0 | 2026-11-21 | `compare --paired`, warning for a loss at chance, `diff` refuses scores from different setups |
| 0.1.1 | 2026-11-19 | `config` no longer overwrites the recipe for other trainers |
| 0.1.0 | 2026-11-19 | First release |

The full list is in the [CHANGELOG](https://github.com/m4bwav/trainwright/blob/main/CHANGELOG.md).

## Update the plugin

```sh
claude plugin marketplace update trainwright
claude plugin update trainwright@trainwright
```

Recipes carry `"trainwright": 1`, the format version, and the format has not changed.

## To 0.6.0

Before you rely on a rerun of a recipe that ai-toolkit trained through an earlier version:

1. Write its config again with `tw.py config`. The old YAML has no seed the trainer reads.
2. Set `config.quant` to `auto` to get ai-toolkit's own quantization for the model. Older image and video recipes hold `qfloat8` for every model.
3. The first run after that is a new starting point. It will not repeat the old LoRA, because nothing recorded the seed that one was trained with.

Other things that may stop an older recipe:

- `output.dir` has to end in the name of the run for ai-toolkit.
- A recipe for sale or for the public needs `dataset.licence`, and `base.terms_ok` for a base with conditions ([Gates](Gates#licences)).
- Files that lie in the dataset folder without being on the list are refused. Hash the folder again with `--into`.
- `run --steps` is gone: make a copy with `rerun --steps`.
- `run` starts only ai-toolkit from a config file. Start other trainers with `run <recipe> -- <command>`.

The free disk space asked for is 20 GB now, 100 before. Put `disk_floor_gb` into `hosts.json` to keep the old value.
