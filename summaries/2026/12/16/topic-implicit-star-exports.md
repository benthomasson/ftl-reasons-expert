---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Investigate how missing `__all__` affects `from reasons.api import *` and similar shims across both packages.

# How missing `__all__` affects `from reasons.api import *` and the `reasons_lib` shims

## Quick recap of the Python rule

When a module has no `__all__`, `from mod import *` binds every name in `mod.__dict__` that **does not start with `_`** — including imported modules, imported classes, and module-level constants. It does not know the difference between "I defined this here" and "I imported this from somewhere else."

`search_all_definitions` for `__all__` returned **0 matches** across the entire codebase, so `reasons/api.py`, `reasons/__init__.py`, every `reasons_lib/*.py` shim, and `reasons_lib/__init__.py` all fall back to that implicit rule.

## What that does to `reasons_lib/api.py`

`reasons_lib/api.py` is two lines (`read_reasons_lib_api`):

```python
from reasons.api import *  # noqa: F401,F403
```

Because `reasons/api.py` has no `__all__`, this star import re-exports:

1. **Public functions defined in `reasons.api`** — `init_db`, `add_node`, `retract_node`, `assert_node`, `propagate`, `show_node`, `explain_node`, `add_nogood`, `add_justification`, `get_status`, `get_belief_set`, `get_log`, `export_network`, `list_nodes`, `search`, `ensure_namespace`, `list_namespaces`, `clear_network_cache`, … (all start without `_`).
2. **Public constants** — `DEFAULT_DB` (line 30 of `reasons/api.py`) and `SOURCE_TYPES`.
3. **Everything imported at the top of `reasons/api.py` that doesn't start with `_`** — this is the leaked surface. From the import block around **lines 9–25**:
   - `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`
   - `Callable`, `datetime`, `timezone`, `combinations`, `Path`
   - `Justification`, `pubsub`, `build_meta`, `Network`, `PROPOSALS_SCHEMA`, `Storage`
   - `logger` (line 28 — no underscore, so it is re-exported)

   Practically: a downstream user can now write `from reasons_lib.api import Storage` or `from reasons_lib.api import json` and it will "work." That silently couples the shim to implementation details of `reasons.api`.

4. **It does NOT re-export anything starting with `_`.** Helpers that are core to the module's behavior — `_pg_dispatch`, `_with_network`, `_is_visible`, `_get_node_tags`, `_filter_by_tags`, `_resolve_namespace`, `_network_cache`, `_fts_search`, `_fts_query`, `_merge_ranked`, `_rewrite_dependents`, `_STOP_WORDS`, `_TOPIC_STOP_WORDS` — are invisible through the shim.

The `# noqa: F401,F403` on line 2 is a symptom: flake8 cannot tell that this star import is "intentional" because there is no `__all__` to declare the intended export list.

## What that does to `reasons_lib/__init__.py`

`reasons_lib/__init__.py` (line 2) is `from reasons import *`. But `reasons/__init__.py` (58 lines) does **not** import `api`, `storage`, `network`, `cli`, etc. It only defines three dataclasses and imports two symbols from `dataclasses`. So `from reasons_lib import *` (or `from reasons_lib import add_node`) resolves to only:

- `Justification`, `Node`, `Nogood` (the dataclasses)
- `dataclass`, `field` (leaked from `from dataclasses import dataclass, field`)

Consequently **`from reasons_lib import add_node` fails** — the shim's package `__init__` never re-exports the API functions. Users must reach `from reasons_lib.api import add_node`, which in turn is just the star-import facade.

The `dataclass` / `field` leak into `reasons_lib` is the same `__all__`-less footgun as the api shim, just with a smaller set of symbols.

## What that does to the 33 shim modules

`search_star_imports` lists **33** identical one-line shims, e.g.:

- `reasons_lib/api.py:2`
- `reasons_lib/ask.py:2`
- `reasons_lib/cli.py:2`
- `reasons_lib/storage.py`-style patterns (list truncated at 30 in the observation, total_count 33)
- `reasons_lib/review_justifications.py:2`

Every one of them re-exports the entire non-underscore namespace of the corresponding `reasons.<module>`. If any of those modules imports `argparse`, `json`, `sys`, `logging`, or one of the internal classes, that dependency appears on the shim's surface too. Nothing in the repo controls or documents what those 33 modules actually export.

## Why tests don't hit the shim limitation

`search_api_shim_imports` shows the tests bypass `reasons_lib.api` entirely and import from `reasons.api` directly:

