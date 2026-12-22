## Layout

- `.claude-plugin/plugin.json`: the plugin manifest.
- `skills/trainwright/`: `SKILL.md`, `references/` (image, video, voice, LLM, evaluation, shipping, hardware, licences), `scripts/tw.py`, `comfyui/` (the node), `evals/` and the evergreen files (`RESEARCH.md`, `CHANGELOG.md`, `LEARNINGS.md`, `TESTS.md`, `evergreen.json`).
- `tests/`: `test_tw.py`, `test_known_answers.py` and `lora_fixture.py`, which makes small made-up LoRAs.

## Tests

```sh
python -m unittest discover -s tests
```

Run them with `TRAINWRIGHT_HOME` pointing at a folder that holds a `leak-terms.txt`: the leak test fails when no term list is found. On 2026-12-22, 89 tests passed.

`test_known_answers.py` holds what the trainers' source reads and what the licences say. Change it only with the source open. The seed was wrong for a month because the older tests asked only whether the recipe's seed was in the file, not whether the trainer reads that key.

## Rules for changes

- No dataset, model weight, face, voice, host address or owner path in a tracked file. Those live in `TRAINWRIGHT_HOME`.
- Python files keep LF line endings.

## The wiki examples

The outputs on these pages come from [`ai-docs/notes/2026-12-22-wiki-verify.py`](https://github.com/m4bwav/trainwright/blob/main/ai-docs/notes/2026-12-22-wiki-verify.py), which runs each example in a temporary folder with a throwaway `TRAINWRIGHT_HOME`. Its output is saved beside it. No trainer runs in it: a small script stands in for one.
