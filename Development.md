## Layout

- `.claude-plugin/plugin.json`: the plugin manifest.
- `skills/trainwright/`: `SKILL.md`, `references/` (image, video, voice, LLM, eval, ship, hardware), `scripts/tw.py`, `evals/` and the evergreen files (`RESEARCH.md`, `CHANGELOG.md`, `LEARNINGS.md`, `TESTS.md`, `evergreen.json`).
- `tests/test_tw.py`: the unit tests.

## Tests

```sh
python -m unittest discover -s tests
```

Run them with `TRAINWRIGHT_HOME` pointing at a folder that holds a `leak-terms.txt`: the leak test fails when no term list is found. On 2026-11-19, 13 tests passed.

## Rules for changes

- No dataset, model weight, face, voice, host address or owner path in a tracked file. Those live in `TRAINWRIGHT_HOME`.
- Python files keep LF line endings.

## The wiki examples

The outputs on these pages come from `ai-docs/notes/2026-11-19-wiki-verify.py` in the repository, which runs each example in a temporary folder with a throwaway `TRAINWRIGHT_HOME`. Its output is saved beside it.
