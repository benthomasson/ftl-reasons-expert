---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Why `from X import *` breaks `patch("shim.name")`; essential to interpret the test-patch column correctly

## Short answer

`from reasons.api import *` does **not** make `reasons_lib.api` a live proxy for `reasons.api`. It eagerly copies the current public names from `reasons.api` into `reasons_lib.api.__dict__`.

So `patch("reasons_lib.api.name")` only rebinds `reasons_lib.api.name`. It does **not** rebind `reasons.api.name`, and it does not update any module that already did `from reasons.api import name` or `from reasons_lib.api import name`.

That is why the test-patch column must be read as **“which module attribute lookup is being replaced”**, not as **“which implementation module is being tested.”**

## What the shim files do

The shim files are minimal re-export modules:

- `reasons_lib/api.py:1` says it is a backwards-compatibility shim.
- `reasons_lib/api.py:2` is:

```python
from reasons.api import *  # noqa: F401,F403
```

The same pattern appears in 33 shim files, including:

- `reasons_lib/__init__.py:2` → `from reasons import *`
- `reasons_lib/llm.py:2` → `from reasons.llm import *`
- `reasons_lib/cli.py:2` → `from reasons.cli import *`

These files do not define wrapper functions. They are namespace copies.

## Why `patch("shim.name")` breaks

`unittest.mock.patch("some.module.name")` imports `some.module` and then does the equivalent of:

```python
setattr(some_module, "name", mock_object)
```

It does not chase aliases or re-export chains.

So if a shim contains:

```python
from reasons.api import *
```

then `reasons_lib.api.name` is just a copied binding. Patching it changes only the shim:

```python
patch("reasons_lib.api.name")  # changes reasons_lib.api.name only
```

It does not change:

```python
reasons.api.name
```

and it does not change any local binding created by:

```python
from reasons.api import name
from reasons_lib.api import name
```

This is the classic “patch where it is used, not where it is defined” rule, made worse by star-import shims because there are now multiple modules holding references to the same original objects.

### Example

Suppose `reasons/api.py` has:

```python
def helper():
    ...

def run():
    return helper()
```

And the shim has:

```python
# reasons_lib/api.py
from reasons.api import *
```

Then this patch is usually wrong:

```python
patch("reasons_lib.api.helper")
```

Why? Because `run()` is the same function object as `reasons.api.run`, and its `__globals__` still point at the `reasons.api` module. When `run()` calls `helper()`, it looks up `helper` in `reasons.api`, not in `reasons_lib.api`.

The effective patch would be:

```python
patch("reasons.api.helper")
```

But if the code under test imported the function directly:

```python
from reasons.api import run
```

then the patch must target the module where `run` was imported, not necessarily `reasons.api` itself.

## Interpreting the test-patch column correctly

A row like:

```text
patch("reasons_lib.api.helper")
```

means:

> Replace the `helper` attribute in the `reasons_lib.api` module object.

It does **not** mean:

> Replace the implementation used by `reasons.api` or by all callers of `reasons.api.helper`.

Therefore:

- If the code under test calls `reasons.api.helper()`, patching `reasons_lib.api.helper` is inert.
- If the code under test calls `reasons_lib.api.helper()` via dynamic attribute lookup, patching `reasons_lib.api.helper` can work.
- If the code under test did `from reasons_lib.api import helper` before the patch, even patching `reasons_lib.api.helper` may not affect the already-bound local `helper`.
- If a shim attribute is patched but the production call path never looks it up on the shim module, the test may pass or fail for the wrong reason.

Also, because `reasons/__init__.py` has no visible `__all__` in the provided content, `from reasons import *` copies all public names from `reasons`, including imported names such as `dataclass` and `field`. That is namespace pollution, but the main patch problem is still eager copying of bindings.

## What the observations do not show

The provided searches do **not** contain the actual test-patch column or any literal `patch(...shim...)` call:

- `locate_patch_calls_on_shim.total_count` is `0`.
- `find_test_patch_column.total_count` is `0`.
- The provided `.forge/report.json` is a `diary-update` pipeline report and has no test-patch column.

So the specific failing test cannot be identified from these observations alone. What is clear is the architectural issue: the `reasons_lib` package is a star-import shim, and patching a shim name only patches the shim’s copied binding.

## Topics to Explore

- [file] `reasons_lib/api.py` — Minimal shim example: docstring plus `from reasons.api import *`, showing there are no wrapper functions.
- [file] `reasons/__init__.py` — Real package initialization; the provided content has no visible `__all__`, so star-import contents include all public names.
- [general] `test-patch-report-column` — The actual patch column is missing from the observations; inspect it to confirm which module each test patches.
- [general] `unittest.mock-patch-where-used` — Core patch rule: patch the module whose attribute is looked up at call time, not the module that originally defined the object.
- [general] `star-import-alias-semantics` — Understand why `from X import *` creates copied bindings rather than live aliases.

## Beliefs

- `reasons-lib-is-star-import-shim` — All 33 `reasons_lib/*.py` shim files use a line-2 `from reasons... import *` re-export.
- `star-import-copies-bindings` — `from reasons.api import *` binds names in `reasons_lib.api` at import time; later rebinding `reasons.api.name` does not update `reasons_lib.api.name`.
- `patch-shim-name-only-changes-shim` — `patch("reasons_lib.api.name")` performs `setattr` on `reasons_lib.api`, not on `reasons.api`.
- `copied-functions-keep-source-globals` — Functions re-exported into `reasons_lib` retain their original `reasons.*` module globals, so internal lookups use the source module.
- `reasons-init-lacks-visible-all` — The returned `reasons/__init__.py` content contains no `__all__`, so `from reasons import *` copies all public names, including imported names like `dataclass` and `field`.
