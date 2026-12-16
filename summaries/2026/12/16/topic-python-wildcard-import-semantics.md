---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Explore how `__all__`, module dicts, and package submodule attributes affect `from module import *`.

## How `from module import *` works

`from module import *` is a runtime operation over the source module’s namespace, i.e. its `module.__dict__`.

- If the source module defines `__all__`, Python imports exactly the names listed in `__all__`.
- If there is no `__all__`, Python imports every name in the module’s `__dict__` whose name does **not** start with `_`.
- This means helper names imported at module top level can leak through star imports. For example, `from dataclasses import dataclass, field` makes `dataclass` and `field` public module attributes unless they are hidden by `__all__`.
- Star imports copy references into the importing module’s namespace at import time. Later attribute changes on the source module do not retroactively update the importer.
- For packages, submodules are not automatically discovered by `from package import *` when `__all__` is absent. A submodule only appears if it has already been imported and bound as an attribute on the package, or if it is explicitly listed in `__all__`. If `__all__` lists a submodule, the import machinery may import it to satisfy the star import.

## What the observations show

The search results report no `__all__` definitions anywhere in the observed codebase:

- `find_all_definitions` found `__all__` 0 times.
- `find_dynamic_module_attributes` found no `__getattr__`, `__dir__`, `sys.modules`, `globals().update`, or `__dict__` manipulation.
- `find_star_import_tests` found no tests involving `__all__` or `import *`.

Therefore, in the observed code, star-import behavior is determined by ordinary module dictionaries, not explicit export lists or dynamic module attributes.

### `reasons/__init__.py`

`reasons/__init__.py` defines no `__all__`. It contains:

- `from dataclasses import dataclass, field` at `reasons/__init__.py:3`
- `class Justification` at `reasons/__init__.py:7`
- `class Node` at `reasons/__init__.py:27`
- `class Nogood` at `reasons/__init__.py:53`

Because there is no `__all__`, `from reasons import *` imports every public name in `reasons.__dict__`. Based on the observed file, that includes at least:

- `Justification`
- `Node`
- `Nogood`
- `dataclass`
- `field`

So the helper imports `dataclass` and `field` are unintentionally re-exported by `from reasons import *`.

### `reasons_lib/__init__.py`

`reasons_lib/__init__.py` is a compatibility shim. At `reasons_lib/__init__.py:2` it executes:

```python
from reasons import *  # noqa: F401,F403
```

This binds the public names from `reasons` into `reasons_lib`. Since `reasons_lib` also defines no `__all__`, `from reasons_lib import *` would likewise export its public module-dict names, including the leaked `dataclass` and `field` names.

There is no evidence in `reasons_lib/__init__.py` that it imports any of its own submodules or creates package submodule attributes.

### Search inconsistency

`find_star_imports` reports `total_count: 0`, but `reasons_lib/__init__.py:2` clearly contains `from reasons import *`. That means the global star-import search result is incomplete or its scope/pattern is not capturing this case. The direct file read is more reliable here.

## What is missing

The observations are sufficient to explain the mechanics and to infer the likely behavior of `reasons` and `reasons_lib`, but not sufficient to fully map package submodule effects. Missing information includes:

- The full package tree under `reasons/` and `reasons_lib/`.
- Whether any other module imports a `reasons` submodule before `reasons_lib` is imported.
- Runtime confirmation of `dir(reasons)` and `dir(reasons_lib)`.
- Tests that exercise `from reasons import *` or `from reasons_lib import *`.

## Topics to Explore

- [file] `reasons/__init__.py` — Confirms there is no `__all__` and shows `dataclass`/`field` are public module-dict entries that leak through star import.
- [file] `reasons_lib/__init__.py` — Contains the only observed star import and re-exports `reasons` public names at line 2.
- [general] `package-submodule-layout` — Need the full list of submodules under `reasons/` and whether any are imported before the star import runs.
- [general] `runtime-star-import-introspection` — Inspect `dir(reasons)` and `dir(reasons_lib)` to verify exactly which names are exported.
- [general] `star-import-test-coverage` — Add or locate tests that assert the intended public API of `reasons` and `reasons_lib`.

## Beliefs

- `no-explicit-all-defined` — No `__all__` is present in the observed codebase, so star imports fall back to public module-dict names.
- `reasons-lib-star-reimports-reasons-public-names` — `reasons_lib/__init__.py:2` executes `from reasons import *`, binding `reasons` public names into `reasons_lib`.
- `reasons-init-leaks-dataclass-and-field` — Because `reasons/__init__.py:3` imports `dataclass` and `field` without underscore and without `__all__`, those names are included in `from reasons import *`.
- `reasons-lib-has-no-export-filter` — `reasons_lib` defines no `__all__`, so `from reasons_lib import *` exports its public module-dict names, including leaked helper names.
- `no-dynamic-module-attrs-observed` — The search found no `__getattr__`, `__dir__`, `sys.modules`, `globals().update`, or `__dict__` manipulation in the observed code.
