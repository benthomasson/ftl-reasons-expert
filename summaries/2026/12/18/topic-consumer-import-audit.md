---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: grep for `from reasons_lib.` and `import reasons_lib.` across the repo and downstream users to identify whether any of the currently-leaked names (e.g. `Storage`, `DEFAULT_DB`) are being relied on.

Short answer: **the observed greps found no reliance on `reasons_lib` import paths**. In the provided search, nothing imports `reasons_lib` either through a dotted submodule path or through `from reasons_lib import ...`. The real usages of `Storage` and `DEFAULT_DB` are against the canonical `reasons` package, not the compatibility shim.

## What the grep results show

- Pattern `from reasons_lib\.|import reasons_lib\.` had **0 matches**.
  - This means no observed statements like `from reasons_lib.storage import Storage` or `import reasons_lib.api`.
- Pattern `from reasons_lib import` had **0 matches**.
  - This means no observed statements like `from reasons_lib import Storage` or `from reasons_lib import DEFAULT_DB`.

So, from the available evidence, there is **no direct in-repo usage of leaked names through `reasons_lib`**.

## Why the shim exists

`reasons_lib/__init__.py` is only a backwards-compatibility shim:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

This re-exports whatever is exposed by `reasons/__init__.py`. Based on the observed content of `reasons/__init__.py`, that currently includes the dataclasses `Justification`, `Node`, and `Nogood` — not `Storage` or `DEFAULT_DB`.

## Where `Storage` and `DEFAULT_DB` are actually used

`Storage` is defined in `reasons/storage.py:146`:

```python
class Storage:
```

It is imported and used from the canonical package paths:

- `reasons/api.py:26` — `from .storage import PROPOSALS_SCHEMA, Storage`
- `reasons/api.py:134` — `self.store = Storage(db_path)`
- `reasons/api.py:211` — `store = Storage(db_path, project_name=project_name)`
- `tests/test_dependents_integrity.py:15` — `from reasons.storage import Storage`
- `tests/test_dialectical.py:12` — `from reasons.storage import Storage`
- `tests/test_import_agent.py:391` and `:438` — `from reasons.storage import Storage`
- `tests/test_merkle.py:46`, `:74`, `:125` — `from reasons.storage import Storage`
- `tests/test_metadata_extended.py:26` — `from reasons.storage import Storage`
- `tests/test_nogood_id.py:14` — `from reasons.storage import Storage`

None of these rely on `reasons_lib`.

`DEFAULT_DB` is defined in `reasons/api.py:31`:

```python
DEFAULT_DB = "reasons.db"
```

It is used extensively as a default argument inside `reasons/api.py`, for example:

- `reasons/api.py:191` — `def init_db(db_path: str = DEFAULT_DB, ...)`
- `reasons/api.py:216` — `def ensure_namespace(namespace: str, db_path: str = DEFAULT_DB, ...)`
- `reasons/api.py:242` — `def list_namespaces(db_path: str = DEFAULT_DB, ...)`
- `reasons/api.py:473` — `def retract_node(..., db_path: str = DEFAULT_DB, ...)`

It is also accessed through the `api` module in `reasons/mcp_server.py:43`:

```python
return api.DEFAULT_DB
```

Again, none of these import or access `DEFAULT_DB` through `reasons_lib`.

## Important caveat

The grep results are enough to say **no observed code uses `reasons_lib` import statements**, but they are not a complete proof for every possible consumer. The current patterns do not cover:

- plain `import reasons_lib`
- `import reasons_lib as rl`
- dynamic imports such as `importlib.import_module("reasons_lib...")`
- `getattr(reasons_lib, "Storage")`
- external downstream repositories or installed packages not included in this search
- string-based references in configuration or documentation

So the safe conclusion is: **within the observed repo search, no code relies on `Storage`, `DEFAULT_DB`, or other names via `reasons_lib`**. Before removing or tightening the shim, run an expanded search for plain/dynamic imports and external consumers.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Confirms the compatibility shim is just `from reasons import *`; useful for deciding whether to add `__all__` or deprecate it.
- [file] `reasons/__init__.py` — Defines the actual star-import surface for the shim; check whether `Storage` or `DEFAULT_DB` are exposed there.
- [file] `reasons/storage.py` — Contains the `Storage` class definition and its lifecycle; internal tests import it from `reasons.storage`, not `reasons_lib`.
- [file] `reasons/api.py` — Defines `DEFAULT_DB` and most public API functions that use it as a default argument.
- [general] `expanded-import-search` — Search for plain `import reasons_lib`, aliases, `importlib`, dynamic imports, and external downstream consumers before deleting the shim.

## Beliefs

- `reasons-lib-grep-dotted-imports-zero` — The pattern `from reasons_lib\.|import reasons_lib\.` has zero matches in the provided search.
- `reasons-lib-root-imports-zero` — The pattern `from reasons_lib import` has zero matches in the provided search.
- `reasons-lib-shim-star-imports-reasons` — `reasons_lib/__init__.py` re-exports via `from reasons import *`.
- `reasons-init-exports-dataclasses-not-storage` — The observed `reasons/__init__.py` defines `Justification`, `Node`, and `Nogood` and does not define or import `Storage` or `DEFAULT_DB`.
- `storage-defined-in-reasons-storage` — `Storage` is defined at `reasons/storage.py:146` and is imported in tests from `reasons.storage`, not from `reasons_lib`.
- `default-db-defined-in-reasons-api` — `DEFAULT_DB` is defined at `reasons/api.py:31` and is used by `reasons/api.py` and `reasons/mcp_server.py`, not through `reasons_lib`.
