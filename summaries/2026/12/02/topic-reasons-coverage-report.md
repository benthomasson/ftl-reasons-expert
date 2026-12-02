---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Locate `coverage.xml`, `.coverage`, or `pytest --cov` JSON output; without a real coverage artifact, "uncovered" cannot be computed from README prose.

## What I found

No real coverage artifact is present in the observed repository. The root inventory (`root_coverage_artifact_inventory`) contains no `coverage.xml`, `.coverage`, `coverage.json`, or `htmlcov/` entry.

The repo-wide coverage-term scan only finds configuration, documentation, comments, or fixture strings:

| Location | Meaning |
|---|---|
| `.gitignore:13` — `.coverage` | Ignore rule for a local coverage DB; not an artifact. |
| `pyproject.toml:15` — `test = ["pytest", "pytest-cov", "pyyaml"]` | Declares `pytest-cov` as an optional test dependency. |
| `pyproject.toml:17` — `test-pg = [..., "pytest", "pytest-cov"]` | Same, for PostgreSQL tests. |
| `CHANGELOG.md:18` — `cli.py 0% -> 60% coverage` | Historical prose summary, not line-level coverage data. |
| `reasons/ask.py:391` — `belief context for fuller coverage.` | Natural-language comment/prose, unrelated to test coverage. |
| `tests/test_build_wiki.py:40,43,51,54` — `testing-unit-coverage` | A belief/fixture label in test data, not a coverage report. |
| `tests/test_dependents_integrity.py:130` — `# Mutation path coverage` | A comment about mutation paths, not actual coverage output. |

The README scan for `coverage|uncovered|pytest --cov` returns **0 matches** (`readme_coverage_prose.total_count = 0`). So the README contains no coverage prose from which “uncovered” could be inferred.

## Why “uncovered” cannot be computed

A real coverage artifact needs line-level hit/miss data:

- `coverage.xml` normally contains `<line number="..." hits="...">` entries.
- `.coverage` is coverage.py’s SQLite data file.
- `pytest-cov` JSON output contains per-file `missing_lines` / executed-line data.

None of those are present in the observations. `CHANGELOG.md:18` gives only one aggregate statement for `cli.py`, not which lines are missed. Everything else is config or prose. Therefore any “uncovered” list would be guesswork.

## What is missing

- The contents of `.github/workflows/tests.yml` are not observed; only the file’s existence is known. It might or might not run `pytest --cov`.
- A local `.coverage` could exist but is ignored by `.gitignore:13`, so it would not be committed and was not observed.
- There is no observed `[tool.coverage.*]` configuration in the shown `pyproject.toml` content.

To compute uncovered lines, generate an artifact, e.g.:

```bash
pytest --cov=reasons --cov-report=xml --cov-report=json
```

Then parse `coverage.xml` or `coverage.json`.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Check whether CI actually runs `pytest` with `--cov` and whether it uploads a coverage artifact.
- [file] `pyproject.toml` — Inspect the `test` / `test-pg` extras and confirm there is no `[tool.coverage.*]` report configuration.
- [general] `generate-coverage-artifact` — Run `pytest --cov=reasons --cov-report=xml --cov-report=json` to create the missing machine-readable files.
- [file] `CHANGELOG.md` — Line 18 contains a historical coverage claim, but it is prose, not line-level evidence.
- [file] `.gitignore` — Line 13 ignores `.coverage`, so local coverage DBs will not appear in the repository.

## Beliefs

- `coverage-artifacts-not-observed` — No `coverage.xml`, `.coverage`, or coverage JSON file appears in the observed root inventory.
- `pytest-cov-is-declared-in-test-extras` — `pyproject.toml` lines 15 and 17 list `pytest-cov` under the `test` and `test-pg` optional dependencies.
- `dot-coverage-is-gitignored` — `.gitignore` line 13 ignores `.coverage`, so a local coverage data file would not be committed.
- `readme-has-no-coverage-prose` — The README scan for `coverage|uncovered|pytest --cov` returns zero matches.
- `changelog-coverage-mention-is-prose-only` — `CHANGELOG.md` line 18 mentions 60% coverage for `cli.py` but provides no line-level hit/miss data.
