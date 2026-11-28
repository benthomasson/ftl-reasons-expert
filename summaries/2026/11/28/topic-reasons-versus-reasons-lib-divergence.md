---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Diff the two packages to determine which is canonical and whether `reasons_lib` should be deleted, vendored, or made a thin re-export.

# Canonical Package Diff: `reasons` vs `reasons_lib`

## Verdict

**`reasons` is the canonical package.** `reasons_lib` is already a **thin re-export shim** — it is *not* vendored, and every submodule is a one-line wildcard forward. The choice therefore is not between three states, but between **keeping the current thin shim** or **deleting it**. Vendoring would be strictly worse than either: it would duplicate the implementation into two files per module while leaving `reasons` untouched as the actual source of truth (creating two code paths that can silently diverge).

---

## 1. Side-by-side evidence

### Canonical side: `reasons/`
- `reasons/__init__.py` (59 lines) defines the domain model: `Justification`, `Node`, `Nogood` dataclasses (lines 6–59). It actually owns state (the `dataclass`/`field` imports at line 3).
- `reasons/api.py` has **real** module-level imports: `copy, json, logging, os, re, sqlite3, sys`, plus `collections.abc`, `datetime`, `itertools`, `pathlib`, and internal `Justification`, `pubsub`, `metadata.build_meta`, `network.Network`, `storage.PROPOSALS_SCHEMA`, `storage.Storage`.
- Only `reasons` gets entry points: `pyproject.toml` line 33–34 maps `reasons = reasons.cli:main` and `reasons-mcp = reasons.mcp_server:main`.
- All internal code imports the canonical package: `reasons/mcp_server.py:23` `from reasons import api`; `reasons/pg.py:943,1324` `from reasons.api import _STOP_WORDS` / `_TOPIC_STOP_WORDS`.
- `tests/conftest.py:22` imports `from reasons.pg import PgApi` — the test suite uses canonical names exclusively.

### Duplicate side: `reasons_lib/`
- `reasons_lib/__init__.py` is 3 lines: a docstring plus `from reasons import *` (line 2).
- Every observed submodule is a re-export shim: `reasons_lib/api.py`, `ask.py`, `build_wiki.py`, `check_stale.py`, `cli.py`, `cluster.py`, `compact.py`, `contradictions.py`, `derive.py`, `export_card.py`, `export_markdown.py`, `hf.py`, `import_agent.py`, `import_beliefs.py`, `llm.py`, `mcp_client.py`, `mcp_server.py`, `metadata.py`, `mind_service.py`, `network.py`, `pg.py`, `propose_update.py`, `pubsub.py`, `repair.py`, `repair_premises.py`, `report_belief.py` — all one-line `from reasons.X import *` with `# noqa: F401,F403`. `reasons_lib/api.py` has zero own imports; only `from reasons.api import *`.
- **No code outside `reasons_lib/` imports `reasons_lib`.** `total_count: 250` in `imports_of_either_package` includes many `reasons.*` imports within `reasons/` itself; every observed `reasons_lib`-import site is inside `reasons_lib/`. The reference list in `all_references_to_reasons_lib` is only docs/config/generated metadata:
  - `CHANGELOG.md:136` — describes the historical `reasons_lib.api` layer
  - `CLAUDE.md:24,35` — explicitly says "backwards-compat shim — re-exports from reasons/"
  - `pyproject.toml:31` — `packages = ["reasons", "reasons_lib"]`
  - `.forge/proposed-entries.json:2–14` — generated docs entries

`pyproject.toml` line 31 confirms it is packaged but not given a console script — the shim exists for **library import compatibility only**.

---

## 2. What "vendored" would cost

Vendoring means copying each module body into `reasons_lib/`. That is a regression from the current state:
- **Two sources of truth** for every module, including `reasons/api.py`, which is where routing / persistence logic lives.
- `reasons/pg.py:943,1324` depends on `reasons.api._STOP_WORDS` / `_TOPIC_STOP_WORDS`; a vendored `reasons_lib/api.py` would need to remain symmetric forever, and any fix landing only in `reasons/` would never reach `reasons_lib/`.
- Version bumping (`0.58.0` on line 5) would have to be applied twice per policy change.

Vendoring only makes sense when the source package cannot be a normal dependency — not the case here, since `reasons_lib/__init__.py` already imports `reasons` directly.

---

## 3. What "delete" would cost

Deleting `reasons_lib/` breaks anyone doing:
- `import reasons_lib` → would fail (no `__init__.py`)
- `from reasons_lib.api import X` → would fail even though `reasons.api.X` exists
- `from reasons_lib.pg import PgApi` → CLI users are safe (entry points target `reasons.cli` / `reasons.mcp_server`), but any external library consumer of the historical `reasons_lib.*` surface would break.

The repo is at `0.58.0` (pre-1.0), which gives latitude for a breaking change, but the shim cost is essentially zero — 26+ files each 3 lines. Unless CI confirms no external consumer is pinned, the deletion is not justified strictly for correctness.

