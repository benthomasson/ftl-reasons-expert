---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Whether to keep wildcard shims, add explicit re-exports, or generate stubs

# Recommendation

**Do not keep the wildcard shims as the long-term compatibility layer.** If `reasons_lib` must remain importable, convert it to a thin deprecation shim using explicit re-exports, or use module aliases for the large submodules. Add `__all__` to the canonical `reasons` modules so the public surface is defined. Generate stubs only later if you actually adopt static typing/PEP 561; stubs do not fix runtime wildcard leakage.

If you can prove no external consumer imports `reasons_lib`, delete the package entirely and remove it from `pyproject.toml:31`.

## Why the current wildcard shims are risky

- `reasons_lib/__init__.py:2` does:

  ```python
  from reasons import *  # noqa: F401,F403
  ```

  But `reasons/__init__.py` has no `__all__`. That means `reasons_lib` re-exports not only `Justification`, `Node`, and `Nogood`, but also `dataclass` and `field` from `reasons/__init__.py:3`. That is accidental public API.

- `reasons_lib/api.py:2` does:

  ```python
  from reasons.api import *  # noqa: F401,F403
  ```

  `reasons/api.py` is a 6,702-line module with no `__all__`. Its top-level imports at lines 9–25 include `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `Callable`, `datetime`, `timezone`, `combinations`, `Path`, `Justification`, `pubsub`, `build_meta`, `Network`, `PROPOSALS_SCHEMA`, and `Storage`. It also defines `logger` and `DEFAULT_DB` around lines 33–35. All of those become attributes of `reasons_lib.api`.

- The wildcard scan reports 33 shim matches, all with `# noqa: F401,F403`. There is no observed `__all__` anywhere in the canonical package. Static analyzers and IDEs cannot know the intended compatibility API.

- The visible in-repo import usage already targets `reasons`, not `reasons_lib`: for example `reasons/mcp_server.py:23`, `tests/test_access_tags.py:5-7`, and `tests/test_add_justification.py:5`. `reasons_lib` appears only in its own shim files. So internal migration is already done.

## What to do instead

### If `reasons_lib` is not externally consumed

Delete `reasons_lib/` and remove it from `pyproject.toml:31`:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

That is the cleanest option. The missing evidence is external usage.

### If `reasons_lib` must remain

Make it a clear deprecation shim.

For `reasons_lib/__init__.py`, replace the wildcard with explicit re-exports:

```python
"""Deprecated compatibility shim; use ``import reasons``."""

import warnings
from reasons import Justification, Node, Nogood

warnings.warn(
    "reasons_lib is deprecated; use reasons instead",
    DeprecationWarning,
    stacklevel=2,
)

__all__ = ["Justification", "Node", "Nogood"]
```

For `reasons_lib/api.py` and the other submodule shims, either generate explicit re-exports from a curated `__all__` in each canonical module, or use a module alias:

```python
"""Deprecated compatibility shim; use ``reasons.api``."""

import sys
from reasons import api as _api

sys.modules[__name__] = _api
```

The alias approach is low-maintenance and preserves `reasons_lib.api is reasons.api`. The explicit re-export approach is clearer but needs generation to avoid drift. In either case, add `__all__` to canonical modules such as `reasons/__init__.py` and `reasons/api.py` so the public surface is actually defined.

### Why not stubs yet

The scan found no `py.typed`, `.pyi`, mypy, pyright, or basedpyright references. Generated stubs would not be picked up by type checkers without additional packaging changes, and they do not change runtime behavior. `reasons_lib/api.py:2` would still execute the wildcard import at runtime.

If typing becomes a goal, add `py.typed`, define `__all__`, and generate stubs from that. Re-exports or aliases will make stub generation much more reliable.

## What is missing

- Whether any external package imports `reasons_lib` or `reasons_lib.api`.
- Whether `reasons_lib` is documented as public API or is just an old/accidental package name.
- Whether downstream code relies on accidental names such as `reasons_lib.api.json` or `reasons_lib.dataclass`.
- Whether static typing is actually required; no checker config is present.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The 3-line compatibility shim; verify exactly which names it currently exposes.
- [file] `reasons/api.py` — Large canonical API whose top-level imports are leaked by `reasons_lib/api.py`’s wildcard import.
- [general] `external-reasons_lib-usage` — Search downstream repos or package telemetry before deleting or changing the shim.
- [file] `pyproject.toml` — Confirm package inclusion and what would be needed for `py.typed` or stub packaging.
- [function] `reasons/api.py:init_db` — Representative public function that should be explicitly re-exported or aliased rather than copied with `*`.

## Beliefs

- `reasons-lib-top-level-shim-leaks-dataclass-and-field` — `reasons_lib/__init__.py:2` wildcard-imports `reasons`, and `reasons/__init__.py` has no `__all__`, so `dataclass` and `field` from `reasons/__init__.py:3` become shim attributes.
- `reasons-lib-api-shim-leaks-imported-helpers` — `reasons_lib/api.py:2` wildcard-imports `reasons.api`, whose lines 9–25 import `copy`, `json`, `logging`, `os`, `re`, `sqlite3`, `sys`, `Callable`, `datetime`, `timezone`, `combinations`, `Path`, `Justification`, `pubsub`, `build_meta`, `Network`, `PROPOSALS_SCHEMA`, and `Storage`.
- `visible-call-sites-use-reasons-not-reasons-lib` — In the provided import scan, visible in-repo call sites import `reasons`; `reasons_lib` appears only in its own shim definitions.
- `pyproject-packages-both-reasons-and-reasons-lib` — `pyproject.toml:31` lists both `"reasons"` and `"reasons_lib"` in `[tool.setuptools] packages`.
- `no-py-typed-or-stub-config-observed` — The scan found no `py.typed`, `.pyi`, mypy, pyright, or basedpyright references, so stub generation would require additional packaging and typing setup.
