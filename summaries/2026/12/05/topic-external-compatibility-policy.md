---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Determine whether downstream users are expected to be protected from the `reasons_lib` to `reasons` rename.

## Verdict

The code shows an **intentional top-level compatibility layer**, so downstream users are expected to be protected for imports like:

```python
import reasons_lib
from reasons_lib import Node, Justification, Nogood
```

But the protection is **partial, not comprehensive**. The shim is a simple re-export of `reasons/__init__.py`; it does not appear to protect old submodule paths such as `reasons_lib.api`.

## Evidence

- `pyproject.toml:31` explicitly packages both `reasons` and `reasons_lib`:
  ```toml
  packages = ["reasons", "reasons_lib"]
  ```
  This indicates the compatibility package is intended to be shipped to users.

- `reasons_lib/__init__.py:1-2` states its purpose directly:
  ```python
  """Backwards-compatibility shim — use ``import reasons`` instead."""
  from reasons import *  # noqa: F401,F403
  ```
  That is the standard lightweight approach for preserving top-level imports.

- `reasons/__init__.py:1-59` defines the public model objects such as `Justification`, `Node`, and `Nogood`. Because `reasons_lib` does `from reasons import *`, those top-level names are re-exported into `reasons_lib`.

- `CLAUDE.md:24` and `CLAUDE.md:35` describe `reasons_lib` as a backwards-compat shim and say `reasons` is also aliased as `reasons_lib` for backwards compatibility.

- The CLI scripts in `pyproject.toml:27-28` point only to `reasons.cli:main` and `reasons.mcp_server:main`, not to `reasons_lib`. That suggests the rename is complete internally, while the old import name is retained for library consumers.

## Important caveat

The shim does **not** appear to cover old submodules. `CHANGELOG.md:136` mentions an old path:

```text
Python API layer (`reasons_lib.api`) ...
```

But the observations do not show a `reasons_lib/api.py`, an alias in `sys.modules`, or a `__getattr__` hook. Since `reasons_lib/__init__.py` only does `from reasons import *`, it cannot automatically support:

```python
import reasons_lib.api
```

unless that submodule exists elsewhere or Python is given an explicit alias. So downstream users using only top-level imports are likely protected; downstream users using old submodule paths may not be.

Also, there is no deprecation warning in `reasons_lib/__init__.py`; the docstring says to use `reasons`, but the shim does not emit `DeprecationWarning`. That reinforces that it is a silent compatibility layer, not a migration-enforcement mechanism.

## Bottom line

**Expected protection:** yes, for common top-level imports from `reasons_lib`.

**Full rename protection:** not demonstrated. The provided code protects the package-level API exported by `reasons/__init__.py`, but it does not show protection for old submodules like `reasons_lib.api`.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Confirms the compatibility shim is only a star import, with no deprecation warning or submodule alias logic.
- [file] `pyproject.toml` — Shows both packages are distributed and CLI entry points use `reasons`, not `reasons_lib`.
- [file] `reasons/__init__.py` — Defines exactly which top-level names are available to the `reasons_lib` star import.
- [general] `reasons_lib.api` — The changelog references this old path, but the observations do not show a corresponding shim file; worth verifying whether it still exists.
- [file] `CHANGELOG.md` — Provides project rename history and whether any deprecation or migration policy was documented.

## Beliefs

- `reasons-lib-is-a-backwards-compatibility-shim` — `reasons_lib/__init__.py` explicitly says it is a backwards-compatibility shim and re-exports from `reasons`.
- `reasons-lib-exports-only-reasons-init-names` — The shim uses `from reasons import *` and has no explicit submodule aliasing or `__getattr__` compatibility hook.
- `pyproject-packages-both-reasons-and-reasons-lib` — `pyproject.toml` includes both `reasons` and `reasons_lib` in `tool.setuptools.packages`.
- `cli-entrypoints-use-reasons-not-reasons-lib` — `reasons` and `reasons-mcp` scripts map to `reasons.cli:main` and `reasons.mcp_server:main`.
- `reasons-lib-has-no-runtime-deprecation-warning` — The shim contains only a docstring and star import; no `warnings.warn` or equivalent deprecation signal is observed.
