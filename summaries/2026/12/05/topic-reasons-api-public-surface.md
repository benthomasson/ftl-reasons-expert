---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Design an explicit `__all__` in `reasons/api.py` that advertises only `init_db`, `add_node`, `add_justification`, `retract_node`, `assert_node`, `propagate`, `get_status`, `get_stats`, `show_node`, `what_if_*`, `clear_network_cache`, `ensure_namespace`, `list_namespaces`.

## Explanation

`reasons/api.py` is a large public API module (6,318 lines) whose docstring says it provides standalone functions returning JSON-serializable dicts. The observations show there is currently **no `__all__`** in the module (`find_existing_all.total_count == 0`).

That matters because `reasons_lib/api.py` is a thin re-export shim:

```python
from reasons.api import *  # noqa: F401,F403
```

Without `__all__`, Python star-imports every non-underscore name from `reasons/api.py`. That leaks imported names such as `Storage`, `Network`, `Justification`, `pubsub`, `build_meta`, `PROPOSALS_SCHEMA`, plus constants like `DEFAULT_DB` and `SOURCE_TYPES`, and every public function, including ones the desired surface explicitly excludes, e.g. `explain_node`, `add_nogood`, `get_belief_set`, `get_log`, `export_network`, and `list_nodes`, all of which appear in `tests/test_api.py`.

An explicit `__all__` should define the advertised public contract only. It should include the requested names and exclude internal helpers like `_with_network`, `_network_cache`, `_pg_dispatch`, `_is_visible`, `_get_node_tags`, `_filter_by_tags`, and `_resolve_namespace`, as well as imported implementation types.

The first 500 lines of `reasons/api.py` show `clear_network_cache`, `init_db`, `ensure_namespace`, `list_namespaces`, `add_node`, `add_justification`, and `retract_node`. `tests/test_api.py` exercises `assert_node`, `propagate`, `get_status`, and `show_node`. The observations do **not** show the exact `what_if_*` function names or a `get_stats` definition, so verify those with a direct search before freezing a static list.

Python does not support wildcard patterns in `__all__`. `"what_if_*"` is not valid. Use either explicit enumeration or dynamic collection of actual `what_if_` names.

Recommended placement: at the bottom of `reasons/api.py`, after all public functions are defined.

```python
# reasons/api.py

__all__ = [
    "init_db",
    "add_node",
    "add_justification",
    "retract_node",
    "assert_node",
    "propagate",
    "get_status",
    "get_stats",
    "show_node",
    "clear_network_cache",
    "ensure_namespace",
    "list_namespaces",
]

# Python does not support "what_if_*" in __all__.
# Either enumerate the concrete names above, or collect them dynamically here.
__all__ += sorted(
    name
    for name, value in globals().items()
    if name.startswith("what_if_") and callable(value)
)
```

If strict explicitness is preferred over dynamic discovery, replace the dynamic block with the actual function names:

```python
__all__ = [
    "init_db",
    "add_node",
    "add_justification",
    "retract_node",
    "assert_node",
    "propagate",
    "get_status",
    "get_stats",
    "show_node",
    "what_if_retract_node",
    "what_if_assert_node",
    # ...all actual what_if_* names...
    "clear_network_cache",
    "ensure_namespace",
    "list_namespaces",
]
```

Important contract notes:

- `__all__` affects `from reasons.api import *`; it does **not** prevent explicit access like `from reasons import api; api.explain_node(...)`. Tests use `from reasons import api`, so they continue to access non-advertised functions normally.
- `__all__` must contain valid names. If `get_stats` or any `what_if_*` entry does not exist, `from reasons.api import *` can fail with `AttributeError`.
- The `find_public_defs` observation returned `0` matches even though the excerpt clearly shows `def init_db`, `def add_node`, etc. That result appears unreliable; confirm exact symbols with `grep -n '^def what_if_' reasons/api.py` and `grep -n '^def get_stats' reasons/api.py`.
- The observations do not include line numbers for the later function definitions, so line-number references beyond the first 500-line excerpt are unavailable.

## Topics to Explore

- [file] `reasons/api.py` — Inspect the full file, especially the bottom and all `what_if_*` definitions, before choosing static vs dynamic `__all__`.
- [function] `reasons/api.py:init_db` — Representative public API function and a good example of the module’s dict-returning contract.
- [file] `reasons_lib/api.py` — Star-import shim whose public surface is directly controlled by `reasons.api.__all__`.
- [general] `what-if-api-surface` — Enumerate actual `what_if_*` function names and decide whether to maintain them explicitly or auto-discover them.
- [file] `tests/test_api.py` — Shows which APIs are exercised and which public functions should remain accessible but not advertised.

## Beliefs

- `reasons-api-has-no-all` — `reasons/api.py` currently has no `__all__` definition, according to the `find_existing_all` result.
- `reasons-lib-api-requires-reasons-api-all` — `reasons_lib/api.py` uses `from reasons.api import *`, so `reasons.api.__all__` determines which names the shim exports by star import.
- `explicit-all-prevents-import-leakage` — Without `__all__`, star import exposes imported names such as `Storage`, `Network`, and `Justification` along with all public functions.
- `all-does-not-restrict-explicit-imports` — Tests and callers using `from reasons import api` can still access non-advertised functions like `explain_node` and `list_nodes`.
- `what-if-wildcards-are-not-valid-in-all` — Python `__all__` entries must be concrete names; `what_if_*` must be enumerated or generated dynamically.
