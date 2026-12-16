---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Decide whether `reasons_lib` is meant to mirror `reasons` (in which case `__all__` should be propagated) or to expose a narrower façade.

## Decision

`reasons_lib` is intended to **mirror `reasons` as a backwards-compatibility shim**, not to expose a narrower package-level façade.

The strongest evidence is in the docs:

- `CLAUDE.md:24` says `reasons/` is importable as `import reasons` and “also aliased as reasons_lib for backwards compat”.
- `CLAUDE.md:35` says `reasons_lib/` is a “backwards-compat shim — re-exports from reasons/”.

The implementation agrees:

- `reasons_lib/__init__.py:1` contains only `from reasons import *  # noqa: F401,F403`.
- There are no explicit imported names, no façade-specific logic, and no `__all__` in `reasons_lib`.
- `grep_all_declarations` found no `__all__` anywhere in the observed codebase.
- `find_reasons_lib_usage` found no internal code usage, which is consistent with a compatibility alias for external callers.

So the package root should be treated as a mirror. A narrower façade would require explicit re-exports such as `from reasons import Node, Justification` and an intentional `__all__` in `reasons_lib`, neither of which is present.

## Important caveat

Because `reasons/__init__.py` has no `__all__`, the current wildcard import mirrors **all non-underscore names currently bound in `reasons/__init__.py`**, not just the intended public dataclasses. That includes the dataclasses `Justification`, `Node`, and `Nogood`, but also incidental imports like `dataclass` and `field` from the top-level `from dataclasses import dataclass, field` line.

If mirroring is the goal, the clean fix is to define an explicit `__all__` in `reasons/__init__.py`, for example:

```python
__all__ = ["Justification", "Node", "Nogood"]
```

The existing `from reasons import *` in `reasons_lib/__init__.py` will then honor that `__all__`. If you also want `reasons_lib.__all__` itself to be populated, add:

```python
from reasons import __all__ as __all__
```

But the existing wildcard import already propagates the filtering behavior once `reasons.__all__` exists.

One nuance: `CHANGELOG.md:136` mentions a Python API layer at `reasons_lib.api` returning dicts. That may be a separate submodule-level façade, but it does not change the observed intent of `reasons_lib/__init__.py`, which is currently a wildcard mirror of `reasons`.

## Topics to Explore

- [file] `reasons/__init__.py` — Check the exact public surface and whether `dataclass` and `field` should be excluded via `__all__`.
- [file] `reasons_lib/__init__.py` — Confirm the shim remains a wildcard re-export or is later replaced by explicit façade imports.
- [file] `CLAUDE.md` — Lines 24 and 35 document the backwards-compatibility intent for `reasons_lib`.
- [general] `reasons_lib.api` — Determine whether this submodule is a real narrower API layer and how it relates to the package-root mirror.
- [general] `star-import-surface` — Compare `dir(reasons)` and `dir(reasons_lib)` at runtime to verify current leaked names like `dataclass` and `field`.

## Beliefs

- `reasons-lib-is-backwards-compat-shim` — `reasons_lib/__init__.py` is a one-line wildcard re-export of `reasons`.
- `reasons-package-lacks-all` — No `__all__` declaration exists in the observed codebase, so `from reasons import *` exports every non-underscore name in `reasons/__init__.py`.
- `reasons-init-defines-core-dataclasses` — `reasons/__init__.py` defines `Justification`, `Node`, and `Nogood` as public dataclasses.
- `reasons-lib-currently-mirrors-incidental-imports` — Because `reasons/__init__.py` imports `dataclass` and `field` without `__all__`, those names are also re-exported by `reasons_lib`.
- `pyproject-packages-both-packages` — `pyproject.toml` lists both `reasons` and `reasons_lib` under `[tool.setuptools] packages`.
