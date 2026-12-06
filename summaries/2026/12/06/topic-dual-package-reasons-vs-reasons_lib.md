---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Determine which of `reasons/` and `reasons_lib/` is canonical (diff them; check imports, git history). Everything else depends on this answer.

# Which Is Canonical: `reasons/` vs `reasons_lib/`

**Conclusion: `reasons/` is the canonical package. `reasons_lib/` is a pure back-compat re-export shim.**

## The evidence, in order of strength

### 1. The dependency arrow only ever points one way

Every file in `reasons_lib/` is a 2-line shim. Representative examples from the observations:

- `reasons_lib/__init__.py` (lines 1–2):
  ```python
  """Backwards-compatibility shim — use ``import reasons`` instead."""
  from reasons import *  # noqa: F401,F403
  ```
- `reasons_lib/api.py` (lines 1–2):
  ```python
  """Backwards-compatibility shim — use ``from reasons.api`` instead."""
  from reasons.api import *  # noqa: F401,F403
  ```
- Same pattern in `reasons_lib/cli.py`, `reasons_lib/ask.py`, `reasons_lib/compact.py`, `reasons_lib/cluster.py`, `reasons_lib/export_markdown.py`, `reasons_lib/check_stale.py`, `reasons_lib/hf.py`, and every other `reasons_lib/*.py` file. Of the 293 `reasons_lib` matches, every single source file follows the "shim + `from reasons.X import *`" template — none look like real implementations.

The reverse never happens: no file under `reasons/` imports from `reasons_lib`. Meanwhile, `reasons/mcp_server.py:23` imports `from reasons import api`, and `reasons/pg.py:943` imports `from reasons.api import _STOP_WORDS` — the internal code uses `reasons` as its own module path.

### 2. `reasons/__init__.py` contains real implementation; `reasons_lib/__init__.py` contains three lines

`reasons/__init__.py` is 59 lines defining the actual `Justification`, `Node`, and `Nogood` dataclasses (fields like `outlist`, `content_hash`, `supporting_justification`, `dependents`). That's the data model. `reasons_lib/__init__.py` is:

```
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *
```

Nothing to diff beyond the import — `reasons_lib` has no independent behavior.

### 3. Entry points target `reasons`, not `reasons_lib`

`pyproject.toml` (lines 29–31):
```toml
[project.scripts]
reasons      = "reasons.cli:main"
reasons-mcp  = "reasons.mcp_server:main"

[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

Both console scripts resolve into `reasons.*`. The `packages` list includes `reasons_lib` only because the shim directory needs to ship, not because it hosts the CLI. If `reasons_lib` were canonical, the script would be `reasons_lib.cli:main`.

### 4. Docs describe the rename direction explicitly

- `CLAUDE.md:24` — “`reasons/` # importable as `import reasons` (also aliased as `reasons_lib` for backwards compat)”
- `CLAUDE.md:35` — “`reasons_lib/` # backwards-compat shim — re-exports from `reasons/`”
- `CHANGELOG.md:136` — “Python API layer (`reasons_lib.api`) returning dicts for CLI and tool-call consumers”

The CHANGELOG entry is the smoking gun about history: `reasons_lib.api` is described as the *old* API layer, and the current API lives at `reasons/api.py`. That means at some point the package was renamed `reasons_lib` → `reasons`, and the shim was added so old imports keep working.

### 5. What the README and tests imply (indirect but consistent)

- The README never mentions `reasons_lib` — all CLI examples are `reasons <command>`, matching `reasons.cli:main`.
- `tests/conftest.py` imports only `os`, `uuid`, `pytest` (no `reasons` or `reasons_lib` in the top-level imports shown), so it doesn't anchor the choice by itself.

## What I could not verify from these observations

The task asks to **diff them; check git history**, and I only have:

- A **full** read of `reasons/__init__.py` and `reasons_lib/__init__.py`.
- The full text of one `reasons_lib/*.py` shim per file (`api.py`, `ask.py`, `build_wiki.py`, etc. — all 2-line shims).
- Line-numbered snippets, not a full `git log --oneline -- reasons reasons_lib` output.

To complete the "diff" and "history" legs properly I'd still want:

1. **`git log --diff-filter=R --summary -- reasons reasons_lib`** — confirms the rename commit message and date. The `CHANGELOG.md:136` reference suggests the rename happened before that entry was written, but I can't pin the SHA.
2. **`git log --first-parent --oneline -- reasons_lib/`** — should show that every recent commit touching `reasons_lib/` is a mechanical shim regeneration, not feature work.
3. **A real `diff -r reasons reasons_lib`** — I expect it to show that every `reasons_lib/X.py` is `2 lines` and every `reasons/X.py` is substantive. Not strictly necessary given the 293 shim-shaped matches, but it would make the "canonical = `reasons/`" claim airtight.
4. **What the test files import** — `tests/conftest.py` is uninformative, but `tests/test_*.py` files likely import `from reasons import ...`. If any test imported `from reasons_lib import ...` and passed, it would still only prove the shim works, not that it's canonical — but it would confirm the shim is load-bearing for test coverage.

None of these gaps change the conclusion — the shim text, the import direction, the console-script targets, and the CLAUDE.md notes are all mutually reinforcing.

## One-line answer for the reader

> Treat `reasons/` as the source of truth. `reasons_lib/` is a 1-to-1 re-export layer (each file is 2 lines: a docstring saying "Backwards-compatibility shim — use `reasons.X` instead" plus `from reasons.X import *`) kept around so external code that still does `import reasons_lib.api` keeps working after the package rename. New code should import from `reasons.*`.

## Topics to Explore

- [repo] `git log --diff-filter=R --summary -- reasons reasons_lib` — Confirms the `reasons_lib` → `reasons` rename, its commit SHA, and date; solidifies the historical narrative the CHANGELOG hints at.
- [diff] `diff -r reasons reasons_lib` — A mechanical confirmation that every `reasons_lib/*.py` is a 2-line shim and no behavior diverges between the two trees.
- [file] `CHANGELOG.md` — Line 136 documents `reasons_lib.api` as the original Python API layer; read the surrounding entries to see when the rename landed and what other symbols moved.
- [file] `tests/test_api.py` — Real tests are the best sanity check on which package the test suite imports; `tests/conftest.py` only had `os`, `uuid`, `pytest`.
- [function] `reasons/pg.py:943` — Imports `_STOP_WORDS` from `reasons.api`; confirms internal cross-module imports resolve via `reasons`, not `reasons_lib`.

## Beliefs

- `reasons-is-canonical` — `reasons/` contains the real implementations (`reasons/__init__.py` defines `Justification`, `Node`, `Nogood`), while every `reasons_lib/*.py` file is a 2-line re-export shim.
- `reasons-lib-requires-reasons` — Every `reasons_lib/X.py` file has the form `from reasons.X import *`; there is no reverse dependency from `reasons/` into `reasons_lib/`.
- `cli-scripts-resolve-to-reasons-package` — `pyproject.toml` declares `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`, so console entry points bypass `reasons_lib` entirely.
- `reasons-lib-is-a-rename-shim` — `CHANGELOG.md:136` references `reasons_lib.api` as the original API layer, and `CLAUDE.md:24,35` describe `reasons_lib/` as “backwards-compat shim — re-exports from `reasons/`”.
- `pyproject-packages-list-contains-both` — `pyproject.toml` ships both `reasons` and `reasons_lib` so old `import reasons_lib.X` statements keep resolving, but functionality lives in `reasons/`.
