| version | date | notes |
|---|---|---|
| 0.1.0 | 2026-11-19 | First release: the skill, `tw.py` (new, hash, check, config, run, record, rerun, diff, leak) and references for image, video, voice and LLM training, evaluation, shipping and hardware |

There is nothing to upgrade from yet. Recipes carry `"trainwright": 1`, the format version, so later releases can tell old recipes apart.

To update the installed plugin:

```sh
claude plugin marketplace update trainwright
claude plugin update trainwright@trainwright
```

The full list is in the [CHANGELOG](https://github.com/m4bwav/trainwright/blob/main/CHANGELOG.md).
