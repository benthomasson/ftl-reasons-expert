---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Understand how `.gitignore`, `.ignore`, and hidden directories affect `rg` results when `--no-ignore`/`--hidden` are not passed.

## How `rg` filters results by default

With neither `--no-ignore` nor `--hidden`, `rg` applies two independent filters:

1. **Hidden-path filter** — paths with a component starting with `.` are skipped.
2. **Ignore-file filter** — patterns from `.gitignore` and `.ignore` are applied. No `.ignore` file or contents appear in the observations, so only `.gitignore` rules can be identified here.

`--no-ignore` disables the ignore-file filter, but hidden paths are still skipped. `--hidden` disables the hidden-path filter, but ignore rules still apply. The observations show no code references to `--no-ignore`, `--hidden`, or `ripgrep`; the search returned zero matches. So observed project code does not override the default behavior.

### Hidden directories

The observed hidden directories are:

- `.claude/`, containing `.claude/skills/reasons/SKILL.md`
- `.github/`, containing `.github/workflows/tests.yml`

Neither `.claude/` nor `.github/` appears in the top-level `.gitignore`. Even so, default `rg` will not search them because they are hidden. A search would need `--hidden` to include these paths, and would still need the paths not to be ignored.

The root listing named `list_repo_root_including_hidden` is inconsistent with the separate hidden-directory listings: it returns only 10 entries and omits `.claude/` and `.github/` even though those directories are separately observed. This suggests that listing did not actually include hidden entries, so it should not be used to infer absence of hidden files.

Other hidden paths are both hidden and gitignored:

- `.venv/` at `.gitignore` line 4
- `.pytest_cache/` at `.gitignore` line 6
- `.sdlc-loop/` at `.gitignore` line 10
- `.code-expert/` at `.gitignore` line 12

For those, either filter alone would exclude them from default `rg` results.

### `.gitignore` rules

The top-level `.gitignore` excludes several non-hidden paths as well. Notable rules include:

- `__pycache__/`, `*.pyc`, `*.egg-info/`
- `*.db` at line 5
- `dist/`, `build/`, `uv.lock`
- `reviews` at line 11
- `.coverage` at line 13
- `network.json` at line 14
- `beliefs.md` at line 15
- `entries/` at line 16
- `logs/` at line 17
- `*.log` at line 18
- `proposed-beliefs.md` at line 19
- `proposed-dedup.md` at line 20

These paths are not necessarily hidden, but default `rg` skips them because `.gitignore` is respected. For example, `*.db` at `.gitignore` line 5 means `reasons.db` would be skipped. That is corroborated by `reasons/export_card.py:145`, which describes `reasons.db` as “gitignored, regenerate with `reasons import-json network.json`”. The same line also references `network.json`, which is itself ignored at `.gitignore` line 14.

### Practical effect on searches

A default `rg <pattern>` in this repo would search visible, non-ignored paths such as:

- `reasons/`
- `reasons_lib/`
- `tests/`
- `CHANGELOG.md`
- `CLAUDE.md`
- `CODE_OF_CONDUCT.md`
- `CONTRIBUTING.md`
- `LICENSE`
- `README.md`
- `pyproject.toml`

It would not search:

- `.claude/` or `.github/` because they are hidden
- `.venv/`, `.pytest_cache/`, `.sdlc-loop/`, `.code-expert/` because they are hidden and gitignored
- `reasons.db` because of `*.db`
- `network.json`, `beliefs.md`, `entries/`, `logs/`, `*.log`, `proposed-beliefs.md`, `proposed-dedup.md`, etc. because of `.gitignore`

### Missing information

The observations do not show:

- Any actual `.ignore` file or its contents
- Nested `.gitignore` files
- `.git/info/exclude`
- Global gitignore configuration
- Actual `rg` command invocations or output

So the above is based on the observed top-level `.gitignore` and ripgrep’s default filtering behavior, not on a captured `rg` run.

## Topics to Explore

- [file] `.gitignore` — Top-level ignore rules that determine which non-hidden paths `rg` skips by default.
- [file] `reasons/export_card.py` — Line 145 connects `reasons.db` and `network.json` to the gitignore behavior.
- [general] `ripgrep-default-filtering` — Explore how hidden-path filtering and ignore-file filtering interact independently.
- [general] `ignore-file-precedence` — Compare how `.gitignore`, `.ignore`, `.rgignore`, and `.git/info/exclude` are applied by ripgrep.
- [general] `rg-command-invocations` — Search shell history, CI, and scripts for actual `rg` flags; the observed source search found no such references.

## Beliefs

- `gitignore-excludes-common-artifacts` — The top-level `.gitignore` excludes `__pycache__/`, `*.pyc`, `*.egg-info/`, `.venv/`, `*.db`, `.pytest_cache/`, `dist/`, `build/`, and `uv.lock`.
- `rg-default-skips-hidden-directories` — With no observed `--hidden` usage, default `rg` skips `.claude/` and `.github/`, even though neither appears in `.gitignore`.
- `rg-default-respects-gitignore` — With no observed `--no-ignore` usage, default `rg` skips `.gitignore` matches such as `reviews`, `network.json`, `logs/`, and `*.log`.
- `reasons-db-is-gitignored` — `reasons/export_card.py:145` states that `reasons.db` is gitignored and regenerated via `reasons import-json network.json`, matching `.gitignore` line 5 `*.db` and line 14 `network.json`.
- `no-project-code-disables-ignore-or-hidden-filters` — The observed search for `ripgrep|--no-ignore|--hidden|\brg\b` returned zero matches, so no observed source code explicitly toggles those defaults.
