---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Pull git log and CHANGELOG for when `reasons` replaced `reasons_lib`, whether a deprecation was announced, and what version first shipped the alias.

## What the observations actually establish

### 1. The `git log` question cannot be fully answered from the data

The only Git artifact provided is `.git/logs/HEAD` (the **reflog**, lines 1–16). Every entry is a `pull: Fast-forward` by Ben Thomasson, plus one `reset: moving to b66c371…~1`. There are **no commit messages, no `AuthorDate` history, and no per-file commit history** in the observations.

So:
- The reflog proves the repository was fast-forwarded through a series of commits (`0cc147a` → … → `9e0c283`), but it tells us **nothing about which commit introduced `reasons` vs. `reasons_lib`**.
- To answer "pull git log for when `reasons` replaced `reasons_lib`", we would need output from something like `git log --oneline -- reasons_lib reasons` or `git log -S 'from reasons import'`. That is **missing** from the observations.

### 2. What the CHANGELOG says

The CHANGELOG is the strongest available evidence, and it tells a two-step story:

- **`0.1.0` (CHANGELOG.md, line 136)** lists the Python API as **`reasons_lib.api`**:
  > "Python API layer (`reasons_lib.api`) returning dicts for CLI and tool-call consumers"

- **`0.3.0` (CHANGELOG.md, "Changed" section)** announces the rename:
  > "Renamed from `rms` to `reasons` (CLI, library, package) based on 5pp LLM accuracy improvement in ablation study"
  > "Published to PyPI as `ftl-reasons`"

So the changelog documents `reasons_lib` as the **original** Python package, and `reasons` as the name introduced in **0.3.0**. There is **no explicit CHANGELOG entry** saying "added `reasons_lib` as a backwards-compat alias" — the only mention of the alias is the original 0.1.0 line and whatever the code/docs say.

### 3. What the code and docs say about the alias

- **`reasons_lib/__init__.py` (line 1)** is a pure shim:
  ```python
  from reasons import *  # noqa: F401,F403
  ```
  It contains no `DeprecationWarning`, no `warnings.warn`, and no runtime version check.

- **`CLAUDE.md` line 24** documents the layout:
  > "`reasons/` # importable as `import reasons` (also aliased as reasons_lib for backwards compat)"

- **`CLAUDE.md` line 35**:
  > "`reasons_lib/` # backwards-compat shim — re-exports from reasons/"

- **`pyproject.toml`** ships both packages:
  > `packages = ["reasons", "reasons_lib"]`

### 4. Was a deprecation announced?

**No.** The grep for `reasons_lib|deprecat|alias|rename` across code found only **unrelated** hits:

- `reasons/api.py:4447` — the word `'deprecated'` inside a list of quality adjectives, not an API deprecation.
- `reasons/cli.py:3263` — `--domain-id` deprecation alias.
- `reasons/cli.py:3662` — `pull` alias for `import-hf`.
- `reasons/cli.py:4092–4093` — `research` alias for `repair`.

None of these touch `reasons_lib`. Neither the CHANGELOG nor the shim contains a deprecation notice. `reasons_lib` is presented simply as a **backwards-compat shim**, not a deprecated one.

### 5. What version first shipped the alias?

The **best defensible answer from these observations** is **`0.3.0` (2026-03-23)**:

- `0.1.0` names the API package `reasons_lib.api`.
- `0.3.0` renames the library/package to `reasons` and publishes as `ftl-reasons`.
- A `reasons` rename at 0.3.0 is only non-breaking if the old `reasons_lib` import path is retained, so the shim almost certainly shipped **with** the rename.

However, this is **inferred, not stated**: no CHANGELOG line explicitly says "`reasons_lib` alias added in 0.3.0", and the reflog contains no commit messages to confirm the exact commit. The observations also show a **large version gap**: `pyproject.toml` is at **`0.59.0`**, while the CHANGELOG's newest entry is **`0.18.0`** — so the changelog is stale and may omit later alias/deprecation decisions entirely.

### Summary

| Question | Answer from observations |
|---|---|
| Git log of the rename | **Not available** — only reflog of pull fast-forwards, no commit messages |
| CHANGELOG evidence | `0.1.0` used `reasons_lib.api`; `0.3.0` renamed to `reasons`/`ftl-reasons` |
| Deprecation announced? | **No** — no warning in `reasons_lib/__init__.py`; docs call it a "backwards-compat shim" |
| Version first shipping alias | **Most likely `0.3.0`**, but inferred — not explicitly documented |

### What's missing to answer definitively

- `git log --follow -- reasons_lib/__init__.py` and `git log --oneline -- reasons/`
- `git tag --contains <commit>` or `git log --decorate` to map the rename commit to a release tag
- CHANGELOG entries between `0.18.0` and the current `0.59.0`
- The historical `pyproject.toml`/`setup.py` from the `0.3.0` tag to confirm when `reasons_lib` was added to `packages`

## Topics to Explore

- [diff] `git log --oneline -- reasons_lib/__init__.py` — Find the actual commit that introduced the `from reasons import *` shim and its associated version tag.
- [file] `pyproject.toml` — Confirm both `reasons` and `reasons_lib` are packaged and observe the current version `0.59.0` vs. the stale changelog.
- [file] `CHANGELOG.md` — Latest documented version is `0.18.0`; entries for `0.19.0`–`0.59.0` are missing and may contain the alias/deprecation narrative.
- [general] `git-tags` — Map commits such as `b66c371`, `9e0c283`, and the rename commit to release versions to pin the first shipping version.
- [function] `reasons/cli.py:3263` — An example of a real deprecation alias (`--domain-id`) to contrast with the silent `reasons_lib` shim.

## Beliefs

- `reasons-lib-is-a-shim` — `reasons_lib/__init__.py` line 1 re-exports the `reasons` package via `from reasons import *`.
- `reasons-replaces-reasons-lib-naming` — CHANGELOG `0.3.0` renamed the library/CLI/package to `reasons`, replacing the `reasons_lib.api` name used in `0.1.0`.
- `no-deprecation-warning-for-reasons-lib` — Neither `reasons_lib/__init__.py` nor the documentation emits a deprecation notice; CLAUDE.md calls it a "backwards-compat shim".
- `changelog-is-stale-relative-to-pyproject` — `pyproject.toml` declares version `0.59.0`, while `CHANGELOG.md` ends at `0.18.0`.
- `pyproject-ships-both-packages` — `[tool.setuptools] packages = ["reasons", "reasons_lib"]` ships the new package and its compatibility alias together.
