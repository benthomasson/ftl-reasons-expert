---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Decide whether `dataclass`/`field` leaking through `from reasons_lib import *` is acceptable; that decision drives the expected `__all__`.

## Decision: No — the leak is not acceptable

`dataclass` and `field` should **not** be part of the public surface of `reasons_lib`, and therefore should not appear through `from reasons_lib import *`.

### What is happening

`reasons/__init__.py` imports `dataclass` and `field` at module scope:

```python
from dataclasses import dataclass, field
```

This is visible in `reasons/__init__.py` around line 3. Those names are then used as implementation helpers for the public classes `Justification`, `Node`, and `Nogood`.

There is no `__all__` anywhere in the searched codebase: `find_all_definitions` returned `total_count: 0`. Under Python star-import semantics, when a module has no `__all__`, `from module import *` imports every global name that does not start with `_`. That means:

- `from reasons import *` exports `dataclass`, `field`, `Justification`, `Node`, and `Nogood`.
- `reasons_lib/__init__.py:2` does `from reasons import *`, so `reasons_lib` receives those same names.
- Because `reasons_lib/__init__.py` also has no `__all__`, `from reasons_lib import *` re-exports them again.

So `dataclass` and `field` leak through the backwards-compatibility shim by accident.

### Why it is not acceptable

`dataclass` and `field` are standard-library implementation details, not part of the reason-maintenance domain API. The public docs in the observations describe `reasons_lib` as a backwards-compatibility shim and mention `reasons_lib.api`, but do not document `dataclass` or `field` as public exports. Exposing them:

- Pollutes the star-import namespace.
- Creates accidental API surface that downstream users may start depending on.
- Makes later refactoring harder.
- Can shadow user names unexpectedly because star imports bind all public names.
- Applies more broadly than just the root shim: `find_star_imports` found 33 star-import shim modules such as `reasons_lib/api.py:2` and `reasons_lib/cli.py:2`, so the same accidental-export risk exists across the shim layer unless each re-exported module defines `__all__`.

The compatibility shim should mirror the intended public API of `reasons`, not the implementation namespace.

### Expected `__all__`

The root package should explicitly declare its public API. Given the observations, the root-level public domain objects are:

- `Justification`
- `Node`
- `Nogood`

So `reasons/__init__.py` should contain something like:

```python
__all__ = ["Justification", "Node", "Nogood"]
```

That prevents `dataclass` and `field` from being exported by `from reasons import *`.

For the shim, make the re-export explicit as well:

```python
from reasons import *
from reasons import __all__ as __all__
```

or define the same list explicitly. This makes the compatibility contract stable and prevents future accidental exports from leaking through `reasons_lib`.

If the package root is later intended to export submodules as well, those should be listed explicitly in `__all__`; they should not rely on implicit star-import behavior.

### Caveat

The `find_dataclass_field_usage` result returned `total_count: 0`, which conflicts with the actual content of `reasons/__init__.py` shown by `read_reasons_init`. The file content is authoritative here: `dataclass` and `field` are definitely imported and used. What is missing is a downstream usage search to prove whether anyone intentionally imports `dataclass` or `field` from `reasons_lib`; there is no evidence in the observations that they do.

## Topics to Explore

- [file] `reasons/__init__.py` — Verify the intended root public API and add `__all__` for `Justification`, `Node`, and `Nogood`.
- [file] `reasons_lib/__init__.py` — Confirm whether the shim should mirror `reasons.__all__` explicitly.
- [general] `star-import-semantics` — Review Python’s implicit export behavior when `__all__` is absent.
- [general] `audit-reasons-lib-shims` — Check the other `reasons_lib/*.py` shims, since `find_star_imports` found 33 star-import re-exports.
- [file] `tests/test_api.py` — See how tests import the package, especially `from reasons import api`, to distinguish submodule imports from star imports.

## Beliefs

- `reasons-imports-dataclass-field` — `reasons/__init__.py` imports `dataclass` and `field` at module scope, making them public names when `__all__` is absent.
- `reasons-lib-star-import-reexports-public-names` — `reasons_lib/__init__.py:2` star-imports `reasons`, so it inherits `reasons`’ public names, including `dataclass` and `field` if `reasons.__all__` is not defined.
- `no-all-declaration-exists` — The searched codebase contains no `__all__` declarations, so all star-import behavior is currently implicit.
- `shim-modules-use-star-imports` — All 33 discovered shim imports are `from reasons... import *`, so the accidental-export risk is systemic across `reasons_lib/*.py`.
- `root-public-domain-model-is-three-classes` — `reasons/__init__.py` defines `Justification`, `Node`, and `Nogood` as its top-level domain classes, which are the natural root exports.
