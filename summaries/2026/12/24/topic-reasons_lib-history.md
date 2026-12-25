---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Check git history or changelog for a rename from `reasons_lib` to `reasons`.

# The `reasons_lib` → `reasons` Rename: What the Record Shows

**Short answer:** Yes, the rename happened — but the changelog doesn't phrase it as "`reasons_lib` → `reasons`." It records a broader **v0.3.0 rename from `rms` to `reasons`**, and the library half of that rename is the `reasons_lib` → `reasons` change you're looking for. `reasons_lib` still exists today, but only as a deliberate backwards-compatibility shim.

## The timeline, from `CHANGELOG.md`

| Version | Date | Evidence |
|---|---|---|
| 0.1.0 | 2026-03-23 | "Python API layer (`reasons_lib.api`) returning dicts for CLI and tool-call consumers" (line 136) — so the original library package was **`reasons_lib`** |
| 0.3.0 | 2026-03-23 | "Renamed from `rms` to `reasons` (**CLI, library, package**)… Published to PyPI as `ftl-reasons`" |

Note the asymmetry: the 0.3.0 entry cites `rms` as the old name (the CLI/package name), while the 0.1.0 entry shows the library was `reasons_lib`. The most consistent reading is that pre-0.3.0 you had an `rms` CLI plus a `reasons_lib` library, and v0.3.0 — released just two days after the initial release — unified everything under `reasons`.

The rationale is worth pausing on: the rename was "based on 5pp LLM accuracy improvement in ablation study." This is a tool *designed to be invoked by LLM agents* (see the `derive` command's "propose deeper reasoning chains… via LLM", the `import-agent`/`sync-agent` commands, and the `reasons-mcp = "reasons.mcp_server:main"` entry point in `pyproject.toml`). The name `reasons` measurably made agents better at using the tool.

## What `reasons_lib` is now

Not deleted — stubbed. `reasons_lib/__init__.py` is exactly three lines:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

- It re-exports the data model from `reasons/__init__.py` (`Justification`, `Node`, `Nogood`; that file defines no `__all__`, so the star-import also drags along the `dataclass`/`field` names it imported).
- `pyproject.toml` deliberately ships both: `packages = ["reasons", "reasons_lib"]` under `[tool.setuptools]`.
- The `[project.scripts]` entry points (`reasons`, `reasons-mcp`) point only into `reasons.*` — nothing references `reasons_lib`.
- Grep confirms it: **zero** matches for `reasons_lib` in code. The only references are documentation — `CHANGELOG.md:136` (historical) and `CLAUDE.md:24` / `CLAUDE.md:35`, which explicitly describe it as "backwards-compat shim — re-exports from reasons/".

So internally the shim is dead weight — even `tests/conftest.py` imports only `os`, `uuid`, and `pytest`. It exists solely for external consumers who might still `import reasons_lib`.

## Two caveats before relying on the shim

1. **It likely does not restore the original import path.** The 0.1.0 API layer was `reasons_lib.api` — a *submodule*. `from reasons import *` re-exports top-level names only; star-imports don't expose submodules, and `reasons/__init__.py` never imports its own `api`. So `from reasons_lib.api import ...` will fail with the shim as observed, unless there's an unlisted `reasons_lib/api.py` (the observations show only the 3-line `__init__.py`, and `CLAUDE.md` describes the directory as nothing but a shim). Verify before assuming old scripts still run.
2. **The changelog can't date the shim's introduction.** No entry mentions adding it — and `CHANGELOG.md` stops at **0.18.0** (2026-04-25) while `pyproject.toml` declares **0.59.0**, leaving roughly 41 releases undocumented (0.11.0 is missing even from the documented range; 0.8.0/0.9.0 appear only parenthetically inside 0.10.0's entry). If the shim landed anywhere in 0.19.0–0.59.0, the changelog is silent on it.

## What's missing from these observations

The task says "check git history **or** changelog" — only the changelog was consulted. Git history would settle:

- **When the shim was added** (`git log --follow -- reasons_lib/`, `git log --diff-filter=A`, then `git tag --contains`).
- **What the pre-rename layout looked like** — was `reasons_lib/` a full package at v0.1.0–v0.2.0, or was the 0.1.0 line retro-edited?
- **The rename diff itself** — `git diff v0.2.0 v0.3.0` would show whether it was a straight move-plus-rewrite and whether a shim existed from day one of the rename.

Honest summary: **the changelog proves the rename happened at v0.3.0 and that `reasons_lib` was the pre-rename library name; it does not tell you when the current shim appeared or whether it faithfully restores the old API surface.**

## Topics to Explore

- [general] `reasons-lib-git-history` — Run `git log --follow -- reasons_lib/` and `git log --diff-filter=A` to date the shim's introduction and check whether `reasons_lib` was ever a full package before v0.3.0; the stale changelog can't answer this.
- [diff] `v0.2.0..v0.3.0` — The rename release: see exactly how `rms`/`reasons_lib` became `reasons` across CLI, library, and packaging, and whether the compat shim existed at rename time.
- [general] `api-layer-location` — Locate the modern successor to `reasons_lib.api` (0.1.0's dict-returning API layer — likely `reasons/api.py`, given the `reasons.cli`/`reasons.mcp_server` entry points) and compare its exports against what the shim re-exports.
- [file] `CLAUDE.md` — The maintainers' own map of the dual-package layout (lines 24 and 35 document the `reasons`/`reasons_lib` split); the full file likely lists every module in `reasons/`.
- [function] `reasons/mcp_server.py:main` — The MCP server exposing this tool to LLM agents — the consumers whose 5pp accuracy gain motivated the v0.3.0 rename in the first place.

## Beliefs

- `reasons_lib-reexports-reasons` — `reasons_lib/__init__.py` contains no logic of its own; its sole statement is `from reasons import *`, re-exporting the `Justification`, `Node`, and `Nogood` dataclasses defined in `reasons/__init__.py`.
- `reasons-replaces-reasons-lib-and-rms` — The v0.3.0 release (2026-03-23) renamed the CLI from `rms` and the library from `reasons_lib` to the unified name `reasons`, publishing the distribution to PyPI as `ftl-reasons`.
- `pyproject-contains-reasons-and-reasons-lib` — `pyproject.toml`'s `[tool.setuptools]` section lists `packages = ["reasons", "reasons_lib"]`, so the compat shim ships to PyPI alongside the real package.
- `changelog-lags-pyproject-version` — `CHANGELOG.md`'s most recent entry is 0.18.0 (2026-04-25) while `pyproject.toml` declares version 0.59.0, leaving roughly 41 releases undocumented.
- `reasons-lib-shim-omits-api-submodule` — The shim re-exports only top-level names and does not restore the pre-rename `reasons_lib.api` module path referenced in the 0.1.0 changelog entry, so `from reasons_lib.api import ...` fails as observed.
