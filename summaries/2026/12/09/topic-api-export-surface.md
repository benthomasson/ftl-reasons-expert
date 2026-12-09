---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Use runtime introspection such as `dir(reasons_lib.api)` and `inspect.signature(...)` to see what the shim really exposes.

The shim at `reasons_lib/api.py` is intentionally tiny: line 1 is a compatibility docstring, and line 2 is:

```python
from reasons.api import *
```

There is no observed local wrapper function, `__all__`, `__getattr__`, or `__dir__`. So runtime introspection is the right way to answer: “What does `reasons_lib.api` actually expose?”

### What `dir(reasons_lib.api)` tells you

`dir(reasons_lib.api)` returns the current module namespace after the star import. Because the shim does not define its own API surface, that namespace is mostly a copy of the public names from `reasons.api`.

Important consequence: if `reasons/api.py` does **not** define `__all__`, then `from reasons.api import *` copies every name that does not start with `_`. That includes not only intended API functions such as `init_db`, `add_node`, `clear_network_cache`, etc., but also public imports from `reasons/api.py:10-26`, such as `copy`, `json`, `logging`, `Path`, `Storage`, `Network`, `Justification`, `DEFAULT_DB`, and `logger`.

Private helpers in `reasons/api.py`, such as `_with_network` at line 116, `_is_visible` at line 36, `_get_node_tags` at line 49, and `_filter_by_tags` at line 71, will normally **not** appear in `dir(reasons_lib.api)` because star import skips underscore-prefixed names unless the canonical module explicitly lists them in `__all__`.

So:

```python
import reasons_lib.api as shim
public = [n for n in dir(shim) if not n.startswith("_")]
```

may show a broader namespace than callers expect. That is “what the shim really exposes”: not necessarily a curated API, but the canonical module’s public namespace at import time.

### What `inspect.signature(...)` tells you

Because the shim uses star import rather than wrapper functions, the imported callables are the same objects as the canonical ones. So this should be true:

```python
import reasons_lib.api as shim
import reasons.api as canonical
import inspect

shim.init_db is canonical.init_db
inspect.signature(shim.init_db) == inspect.signature(canonical.init_db)
```

For example, the canonical `init_db` signature begins at `reasons/api.py:191`:

```python
def init_db(db_path: str = DEFAULT_DB, force: bool = False,
            project_name: str = "",
            pg_conninfo=None, domain_id=None) -> dict:
```

`inspect.signature(reasons_lib.api.init_db)` should reflect that exact signature because `reasons_lib.api.init_db` is the same function object as `reasons.api.init_db`. If the shim had used a wrapper like `def init_db(*args, **kwargs)`, the signature would be misleading; that is not what this shim does.

You can also prove origin with:

```python
inspect.getmodule(shim.init_db).__name__  # expected: "reasons.api"
```

### Caveats

- The shim is a **snapshot at import time**. If `reasons.api` later adds a new public name after `reasons_lib.api` has already been imported, the shim will not dynamically see it unless the module is reloaded. There is no observed `__getattr__` proxy.
- Star-import behavior depends on `reasons.api.__all__` if it exists. The first 200 lines of `reasons/api.py` do not show an `__all__`, but the file is 6,702 lines, so the full file should be checked at runtime with `getattr(reasons.api, "__all__", None)`.
- `tests/test_api.py` imports `from reasons import api` at line 7 and tests the canonical module, not `reasons_lib.api`. So the tests do not prove shim parity.
- The package-level shim `reasons_lib/__init__.py:2` does `from reasons import *`, which is separate from `reasons_lib.api`. `dir(reasons_lib)` and `dir(reasons_lib.api)` answer different questions.

## Topics to Explore

- [file] `reasons/api.py` — Full canonical API; check whether it defines `__all__` after the first 200 observed lines, which changes what star import exposes.
- [function] `reasons/api.py:init_db` — Concrete example at lines 191-193 for comparing `inspect.signature(reasons_lib.api.init_db)` against the canonical function.
- [file] `reasons_lib/__init__.py` — Package-level compatibility shim separate from the `reasons_lib.api` module shim.
- [general] `shim-parity-audit` — Script that compares public names and signatures between `reasons_lib.api` and `reasons.api`.
- [file] `tests/test_api.py` — Existing tests target `reasons.api`; look for missing shim-specific coverage.

## Beliefs

- `reasons-lib-api-shim-is-star-import` — `reasons_lib/api.py:2` re-exports `reasons.api` via `from reasons.api import *`.
- `star-import-exposes-only-public-names` — Unless canonical `__all__` says otherwise, underscore-prefixed helpers such as `_with_network` remain only on `reasons.api`.
- `shim-functions-are-canonical-objects` — `reasons_lib.api.init_db is reasons.api.init_db` should be true, so `inspect.signature` matches the canonical signature.
- `canonical-public-imports-leak-into-shim` — Public imports in `reasons/api.py:10-26` can appear in `dir(reasons_lib.api)` when no `__all__` exists.
- `reasons-lib-package-shim-is-independent` — `reasons_lib/__init__.py:2` re-exports `reasons` package names, not the `reasons.api` module namespace.
