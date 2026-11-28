---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: The `"import reasons_lib"` / `"from reasons_lib"` queries, plus manifests (`requirements.txt`, `pyproject.toml`, `setup.cfg`) that pin `ftl-reasons`.

## What the observations actually show

### 1. There is one manifest, and it does not "pin" `ftl-reasons` — it *defines* it

The top-level listing (`list_top_level_for_manifests`) contains **no `requirements.txt`** and **no `setup.cfg`**. The only packaging manifest is `pyproject.toml` (35 lines). Its relevant content:

- `[project]` → `name = "ftl-reasons"`, `version = "0.58.0"` — this is the *distribution* name. The phrase "manifests that pin `ftl-reasons`" is slightly misleading: nothing in this repo pins `ftl-reasons` as a dependency. `ftl-reasons` is the project itself.
- `dependencies = []` — the base install has **zero** runtime dependencies. Everything is opt-in via `[project.optional-dependencies]`: `test`, `pg`, `test-pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`.
- `[project.scripts]` exposes two consoles: `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`.
- `[tool.setuptools] packages = ["reasons", "reasons_lib"]` — this is the key line for this question: **both** `reasons/` and `reasons_lib/` are shipped, and `reasons_lib` is explicitly declared a package even though it is only a shim.

The `grep_ftl_reasons_any_manifest` result with `total_count: 146` is a red herring: the surfaced matches are all from `.git/config`, `.git/logs/*`, and `.git/FETCH_HEAD` (remote URL `git@github.com:benthomasson/ftl-reasons.git` and branch listings). Nothing in `pyproject.toml`, README, or source code pins the distribution by name.

### 2. `reasons_lib` is a pure re-export shim

`reasons_lib/__init__.py` is 3 lines:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

So `from reasons_lib import Node, Justification, Nogood` works *only because* the canonical package `reasons/__init__.py` (59 lines) defines those dataclasses (`Justification` at ~line 5, `Node` at ~line 24, `Nogood` at ~line 53). There is **no `__all__`** in `reasons/__init__.py`, which has two consequences worth knowing:

1. `from reasons import *` re-exports every public name — including `dataclass` and `field`, which are imported at the top of `reasons/__init__.py`.
2. Adding a new name to `reasons` (or leaving an import un-aliased) silently widens the `reasons_lib` namespace. The shim has no explicit contract.

The docstring's own guidance ("use `import reasons` instead") is the intended direction of migration.

### 3. Nothing in the repo imports `reasons_lib`

`grep_reasons_lib_imports` for the literal string `reasons_lib` over the codebase returned **0 matches**. The only textual references are documentation:

- `CLAUDE.md:24` — `reasons/  # importable as "import reasons" (also aliased as reasons_lib for backwards compat)`
- `CLAUDE.md:35` — `reasons_lib/  # backwards-compat shim — re-exports from reasons/`
- `CHANGELOG.md:136` — `- Python API layer (reasons_lib.api) returning dicts for CLI and tool-call consumers`

So the shim exists purely for **downstream consumers** (not this repo's own code, not its tests as far as the grep shows). The CHANGELOG line hints that `reasons_lib.api` was historically a real module — suggesting the shim was introduced during a rename from `reasons_lib` → `reasons`.

### 4. What this means in practice

- Importing `reasons_lib` costs nothing extra at runtime — it just triggers `import reasons` and star-imports.
- Any consumer still doing `from reasons_lib import Node` will keep working as long as `reasons/__init__.py` continues to export those names.
- But because `reasons_lib` has no `__all__` and no submodules listed, `import reasons_lib.api` or similar (as the CHANGELOG implies once existed) would **fail** unless there is an `reasons_lib/api.py` not captured in these observations. Only `reasons_lib/__init__.py` is shown.

### 5. What's missing

- Whether `reasons_lib/` contains any file besides `__init__.py` (e.g., `api.py` for the CHANGELOG reference).
- Whether `reasons/__init__.py` has `__all__` beyond the 59 lines shown (unlikely — the full file was returned).
- Tests that assert the shim's behavior (none appear in the grep results).
- Any downstream example (`README.md`) showing `reasons_lib` usage.

## Topics to Explore

- [file] `reasons_lib/` — Confirm whether `__init__.py` is the only file; the CHANGELOG's `reasons_lib.api` reference suggests there may have once been a submodule that is now gone or unmapped.
- [file] `reasons/__init__.py` — Introspect the full public surface (no `__all__`, so `from reasons import *` leaks `dataclass` and `field` into `reasons_lib`).
- [repo] `benthomasson/ftl-reasons` history — `git log --follow reasons_lib/__init__.py` to date the rename from `reasons_lib` → `reasons` and see what the shim replaced.
- [general] `downstream-consumer-imports` — Search external repos or existing notebooks/scripts for `from reasons_lib` to know whether the shim can safely be removed.
- [file] `pyproject.toml` — Review the `[project.optional-dependencies]` matrix (`llm`, `mcp`, `pg`, `cluster`, `vertex`) to understand which features gate which imports.

## Beliefs

- `reasons-lib-shim-is-star-reexport` — `reasons_lib/__init__.py` contains exactly one functional line, `from reasons import *`, making its entire public API a mirror of `reasons/__init__.py`.
- `reasons-has-no-explicit-all` — `reasons/__init__.py` defines `Justification`, `Node`, and `Nogood` but declares no `__all__`, so `from reasons import *` also exports `dataclass` and `field`.
- `ftl-reasons-is-the-distribution-not-a-dependency` — `pyproject.toml` sets `name = "ftl-reasons"` and `dependencies = []`; no manifest in the repo pins `ftl-reasons` as an external requirement.
- `setuptools-ships-both-packages` — `[tool.setuptools] packages = ["reasons", "reasons_lib"]` causes both directories to be installed even though only `reasons` is canonical.
- `reasons-lib-has-zero-internal-callers` — Grepping for `reasons_lib` across the codebase yields 0 source matches; references appear only in `CLAUDE.md` (lines 24, 35) and `CHANGELOG.md` (line 136).
- `reasons-lib-is-a-rename-compat-layer` — `CLAUDE.md:35` labels it a "backwards-compat shim" and `CHANGELOG.md:136` references a prior `reasons_lib.api` module, indicating it predates the `reasons` package rename.