---

## 4. Subtle divergences in the current shim

The shim is "thin" but not perfectly faithful:

1. **`__all__` is not propagated.** `from reasons.api import *` pulls `__all__`-listed names if `reasons/api.py` defines `__all__`, but does not itself set `reasons_lib.api.__all__`. Downstream tooling that introspects `__all__` on `reasons_lib.*` will see nothing.
2. **Underscore names are lost.** `from reasons.api import *` skips names starting with `_`. `reasons/pg.py:943,1324` re-imports `_STOP_WORDS` / `_TOPIC_STOP_WORDS` from `reasons.api` — a hypothetical old consumer using `from reasons_lib.api import _STOP_WORDS` would already be broken. If the shim must be preserved, this is a contract worth documenting.
3. **Top-level `__init__.py` leaks `dataclass`/`field`.** `reasons/__init__.py:3` imports `dataclass, field` into the module namespace; `reasons_lib/__init__.py:2` `from reasons import *` therefore re-exports them too. A minimal fix: add `__all__ = ["Justification", "Node", "Nogood"]` to `reasons/__init__.py`; the shim then becomes a clean, explicit surface.

These are all veering toward "keep it as a thin re-export, but tighten it" rather than "delete."

---

## 5. Recommendation

1. **Declare `reasons` canonical.** Update `CLAUDE.md:24` to drop the "also aliased as reasons_lib" claim, and note in `CHANGELOG.md` that `reasons_lib` is a deprecation shim.
2. **Do not vendor.** There is no source-distribution problem motivating it.
3. **Keep `reasons_lib` as a thin re-export for one release cycle** (already the current state). Add:
   - `__all__` in `reasons/__init__.py` to stop leaking `dataclass`/`field`.
   - `warnings.warn(..., DeprecationWarning, stacklevel=2)` in `reasons_lib/__init__.py`.
4. **Then delete `reasons_lib/`** (and drop it from `pyproject.toml:31`) at the next minor version, once no external import shows up in dependents. The `pyproject.toml` entry-point block already points only at `reasons.*`, so deleting is source-compatible for CLI consumers.

---

## 6. Missing information needed to fully decide

- **Actual contents of `reasons_lib/storage.py`** — referenced in `.forge/proposed-entries.json` (line 14) and by `reasons/storage.py`'s canonical role in `reasons/api.py`'s imports, but not shown in the observation. If it is anything other than a one-line re-export, the "already a thin shim" claim needs qualification.
- **The remaining ~220 lines of `imports_of_either_package`** were not provided; a demo consumer inside `reasons/` couldn't hide there, but a demo consumer in `scripts/` or `tests/` could.
- **Dependent-repo / PyPI usage of `reasons_lib`** is not visible from the codebase — needed before scheduling deletion.
- **`reasons_lib/__main__.py` or `python -m reasons_lib`** — if such a file exists, deletion has broader CLI implications.

---

## Topics to Explore

- [file] `reasons_lib/storage.py` — Confirm whether this is really a one-line re-export or a partial shim; it is the one file referenced in `.forge/proposed-entries.json` but not shown in the import evidence.
- [diff] `reasons/api.py` vs `reasons_lib/api.py` — Verifies the 2-line shim and surfaces any name that the wildcard import would silently drop (e.g., `_STOP_WORDS`).
- [file] `pyproject.toml` — The only build-config file; lines 31 and 33–34 confirm package membership and that entry points target `reasons` only.
- [general] `deprecation-policy` — Determines whether a one-cycle deprecation window before deleting `reasons_lib` fits the project's pre-1.0 release cadence at version `0.58.0`.
- [function] `reasons/pg.py:_STOP_WORDS` and `_TOPIC_STOP_WORDS` imports — Illustrates cross-module private-name dependencies inside `reasons/`, which any vendoring would have to replicate exactly.

## Beliefs

- `reasons-is-canonical-package` — `reasons/__init__.py` defines the `Justification`, `Node`, and `Nogood` dataclasses; `reasons_lib/__init__.py` only re-exports them.
- `reasons-lib-is-a-thin-re-export-shim` — Every observed `reasons_lib/*.py` is a single `from reasons.X import *` line, not a vendored copy.
- `reasons-lib-contains-no-original-code` — `reasons_lib/api.py` has zero own imports beyond `from reasons.api import *`; `reasons_lib/__init__.py` is `from reasons import *`.
- `entrypoints-target-reasons-only` — `pyproject.toml:33-34` maps `reasons` and `reasons-mcp` scripts to `reasons.cli:main` and `reasons.mcp_server:main`; no entry point references `reasons_lib`.
- `no-internal-code-imports-reasons-lib` — All `reasons/` modules import from `reasons.*`; the only `reasons_lib` imports are inside `reasons_lib/` itself.
- `tests-require-reasons-not-reasons-lib` — `tests/conftest.py:22` uses `from reasons.pg import PgApi`, confirming the test suite exercises the canonical package.
