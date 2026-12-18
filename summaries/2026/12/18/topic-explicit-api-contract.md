---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Decide whether to add `__all__` and documentation so `reasons.api` and `reasons_lib.api` do not leak incidental imports.

## Decision

**Yes — add `__all__` to `reasons/api.py` and mirror it in `reasons_lib/api.py`; update the docstrings to describe the public surface.** This is the right, low-risk fix for the star-import leak.

Caveat: `__all__` controls `from module import *` and documentation tooling. It does **not** remove incidental imports from the module namespace. So if the requirement is “`reasons.api.json` must not exist as an attribute,” you need private import aliases or lazy imports instead. If the requirement is “`from reasons.api import *` and `from reasons_lib.api import *` should expose only the supported API,” `__all__` is sufficient.

## Why this is needed

`reasons/api.py` is a 6,702-line module with no `__all__` anywhere in the repo:

- `grep_dunder_all_conventions` found **0** matches.
- The top of `reasons/api.py` imports many implementation/infrastructure names: `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `Callable`, `datetime`, `timezone`, `combinations`, `Path`, `Justification`, `pubsub`, `build_meta`, `Network`, `PROPOSALS_SCHEMA`, `Storage`.
- Without `__all__`, `from reasons.api import *` exports all non-underscore module-level names, including those imports and `logger`.

`reasons_lib/api.py` is only three lines and directly inherits that leak:

```python
"""Backwards-compatibility shim — use ``from reasons.api`` instead."""
from reasons.api import *  # noqa: F401,F403
```

That is `reasons_lib/api.py:2`. So `reasons_lib.api` leaks the same incidental names unless `reasons.api` defines `__all__`.

The current documentation is directionally useful but not precise enough:

- `reasons/api.py` has a module docstring saying it provides standalone functions for callers, but does not state which names are public.
- `reasons_lib/api.py` says it is a backwards-compatibility shim, but does not state that it should re-export only the supported API.

## Recommended implementation

In `reasons/api.py`, add a module-level `__all__` near the top after imports/constants:

```python
__all__ = [
    "DEFAULT_DB",
    "clear_network_cache",
    "init_db",
    "add_node",
    "retract_node",
    # ... all intended public functions/classes/constants
]
```

The exact list cannot be finalized from the observations because only the first 200 lines of `reasons/api.py` were returned. The full 6,702-line file must be scanned for top-level public `def`s, classes, and constants. The first 200 lines already show public candidates such as `clear_network_cache` and `init_db`.

In `reasons_lib/api.py`, keep the star import but explicitly alias `__all__`:

```python
"""Backwards-compatibility shim — use ``from reasons.api`` instead.

Re-exports only the public names defined by ``reasons.api.__all__``.
"""
from reasons.api import *  # noqa: F401,F403
from reasons.api import __all__ as __all__  # noqa: F401
```

This makes `reasons_lib.api.__all__` available for tools and makes the shim’s intent explicit.

Also update the `reasons/api.py` docstring with a sentence like:

> The supported public surface is listed in `__all__`. Imported modules and underscore-prefixed helpers are implementation details.

## Important compatibility note

`__all__` does **not** break existing explicit private imports. The grep results show private names are imported explicitly from `reasons.api`:

- `reasons/pg.py:943` imports `_STOP_WORDS`
- `reasons/pg.py:1324` imports `_TOPIC_STOP_WORDS`
- `tests/test_dependents_integrity.py:347,364` imports `_rewrite_dependents`
- `tests/test_merkle.py:109,151,202` imports `_with_network`
- `tests/test_api.py:325` etc. import `_fts_search`, `_fts_query`, `_merge_ranked`
- `tests/test_network_cache.py:6` imports several names explicitly

Those imports will continue to work because `__all__` only affects star imports. This is a strong reason to use `__all__` rather than renaming or deleting private helpers.

Also, `grep_reasons_lib_api_usage` found **0** internal usages of `reasons_lib.api`, so internal breakage risk from tightening the shim is low. External consumers of the backwards-compatibility shim remain the unknown risk.

## Topics to Explore

- [file] `reasons/api.py` — Need the full 6,702-line file to enumerate every public function/class/constant for a complete `__all__`.
- [file] `reasons_lib/api.py` — The shim should explicitly mirror `reasons.api.__all__` and document that only public names are re-exported.
- [general] `public-api-surface` — Audit external or documented consumers that rely on `from reasons.api import *` or `from reasons_lib.api import *`.
- [function] `reasons/api.py:init_db` — Example public API function that should be included in `__all__`.
- [general] `namespace-hygiene` — Decide whether `__all__` alone is enough or whether incidental imports should also be renamed to `_json`, `_os`, etc.

## Beliefs

- `reasons-api-has-no-dunder-all` — `reasons/api.py` currently has no `__all__`, so star imports expose all non-underscore module-level names.
- `reasons-lib-api-relies-on-star-import` — `reasons_lib/api.py:2` re-exports `reasons.api` via `from reasons.api import *`.
- `dunder-all-controls-star-import-not-explicit-import` — Adding `__all__` does not block explicit imports such as `from reasons.api import _fts_search`.
- `internal-private-imports-exist` — `reasons/pg.py` and multiple tests explicitly import private names from `reasons.api`, so those names must remain present.
- `reasons-lib-api-has-no-internal-consumers` — The grep for `from reasons_lib.api import` and `import reasons_lib.api` found zero matches, so internal breakage risk from tightening the shim is low.
