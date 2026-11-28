---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: The only practical substitute for the absent telemetry; answers "is anyone still installing/importing the old path?"

## What this is

There is no telemetry in this repo: `search_telemetry_mentions` found **0** matches. So there is no runtime signal that says whether external users still install `ftl-reasons` or `import reasons_lib`.

The practical substitute in this codebase is:

1. Keep the old import path alive as a thin compatibility shim.
2. Search the codebase for references to that old path.
3. Inspect packaging metadata to confirm the shim is still shipped.

That answers the **internal** question — “does anything in this repo still import the old path?” — and it keeps external old imports working. It does **not** measure external installs/imports.

## The old path

The old import path is `reasons_lib`. The current path is `reasons`.

`reasons_lib/__init__.py` is only 3 lines:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

So any old code doing `import reasons_lib` or `from reasons_lib import ...` is transparently redirected to `reasons`.

Packaging still ships it. `pyproject.toml` line 31:

```toml
packages = ["reasons", "reasons_lib"]
```

And `CLAUDE.md` documents the intent:
- line 24: importable as `import reasons` (also aliased as `reasons_lib` for backwards compat)
- line 35: `reasons_lib/` is a backwards-compat shim — re-exports from `reasons/`

## What the substitute actually answers

The dedicated usage search `find_reasons_lib_usages` searched for `reasons_lib` and returned:

```json
{ "matches": [], "total_count": 0 }
```

That means the internal answer is: **no Python source in this codebase imports the old path**.

The broader `search_old_path_mentions` search found 17 matches, but they are documentation, packaging, and generated doc-entry metadata — not runtime imports:

- `CHANGELOG.md` line 136 mentions `reasons_lib.api` in release notes.
- `CLAUDE.md` lines 24 and 35 document the alias/shim.
- `pyproject.toml` line 31 includes `reasons_lib` in the package list.
- `.forge/proposed-entries.json` lines 2–14 list documentation entries for `reasons_lib-*` files.

So the static search is a useful proxy for internal usage: it shows the old path is deliberately retained but not internally imported.

## What it cannot answer

It cannot answer whether **external** users still install or import the old path. The shim makes old imports continue to work, but without telemetry there is no measurement of:

- PyPI download counts for `ftl-reasons`
- import-time usage of `reasons_lib`
- downstream repositories importing `reasons_lib`
- deprecation warnings or logging when the shim is imported

Those signals are absent from the observations. To answer the external question, you would need package registry download stats, GitHub/code search across downstream projects, or import-time instrumentation. None of that exists here.

## Bottom line

The only practical substitute is: **ship `reasons_lib` as a re-export shim and search for `reasons_lib` references in the codebase**. In this repo, that substitute says the old path is still packaged and documented, but no internal source imports it. It does not tell you whether anyone externally still installs or imports the old path.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The entire backwards-compatibility shim; confirm it only re-exports from `reasons`.
- [file] `pyproject.toml` — Packaging config; line 31 shows `reasons_lib` is still included in the distribution.
- [file] `CLAUDE.md` — Lines 24 and 35 document why `reasons_lib` exists and what it maps to.
- [general] `package-registry-download-stats` — The missing external signal needed to approximate whether anyone still installs the package.
- [general] `downstream-code-search` — Search other repositories for `reasons_lib` imports to approximate external usage without telemetry.

## Beliefs

- `reasons-lib-is-a-backwards-compat-shim` — `reasons_lib/__init__.py` re-exports all public names from `reasons` via `from reasons import *`.
- `pyproject-includes-reasons-lib-package` — `pyproject.toml` line 31 lists `reasons_lib` alongside `reasons` in `[tool.setuptools] packages`.
- `no-telemetry-code-in-repo` — A codebase search for `telemetry` returned zero matches.
- `find-reasons-lib-usages-returns-zero-matches` — The dedicated `find_reasons_lib_usages` search for `reasons_lib` returned `total_count: 0`.
- `old-path-mentions-are-docs-and-packaging-only` — The 17 `search_old_path_mentions` matches are in `CHANGELOG.md`, `CLAUDE.md`, `pyproject.toml`, and `.forge/proposed-entries.json`, not in Python source imports.