- `tests/test_merkle.py:109`, `:151`, `:202` — `from reasons.api import _with_network`
- `tests/test_api.py:325, 331, 337, 343, 350, 374, 395, 401, 407, 419, 425` — `from reasons.api import _fts_search` / `_fts_query`
- `tests/test_api.py:2039` — `from reasons.api import _merge_ranked`
- `tests/test_dependents_integrity.py:347, 364` — `from reasons.api import _rewrite_dependents`
- `tests/test_network_cache.py:6, 202`, `tests/test_pg_dispatch.py:9` — import `reasons.api` directly

That matches the `__all__`-less behavior: those `_`-prefixed names are inaccessible through the shim, so the tests have no choice. `reasons/pg.py:943` and `:1324` similarly import `_STOP_WORDS` and `_TOPIC_STOP_WORDS` from `reasons.api` — another sign that the shim is not a complete alias.

## Consequences worth calling out

- **Silent API drift.** Adding a `def helper(...)` (no underscore) to `reasons/api.py`, or adding an `import` at the top, silently expands the `reasons_lib.api` public surface. Conversely, renaming a public function to `_old_name` (e.g. during deprecation) silently removes it from the shim with no error and no deprecation shim.
- **No stable contract.** `__all__` is the only mechanical way to say "these are the names this module is willing to export." Without it, tooling (IDE autocompletion, `pydoc`, `help()`, type-checkers, any future `py.typed` typing audits) sees `reasons_lib.api` as containing `json`, `Storage`, and `PSchema`-style constants, not the curated dict-returning API functions.
- **Shims are not exact aliases.** `reasons_lib.api.add_node is reasons.api.add_node` → True (same object), but `reasons_lib.api._with_network` → `AttributeError`. Any consumer who treats the `reasons_lib.*` tree as a drop-in mirror of `reasons.*` will trip over the private-name gap.
- **The `# noqa` blocks lint from doing its job.** With `__all__` defined in `reasons.api`, flake8 could flag "imported but unused" or "undefined export" per-symbol; without it, `F403` fires on every shim and the project suppresses it.

## What's missing from the observations

The excerpt of `reasons/api.py` only covers lines 1–400. To fully enumerate the shim's re-exported surface you'd need the remaining ~6300 lines to confirm which names are public top-level (e.g. `retract_node`, `propagate`, `add_justification`, `search`, etc.) and whether any additional module-level imported classes or constants exist beyond the ones in the header. Similarly, the repositories' `setup.py`/`pyproject.toml` and any docs that declare the intended public API are not included.

## Topics to Explore

- [file] `reasons_lib/api.py` — The one-line star shim; diff its `dir()` against `reasons.api`'s `dir()` to see exactly what leaks in and what stays private
- [function] `reasons/api.py:_with_network` — Representative private helper that is not re-exported; used across tests that reach into `reasons.api` directly
- [file] `reasons/__init__.py` — Minimal package `__init__` that does not import `api`; explains why `from reasons_lib import add_node` fails and why `from reasons_lib import *` is tiny
- [general] `public-api-boundary` — Whether the intended public package is `reasons` or `reasons_lib`, and where the boundary is documented (or not)
- [general] `noqa-policy` — How `# noqa: F401,F403` is applied across the 33 shims and whether introducing `__all__` would let flake8 verify exports

## Beliefs

- `reasons-api-has-no-all` — `reasons/api.py` defines no `__all__`, so `from reasons.api import *` re-exports every non-underscore module-level name, including imported stdlib modules and internal classes like `Network` and `Storage`.
- `reasons-lib-api-shim-leaks-imports` — `reasons_lib/api.py` line 2 star-imports `reasons.api`, so its public surface includes `json`, `os`, `logger`, `DEFAULT_DB`, `SOURCE_TYPES`, `Justification`, `Network`, `Storage`, and `PROPOSALS_SCHEMA` alongside the intended API functions.
- `reasons-lib-api-excludes-private-helpers` — Because `reasons.api` defines no `__all__` and Python skips underscore-prefixed names in star imports, `from reasons_lib.api import _with_network` and `_fts_search` fail, which is why tests import them from `reasons.api` directly (e.g. `tests/test_merkle.py:109`, `tests/test_api.py:325`).
- `reasons-lib-init-does-not-reexport-api` — `reasons_lib/__init__.py`'s `from reasons import *` only re-exports `Justification`, `Node`, `Nogood`, `dataclass`, and `field`; the `api` module is not imported by `reasons/__init__.py`, so API functions are not available from `reasons_lib` itself.
- `reasons-lib-is-a-star-import-facade` — `reasons_lib` consists of 33 one-line modules that each do `from reasons.<module> import *`, making it a mirror of `reasons` via implicit (no-`__all__`) star exports.
