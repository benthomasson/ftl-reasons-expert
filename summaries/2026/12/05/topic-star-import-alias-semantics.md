---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Understand why `from X import *` creates copied bindings rather than live aliases.

# Why `from X import *` creates copied bindings, not live aliases

`from X import *` is executed once, at import time. It does not create a live reference such as “whenever I ask for `name`, go look at `X.name`.” Instead, it copies the current name-to-object bindings from `X` into the importing module’s namespace.

Conceptually, it behaves like this:

```python
# from reasons.api import *
for name in public_names(reasons.api):
    globals()[name] = getattr(reasons.api, name)
```

So after import:

- `reasons_lib.api.SomeName` and `reasons.api.SomeName` may initially point to the same object.
- But they are separate namespace entries.
- Rebinding `reasons.api.SomeName` later does **not** update `reasons_lib.api.SomeName`.
- Mutating a shared mutable object in place **is** visible through both names.
- Adding a new public name to `reasons.api` later does **not** add it to `reasons_lib.api`.

## What this codebase is doing

The `reasons_lib` package is a compatibility shim. For example:

- `reasons_lib/__init__.py:2`  
  ```python
  from reasons import *  # noqa: F401,F403
  ```
- `reasons_lib/api.py:2`  
  ```python
  from reasons.api import *  # noqa: F401,F403
  ```
- `reasons_lib/ask.py:2`  
  ```python
  from reasons.ask import *  # noqa: F401,F403
  ```

The star-import search found 33 such matches, all using `from reasons... import *` on line 2 of `reasons_lib/*.py`.

There is also no `__all__` anywhere in the observed codebase: `find_all_exports` returned zero matches. That matters because without `__all__`, `import *` copies every top-level name that does not start with `_`.

For example, `reasons/__init__.py` defines:

- `Justification`
- `Node`
- `Nogood`

and also imports:

```python
from dataclasses import dataclass, field
```

Because there is no `__all__`, `from reasons import *` in `reasons_lib/__init__.py:2` copies not only the intended classes but also `dataclass` and `field`, since those names do not begin with an underscore.

Similarly, `reasons/api.py` imports many top-level names such as `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `Path`, `Storage`, `Network`, and defines `DEFAULT_DB`. Since there is no `__all__`, `from reasons.api import *` in `reasons_lib/api.py:2` copies all those public names into `reasons_lib.api` at import time.

## Why it is not a live alias

A live alias would require something like attribute forwarding:

```python
# reasons_lib/api.py
import reasons.api as _api

def __getattr__(name):
    return getattr(_api, name)
```

That is not what the code does. Instead, after this import:

```python
from reasons.api import *
```

the shim module contains its own copied binding:

```python
# approximately what happens inside reasons_lib/api.py
DEFAULT_DB = reasons.api.DEFAULT_DB
init_db = reasons.api.init_db
Storage = reasons.api.Storage
# ...
```

So this does not propagate:

```python
import reasons.api
import reasons_lib.api

reasons.api.DEFAULT_DB = "new.db"

print(reasons_lib.api.DEFAULT_DB)
# still "reasons.db"
```

And this does not propagate either:

```python
reasons.api.init_db = replacement_function

print(reasons_lib.api.init_db is replacement_function)
# False; the shim still has the old init_db object
```

But this does propagate because the object is shared and mutated in place:

```python
import reasons.api
import reasons_lib.api

reasons.api.some_public_list.append("x")

print("x" in reasons_lib.api.some_public_list)
# True, because both names point at the same list object
```

Also note that if `reasons_lib.api.init_db` and `reasons.api.init_db` are initially the same function object, the function’s own `__globals__` still points to the `reasons.api` module namespace, not to `reasons_lib.api`. So the function executes in the context of `reasons.api`, while the name `reasons_lib.api.init_db` is just another binding to the same function object.

## Practical consequence for this codebase

`reasons_lib` is a snapshot-style compatibility facade, not a live proxy to `reasons`.

- Adding a new public symbol to `reasons/__init__.py` or `reasons/api.py` will not automatically appear on an already-imported `reasons_lib` module.
- Rebinding or monkeypatching names in `reasons` will not update the corresponding names in `reasons_lib`.
- The shim works for normal static imports because the copied names usually point to the same classes/functions as the original modules.
- The shim is fragile if the codebase expects dynamic live forwarding.
- The `find_reasons_lib_references` search returned zero matches, which suggests `reasons_lib` is intended for external backwards compatibility rather than internal use.

If the goal were live aliasing, the shim should use module-level `__getattr__` delegation or replace the shim module in `sys.modules` with the target module.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The top-level compatibility shim; line 2 shows the star import that copies `reasons` public names.
- [function] `reasons/api.py:init_db` — A public API function copied into `reasons_lib/api.py` at import time; useful for testing rebinding behavior.
- [file] `reasons/__init__.py` — Defines `Justification`, `Node`, and `Nogood`; lacks `__all__`, so star import also copies imported names such as `dataclass` and `field`.
- [general] `module-getattr-live-shim` — How to implement live forwarding with module-level `__getattr__` or `sys.modules` replacement.
- [general] `python-import-semantics` — Review Python’s `import *`, `__all__`, and module namespace assignment rules.

## Beliefs

- `reasons-lib-is-star-import-shim` — All 33 `reasons_lib/*.py` matches use `from reasons... import *` on line 2 to re-export names.
- `reasons-package-has-no-all` — The repository search for `__all__` returned zero matches, so star imports are governed by default public-name rules.
- `star-import-copies-name-bindings` — `reasons_lib.api.DEFAULT_DB` is bound to the object from `reasons.api.DEFAULT_DB` at import time; later rebinding `reasons.api.DEFAULT_DB` does not update the shim binding.
- `star-import-shares-mutable-objects` — If a copied name points to a mutable object, in-place mutation through either module is visible to both because the object is shared.
- `reasons-lib-has-no-internal-references` — The observed codebase contains zero references to `reasons_lib`, indicating the shim is for external backwards compatibility.
