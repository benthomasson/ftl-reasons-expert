---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Decide whether source modules should add `__all__` or whether shims should use explicit re-exports.

# Should source modules add `__all__`, or should shims use explicit re-exports?

## What the code currently does

The evidence is unambiguous:

- **No `__all__` exists anywhere in the repo.** The `find_all_declarations` search returns `total_count: 0`.
- Both shims lean on bare star imports:
  - `reasons_lib/__init__.py` line 3: `from reasons import *  # noqa: F401,F403`
  - `reasons_lib/api.py` line 3: `from reasons.api import *  # noqa: F401,F403`
- The canonical packages do **not** declare a public API:
  - `reasons/__init__.py` (59 lines) binds `dataclass`, `field` (from `from dataclasses import dataclass, field`), then defines `Justification`, `Node`, `Nogood`.
  - `reasons/api.py` (6702 lines; only lines 0–239 were inspected) binds many public names even in the first ~240 lines: `DEFAULT_DB`, `clear_network_cache`, `init_db`, `ensure_namespace`, plus imported names `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `Callable`, `datetime`, `timezone`, `combinations`, `Path`, `Justification`, `build_meta`, `Network`, `PROPOSALS_SCHEMA`, `Storage`, `logger`.
- `CLAUDE.md` line 35 documents the shim as a "backwards-compat shim — re-exports from `reasons/`", and line 24 confirms `reasons_lib` exists only for backward compatibility.
- `reasons_lib` is not exercised by tests (`find_reasons_lib_usage_in_tests` → 0).

## Why the current state is broken

Because the source modules have no `__all__`, `import *` copies **every public name bound in the module's namespace**. Concretely:

- `from reasons_lib import *` currently yields `dataclass`, `field`, `Justification`, `Node`, `Nogood` — two of which are implementation details.
- `from reasons_lib.api import *` currently re-exports `json`, `os`, `Path`, `Storage`, `logger`, `Network`, `build_meta`, `PROPOSALS_SCHEMA`, `Justification`, and the public functions. That's a large accidental API surface, not the intended one.

The `# noqa: F401,F403` comments are a smell: they acknowledge the leak instead of fixing it.

## The two options

### Option A — Add `__all__` to the source modules (recommended)

Define the public contract once, in the canonical package:

```python
# reasons/__init__.py
__all__ = ["Justification", "Node", "Nogood"]
```

```python
# reasons/api.py
__all__ = [
    "DEFAULT_DB",
    "clear_network_cache",
    "init_db",
    "ensure_namespace",
    # …full curated list from the remaining ~6,400 lines…
]
```

Benefits:

- **Single source of truth.** The public API lives with the code it exposes; shims become trivially correct without duplicating the list.
- **Fixes the leak at the root.** Anyone doing `from reasons.api import *` (not just `reasons_lib`) gets the intended API.
- **Tooling wins.** IDEs, `pydoc`, Sphinx, and linters that inspect `__all__` behave correctly.
- **No drift.** If a function is renamed or added in `reasons/api.py`, the shim automatically stays in sync — you can't have "shim lists X but source renamed it to Y."
- **Explicit is still explicit.** The shim's `from reasons import *` now resolves to a well-defined set; the `# noqa: F403` can be dropped or configured, and `__all__` documents intent.

Cost: `reasons/api.py` is 6,702 lines, so enumerating the public API is real work — but it is a one-time curation that also documents the library's surface.

### Option B — Explicit re-exports in the shims

```python
# reasons_lib/__init__.py
from reasons import Justification, Node, Nogood
__all__ = ["Justification", "Node", "Nogood"]
```

Benefits:

- Doesn't touch the source.
- Easier to review in isolation.

Costs:

- **Duplicates the public-API list** in each shim, so it drifts whenever the source changes.
- **Doesn't fix the leak** — `from reasons.api import *` still leaks everywhere else.
- **Doesn't remove `# noqa`** — explicit imports still need `__all__` in the shim or `as` aliases to satisfy F401, so you trade one suppression for another.
- `reasons/api.py` is enormous; maintaining an in-shim mirror of its public surface is exactly the kind of bookkeeping `__all__` was invented to eliminate.

## Recommendation

**Add `__all__` to the source modules** (`reasons/__init__.py` and `reasons/api.py`). Keep the shims as thin star-import wrappers; they will then correctly forward the intended public API.

Specifically:

1. `reasons/__init__.py` line 59 → append `__all__ = ["Justification", "Node", "Nogood"]`. This immediately stops `dataclass` and `field` from leaking into `reasons_lib`.
2. `reasons/api.py` → append a curated `__all__` enumerating only the intended public functions/constants (the `_`-prefixed helpers such as `_with_network`, `_is_visible`, `_get_node_tags`, `_filter_by_tags`, `_resolve_namespace`, `_pg_dispatch` are already excluded by the underscore convention and can be omitted from `__all__`).
3. Optionally, once `__all__` exists in the source, replace the shims' `# noqa: F401,F403` with a single `# noqa: F403` (the F401 no longer applies to `import *` when `__all__` is defined — verify with your Ruff version).

**Do not** implement Option B as the primary fix. It's acceptable only if you cannot modify `reasons/` — but `reasons/` is the source module, so that constraint doesn't apply here.

## What's missing from the observations

- Only lines 0–239 of `reasons/api.py` were inspected; I cannot enumerate the full public API for the `__all__` list. You'll need to scan the remaining ~6,462 lines (or generate the list from `ast` / `ruff` introspection).
- `reasons_lib` has no test coverage, so it's not established whether real external consumers depend on the leaked names (e.g., someone doing `from reasons_lib.api import Path`). If so, the `__all__` migration is a behavior change that needs release notes.
- The `noqa: F403` configuration in the project's Ruff setup wasn't inspected; the exact lint impact of adding `__all__` should be verified against the project's ruff config.

## Topics to Explore

- [file] `reasons/api.py` — Full 6,702-line source; needed to curate the `__all__` list and to confirm which public names are intended for re-export
- [file] `reasons/__init__.py` — Its import of `dataclass`/`field` is the exact leak the shim propagates; verify the three dataclasses are the complete intended public surface
- [file] `reasons_lib/__init__.py` — The 3-line shim whose `import *` semantics depend entirely on the source's `__all__`
- [general] `ruff-lint-config` — Check whether `# noqa: F401,F403` can be dropped once `__all__` is added, and whether Ruff's `F401`/`F403` flags `__all__`-declared names correctly
- [general] `reasons-lib-external-consumers` — Search PyPI/GitHub/downstream imports; if none, `reasons_lib` is a candidate for deprecation rather than repair

## Beliefs

- `no-__all__-anywhere` — The repository contains zero `__all__` declarations, so all star imports resolve to the module's full public namespace rather than a curated API
- `reasons_lib-import-star-leaks-implementation-names` — `reasons_lib/__init__.py` re-exports `dataclass` and `field` (bound at `reasons/__init__.py` line 3) alongside `Justification`, `Node`, and `Nogood` because the source has no `__all__`
- `reasons-api-star-import-leaks-stdlib-and-internals` — `reasons_lib/api.py` re-exports `json`, `os`, `Path`, `Storage`, `logger`, `Network`, `build_meta`, and `PROPOSALS_SCHEMA` because `reasons/api.py` has no `__all__`
- `__all__-enables-correct-shim-forwarding` — Adding `__all__` to `reasons/__init__.py` and `reasons/api.py` is sufficient to make the existing star-import shims re-export only the intended public API, without changing the shims themselves
- `reasons_lib-lacks-test-coverage` — No test file imports `reasons_lib`, so the current leaked API surface is unverified against real consumer expectations
