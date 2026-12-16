---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Compare `dir(reasons_lib.api)` with `reasons.api.__all__` to enumerate public vs leaked names.

## How the comparison works

`reasons_lib/api.py` is a thin compatibility/shim module. Its first line is:

```python
from reasons.api import *  # noqa: F401,F403
```

See `reasons_lib/api.py:1`. The file is only 3 lines and does not define its own `__all__`, aliases, wrappers, or extra imports in the observed content.

That means `reasons_lib.api` is a separate module object whose namespace is populated by Python’s star-import rules from `reasons.api`. The real implementation lives in `reasons/api.py` (6702 lines), which defines public functions like `init_db`, `ensure_namespace`, `list_namespaces`, `add_node`, `add_justification`, `retract_node`, etc., plus constants like `DEFAULT_DB` and `SOURCE_TYPES`, and imports many dependencies such as `json`, `logging`, `Path`, `Storage`, and `Network`.

The comparison you want is:

```python
import reasons.api as source
import reasons_lib.api as shim

declared = set(source.__all__)
exposed  = set(dir(shim))
noise    = {n for n in exposed if n.startswith("__") and n.endswith("__")}

public = sorted(declared & exposed)
leaked = sorted(exposed - declared - noise)
missing = sorted(declared - exposed)
```

Interpretation:

- **Public names**: names listed in `reasons.api.__all__`.
- **Exposed names**: names actually present in `dir(reasons_lib.api)`.
- **Leaked names**: non-module-dunder names present in `dir(reasons_lib.api)` but absent from `reasons.api.__all__`.
- **Missing names**: names declared in `reasons.api.__all__` but not present in `reasons_lib.api`; this should be empty if the star import succeeded.
- **Noise**: normal module attributes like `__name__`, `__doc__`, `__file__`, `__package__`, `__loader__`, `__spec__`, etc. These are not API leaks.

## What happens with and without `reasons.api.__all__`

### If `reasons.api.__all__` exists

Then `from reasons.api import *` imports exactly the names in `__all__`. Because `reasons_lib/api.py` has no additional exports in the observed content, `dir(reasons_lib.api)` should contain:

- every name in `reasons.api.__all__`,
- plus normal module dunders.

So the expected leak set is empty, apart from module machinery. This is the healthy case: the source module declares a public boundary, and the shim respects it.

However, note that `reasons_lib.api` does **not** define its own `__all__`. The star import copies bindings, but it does not normally copy the source module’s `__all__` attribute. So `reasons_lib.api.__all__` will likely be absent even if `reasons.api.__all__` exists. That matters if downstream code does `from reasons_lib.api import *`, because `reasons_lib.api` will fall back to “all non-underscore names” rather than forwarding the source `__all__`.

### If `reasons.api.__all__` does not exist

Then `from reasons.api import *` falls back to Python’s default star-import rule: import every name in `reasons.api` that does not start with `_`.

In that case, `dir(reasons_lib.api)` will include not just the intended API functions and constants, but also imported dependencies and module-level implementation details. Based on the top of `reasons/api.py`, candidates include:

- `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`
- `Callable`, `datetime`, `timezone`, `combinations`, `Path`
- `Justification`, `pubsub`, `build_meta`, `Network`
- `PROPOSALS_SCHEMA`, `Storage`
- `DEFAULT_DB`
- `logger`
- `SOURCE_TYPES`
- public functions such as `clear_network_cache`, `init_db`, `ensure_namespace`, `list_namespaces`, `add_node`, `add_justification`, `retract_node`, and more later in the file.

Those are the “leaked” names: they are reachable through `reasons_lib.api` because `reasons.api` did not declare a public boundary. Private names such as `_network_cache`, `_with_network`, `_pg_dispatch`, and `_fts_search` are not copied by star import unless explicitly listed in `__all__`; tests import `_fts_search` directly from `reasons.api`, not through the shim.

## Important caveat from the observations

The actual content or absence of `reasons.api.__all__` is **not visible** in the provided observations. Only the first 500 lines of the 6702-line `reasons/api.py` were returned, and `__all__` may appear later or may not exist at all.

So the exact public and leaked name lists cannot be finalized from the current evidence. You need to inspect `reasons/api.py` for `__all__` or run the comparison above at runtime.

A practical diagnostic is:

```python
import reasons.api

if not hasattr(reasons.api, "__all__"):
    print("No declared public boundary: star import will leak all non-underscore names")
else:
    print("Declared public names:", sorted(reasons.api.__all__))
```

Also note the related shim at `reasons_lib/__init__.py:1`:

```python
from reasons import *  # noqa: F401,F403
```

and `reasons/__init__.py` imports `dataclass` and `field` at the top and defines `Justification`, `Node`, and `Nogood`, with no `__all__` visible in the returned 58/59 lines. That is the same pattern at the package level: star import without an explicit export list can leak module-level imports such as `dataclass` and `field`.

## Topics to Explore

- [file] `reasons/api.py` — Search for `__all__` or confirm its absence; this determines whether `reasons_lib.api` has a real public boundary.
- [file] `reasons_lib/api.py` — Confirm the shim has no own `__all__` and contains only the star import.
- [general] `star-import-semantics` — Understand how `from module import *` uses `__all__`, why `__all__` is not automatically copied, and why underscore names are excluded.
- [function] `reasons/api.py:init_db` — Check that `reasons_lib.api.init_db` is the same function object as `reasons.api.init_db`, with `__module__ == "reasons.api"`.
- [file] `reasons/__init__.py` — Explore the analogous package-level star-import leak of `dataclass` and `field` through `reasons_lib/__init__.py`.

## Beliefs

- `reasons-lib-api-is-star-import-shim` — `reasons_lib/api.py` line 1 re-exports `reasons.api` using `from reasons.api import *`.
- `reasons-api-all-controls-shim-exposure` — If `reasons.api.__all__` exists, it determines which non-module names are copied into `reasons_lib.api`; otherwise every non-underscore name in `reasons.api` is copied.
- `star-import-does-not-copy-all` — `from reasons.api import *` copies bindings into `reasons_lib.api` but does not automatically copy the source module’s `__all__` attribute.
- `reasons-api-imports-leak-without-all` — Without `reasons.api.__all__`, imported names such as `json`, `logging`, `Path`, `Storage`, `logger`, `DEFAULT_DB`, and `SOURCE_TYPES` become available from `reasons_lib.api`.
- `private-names-excluded-by-star-import` — Names such as `_with_network` and `_fts_search` are not copied by star import unless explicitly listed in `reasons.api.__all__`.
