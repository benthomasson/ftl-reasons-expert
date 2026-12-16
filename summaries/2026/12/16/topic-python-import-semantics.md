---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Review Python’s `import *`, `__all__`, and module namespace assignment rules.

## How `import *`, `__all__`, and namespace assignment work here

Python’s `from module import *` copies names into the current module’s global namespace at import time. The names copied are determined by:

1. If `module.__all__` exists, only the names listed there are exported by `*`.
2. If `__all__` does not exist, every name in the module namespace that does **not** start with `_` is exported by `*`.
3. `__all__` does **not** affect explicit imports like `from module import Name`; it only filters `from module import *`.
4. For packages, `from package import *` without `__all__` does **not** automatically import every submodule. It only uses whatever names are already present in the package namespace at that moment.

The observations show:

- `all_declarations.total_count` is `0`: no `__all__` is declared anywhere in the observed code.
- There are `33` star imports, mostly in `reasons_lib/*.py`.
- `reasons/__init__.py:2` imports `dataclass` and `field` from `dataclasses`.
- `reasons/__init__.py` defines public names `Justification`, `Node`, and `Nogood`.
- `reasons_lib/__init__.py:2` does `from reasons import *`.
- `reasons_lib/api.py:2` does `from reasons.api import *`, and similar shims exist for many other modules.
- `reasons/mcp_server.py:23` explicitly does `from reasons import api`.

### What `from reasons import *` exports

Because `reasons/__init__.py` has no `__all__`, `from reasons import *` exports all public names in the `reasons` package namespace. From the observed `reasons/__init__.py`, that includes:

- `dataclass`
- `field`
- `Justification`
- `Node`
- `Nogood`

The `dataclass` and `field` names leak into the star-export surface because they are imported without an underscore prefix and `__all__` is absent. They are implementation imports, not part of the apparent data-model API.

If `reasons.api` or another submodule has already been loaded into the `reasons` package namespace before `from reasons import *` runs, that submodule name may also be exported by `*`. That makes the star-export surface dependent on import order, which is exactly what `__all__` is meant to prevent.

### What `reasons_lib` is doing

`reasons_lib/__init__.py:2`:

```python
from reasons import *  # noqa: F401,F403
```

This is a compatibility shim. It copies the public names of `reasons` into `reasons_lib` at import time. Since `reasons` has no `__all__`, `reasons_lib` inherits the same implicit export set: likely `dataclass`, `field`, `Justification`, `Node`, and `Nogood`, plus any `reasons` submodules already loaded before the star import executes.

The individual shim files follow the same pattern. For example, `reasons_lib/api.py:2` does:

```python
from reasons.api import *  # noqa: F401,F403
```

That copies every public name from `reasons.api` into `reasons_lib.api`. Because `__all__` is absent, this includes any helper imports in `reasons.api` that do not start with `_`. For example, if `reasons/api.py` had `import os`, then `os` would also become a public name in `reasons_lib.api`. The `# noqa: F401,F403` comments suppress lint warnings, but they do not define an API boundary.

### Package submodule behavior

Without `__all__`, `from reasons import *` does not automatically import `reasons.api`, `reasons.ask`, `reasons.cli`, etc. Those submodules are only included if they were already loaded into the package namespace.

Explicit submodule imports still work normally. For example, `reasons/mcp_server.py:23`:

```python
from reasons import api
```

binds the `api` module in `mcp_server`’s namespace and also sets `reasons.api` as an attribute of the package. Similarly, the observed `reasons/cli.py` import pattern appears to include a relative `api` import, which binds `api` in the CLI module.

Therefore:

- `from reasons import api` can work via normal submodule import machinery.
- `from reasons import *` may or may not include `api` depending on whether `reasons.api` was already loaded.
- `from reasons_lib import api` can work as a submodule import from the shim package even if `api` is not exported by `from reasons_lib import *`.

### Main review takeaway

The code relies on implicit Python star-import behavior everywhere. There are no `__all__` declarations, so every shim re-exports whatever public names happen to exist in its source module at import time. This makes the compatibility layer broad and import-order-sensitive. A curated `__all__` in `reasons/__init__.py` and in the shim modules would make the exported API explicit and prevent accidental leakage of names like `dataclass`, `field`, or helper imports.

## Topics to Explore

- [file] `reasons/__init__.py` — Decide which names should form the public top-level data-model API and whether `__all__` should curate them.
- [file] `reasons_lib/__init__.py` — Verify whether the compatibility shim is expected to expose only data-model names or also loaded submodules.
- [file] `reasons_lib/api.py` — Representative star-import shim; inspect whether `reasons.api` has helper imports that accidentally leak through.
- [general] `star-import-lint-policy` — Evaluate whether `# noqa: F403` suppressions should be replaced by explicit re-exports or `__all__` declarations.
- [general] `package-public-api-boundaries` — How to define stable `__all__` lists for packages with many submodules and compatibility shims.

## Beliefs

- `no-module-defines-all` — No `__all__` declaration exists in the observed codebase, so every star import uses Python’s default public-name resolution.
- `reasons-init-exports-dataclass-field` — Because `reasons/__init__.py:2` imports `dataclass` and `field` without `__all__`, `from reasons import *` exposes them alongside `Justification`, `Node`, and `Nogood`.
- `reasons-lib-init-stars-reasons` — `reasons_lib/__init__.py:2` mirrors the current public namespace of `reasons` via `from reasons import *`, rather than a curated list.
- `star-imports-do-not-auto-import-package-submodules` — Without `__all__`, `from reasons import *` does not automatically import submodules such as `reasons.api`; they must already be loaded or explicitly imported.
- `shim-modules-star-import-source-modules` — Each observed `reasons_lib/*.py` shim uses a line-2 star import to re-export public names from its corresponding `reasons.*` module.
