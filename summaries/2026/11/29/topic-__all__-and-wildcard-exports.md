---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Why every top-level star import is fragile without an explicit `__all__` and what changes if you add one to `reasons/__init__.py`.

## Why top-level star imports are fragile without `__all__`

Python’s `from module import *` is not an API declaration. Without an explicit `__all__`, it exports **every name in the module namespace that does not start with `_`** at the moment the star import runs.

In `reasons/__init__.py`, there is no `__all__` — `find_all_definitions` reports `total_count: 0` across the repo. The file imports `dataclass` and `field` from `dataclasses` near the top, then defines `Justification`, `Node`, and `Nogood`. So currently:

```python
from reasons import *
```

exports:

- `dataclass`
- `field`
- `Justification`
- `Node`
- `Nogood`

`dataclass` and `field` are implementation imports, not part of the domain model. They leak because there is no `__all__` to say “only export the dataclasses.”

That matters directly at `reasons_lib/__init__.py:2`:

```python
from reasons import *  # noqa: F401,F403
```

This compatibility shim’s root namespace is therefore whatever `reasons` happened to have public at import time. If someone later adds an internal helper import to `reasons/__init__.py`, it silently becomes part of the star-import surface. If another module has already imported a submodule, e.g. `reasons/mcp_server.py:23` does `from reasons import api`, then `api` can become an attribute on the package and may be swept into `from reasons import *` too. That makes the exported set import-order-dependent, not a stable contract.

The same pattern is repeated across the `reasons_lib/*.py` shims: `reasons_lib/api.py:2`, `reasons_lib/ask.py:2`, `reasons_lib/cli.py:2`, etc. all use `from reasons.<module> import *`. Since `find_all_definitions` found zero `__all__` definitions anywhere, every one of these shims exports all non-underscore names from its target submodule — including any helper imports, constants, or classes that happen to be public-looking. We cannot enumerate those leaked names from the observations because the submodule contents are not included, but the absence of `__all__` means the fragility is uniform.

## What changes if you add `__all__` to `reasons/__init__.py`

If you add something like:

```python
__all__ = ["Justification", "Node", "Nogood"]
```

then:

- `from reasons import *` becomes deterministic and limited to those three names.
- `reasons_lib/__init__.py:2` no longer re-exports `dataclass` and `field`.
- Adding a new internal import to `reasons/__init__.py` no longer changes the star-import surface unless you also add that name to `__all__`.
- Import-order accidents are prevented for the root package: a previously imported `reasons.api` will not be exported by `from reasons import *` unless `"api"` is explicitly in `__all__`.
- If you do put submodule names such as `"api"` or `"cli"` in `__all__`, `from reasons import *` will import those submodules as part of the star import. That can be convenient, but it also forces submodule imports and can pull in optional dependencies or create cycles. Given existing usage such as `tests/test_access_tags.py:7` doing explicit `from reasons import api`, the root `__all__` probably should contain only the dataclasses unless a broader API is intentional.

Important limit: adding `__all__` to `reasons/__init__.py` only fixes the root star import at `reasons_lib/__init__.py:2` and any external `from reasons import *`. It does **not** fix `reasons_lib/api.py:2`, `reasons_lib/cli.py:2`, and the other submodule shims, because those import `reasons.api`, `reasons.cli`, etc. directly. To stabilize every shim, each target submodule needs its own `__all__`, or the shims should be changed to explicit re-exports.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The root compatibility shim whose behavior is directly changed by adding `__all__` to `reasons/__init__.py`.
- [file] `reasons_lib/api.py` — A representative submodule shim that still star-imports without `__all__`; compare it with the root shim fix.
- [general] `explicit-reexports` — Explore replacing `from reasons.<module> import *` shims with explicit imports or per-module `__all__` declarations.
- [file] `reasons/__init__.py` — Add and test `__all__` for `Justification`, `Node`, and `Nogood`; verify `dataclass` and `field` stop leaking.
- [general] `python-star-import-semantics` — Investigate how `__all__`, package submodule attributes, and import order affect `from x import *`.

## Beliefs

- `reasons-init-lacks-all` — `reasons/__init__.py` contains no `__all__`, so `from reasons import *` exports every non-underscore name bound there, currently including `dataclass` and `field`.
- `reasons-lib-init-star-imports-root` — `reasons_lib/__init__.py:2` uses `from reasons import *`, so adding `__all__` to `reasons/__init__.py` directly changes what this shim re-exports.
- `all-star-import-shims-lack-all` — The repository has 33 `import *` matches and zero `__all__` definitions, so every `reasons_lib/*.py` shim exposes an implicit, non-curated API from its target module.
- `root-all-does-not-fix-submodule-shims` — Adding `__all__` only to `reasons/__init__.py` does not alter `from reasons.api import *` in `reasons_lib/api.py:2` or the other submodule star imports; those require their own `__all__` or explicit imports.
- `import-order-affects-root-star` — Without `__all__`, a prior `from reasons import api` such as `reasons/mcp_server.py:23` can bind `api` on the package and cause `from reasons import *` to export it, making exports import-order-dependent.
