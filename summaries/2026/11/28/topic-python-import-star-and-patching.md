---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Understand import-time binding versus dynamic module forwarding.

## Import-time binding versus dynamic module forwarding

The codebase uses **import-time binding**, not **dynamic module forwarding**.

### What happens in `reasons_lib`

`reasons_lib/__init__.py` is only three lines:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

At the moment `reasons_lib` is imported, Python evaluates `from reasons import *` and copies the imported names into the `reasons_lib` module namespace. After that, `reasons_lib` is an ordinary, distinct module object. It is not a proxy to `reasons`.

So this is effectively:

```python
# conceptual expansion
import reasons
Justification = reasons.Justification
Node = reasons.Node
Nogood = reasons.Nogood
dataclass = reasons.dataclass
field = reasons.field
# ... other public names
```

Consequences:

- If `reasons` later gains a new public name, `reasons_lib.new_name` will not see it unless `reasons_lib` is reloaded.
- If `reasons.Justification` is rebound later, `reasons_lib.Justification` still points to the original object.
- Mutating an imported object is still shared, because it is the same object reference.
- Since `reasons/__init__.py` is fully shown and does not define `__all__`, the star import also exports imported public names such as `dataclass` and `field` from `reasons/__init__.py:3`. That is a namespace-leak consequence of static star imports.

`reasons_lib/api.py` does the same thing for the API module:

```python
"""Backwards-compatibility shim — use ``from reasons.api`` instead."""
from reasons.api import *  # noqa: F401,F403
```

Here `reasons_lib/api.py:3` snapshots public names from `reasons.api` at import time. The underlying function objects are shared, so calling `reasons_lib.api.some_function()` still executes the function defined in `reasons.api`, and the function’s `__globals__` still point to `reasons.api`’s module globals, including module-level state like `_network_cache` around `reasons/api.py:33`. But reassigning names or adding new public names in `reasons.api` after import will not be reflected in `reasons_lib.api` without reload.

### Why this is not dynamic forwarding

True dynamic module forwarding would look like one of these:

```python
# PEP 562 style
import reasons as _reasons

def __getattr__(name):
    return getattr(_reasons, name)
```

or:

```python
# module alias style
import sys
import reasons
sys.modules[__name__] = reasons
```

Those patterns delegate attribute lookup at access time, so future changes and lazy imports are visible through the shim.

The observations show no such mechanism:

- `find_module_forwarding_mechanisms` found only `importlib.metadata.version` usage at `reasons/metadata.py:17` and `reasons/cli.py:13`.
- Those are version lookups, not module-forwarding mechanisms.
- There is no `__getattr__`, `__dir__`, `sys.modules` assignment, or `ModuleType` forwarding in `reasons_lib`.
- `reasons_lib` is therefore a static compatibility snapshot, not a dynamic proxy.

### Import-time binding also appears inside `reasons.api`

`reasons/api.py` imports package objects directly:

```python
from . import Justification
from . import pubsub
from .metadata import build_meta
from .network import Network
from .storage import PROPOSALS_SCHEMA, Storage
```

See `reasons/api.py:22` through `reasons/api.py:26`. That is also import-time binding inside `reasons.api`: `reasons.api.Justification` is bound when `reasons.api` is imported. If code later monkeypatches `reasons.Justification`, `reasons.api.Justification` will not automatically change unless `reasons.api` is reloaded.

### Limit of the observations

The observations are enough to establish that `reasons_lib` uses static star-import shims and no dynamic forwarding. They do not show the full `reasons/api.py` file, so the exact public surface of `from reasons.api import *` cannot be fully enumerated here. If `reasons.api` defines `__all__` later in its 6,316 lines, that would constrain the star import. The returned first 120 lines do not show an `__all__`, but the full file was not inspected.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Confirms the package-level shim uses import-time star import rather than `__getattr__` or `sys.modules` forwarding.
- [file] `reasons_lib/api.py` — Shows the API-level shim and what names it snapshots from `reasons.api`.
- [file] `reasons/__init__.py` — Full file reveals no `__all__`, so `from reasons import *` also exports imported names such as `dataclass` and `field`.
- [file] `reasons/api.py` — Inspect the full module for `__all__`, public functions, and module-level state such as `_network_cache`.
- [general] `module-getattr-forwarding` — Compare with PEP 562 `__getattr__` or `sys.modules` aliasing to see what true dynamic forwarding would require.

## Beliefs

- `reasons-lib-init-uses-import-time-star-import` — `reasons_lib/__init__.py:3` binds public names from `reasons` at import time via `from reasons import *`.
- `reasons-lib-api-uses-import-time-star-import` — `reasons_lib/api.py:3` binds public names from `reasons.api` at import time via `from reasons.api import *`.
- `dynamic-module-forwarding-absent-from-reasons-lib` — No `__getattr__`, `__dir__`, `sys.modules`, or `ModuleType` forwarding appears in `reasons_lib`; the only forwarding-pattern search matches are `importlib.metadata.version` calls at `reasons/metadata.py:17` and `reasons/cli.py:13`.
- `reasons-init-star-export-includes-dataclass-and-field` — Because `reasons/__init__.py` has no `__all__`, `from reasons import *` also copies imported names `dataclass` and `field` into `reasons_lib`.
- `reasons-api-binds-justification-at-import-time` — `reasons/api.py:22` imports `Justification` into its module globals at import time, so later rebinding `reasons.Justification` would not change `reasons.api.Justification` without reload.
