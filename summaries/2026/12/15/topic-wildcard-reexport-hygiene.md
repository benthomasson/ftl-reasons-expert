---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Whether `reasons_lib` should migrate from `import *` to explicit `__all__`-based re-exports to control the public surface

## Recommendation

**Yes, `reasons_lib` should migrate away from wildcard re-exports toward explicit re-exports with `__all__`, but as a compatibility-aware migration rather than a cosmetic `__all__` addition.**

The current shim is over-exporting by accident. `reasons_lib/__init__.py:2` does:

```python
from reasons import *  # noqa: F401,F403
```

The cross-repo search reports **33 wildcard imports**, all in `reasons_lib` shim modules such as `reasons_lib/api.py:2`, `reasons_lib/ask.py:2`, and `reasons_lib/cli.py:2`. No `__all__` declarations exist anywhere in the searched code.

A concrete leak is visible in `reasons/__init__.py`: it imports `dataclass` and `field` from `dataclasses` and defines no `__all__`. Therefore `from reasons import *` also makes `dataclass` and `field` available, and `reasons_lib/__init__.py:2` re-exports them. If the intended public API is only `Justification`, `Node`, and `Nogood`, then `reasons_lib` is already exposing extra names unintentionally.

However, `reasons_lib/__init__.py:1` documents this package as a **backwards-compatibility shim**:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
```

So the migration should preserve legacy/documented names while removing accidental namespace pollution. The repo search found **zero internal usages** of `from reasons_lib import ...` or `import reasons_lib`, which means internal code will not catch compatibility regressions. External consumers are the main risk.

### Recommended migration shape

1. Define `__all__` in the canonical `reasons` modules first, starting with `reasons/__init__.py`, then `reasons/api.py`, `reasons/ask.py`, etc. Without a canonical `__all__`, there is no reliable source of truth to mirror.
2. Replace `reasons_lib/__init__.py:2` with explicit re-exports, e.g. `from reasons import Justification, Node, Nogood`, and set `__all__ = ["Justification", "Node", "Nogood"]` or mirror `reasons.__all__`.
3. Do the same for each shim file, e.g. `reasons_lib/api.py:2` should explicitly import and list the intended public names from `reasons.api`.
4. Add compatibility tests asserting `reasons_lib.<module>.__all__` and attributes match the intended legacy surface.
5. If legacy users depend on accidentally exported names, keep those names explicitly in `__all__` temporarily with deprecation warnings rather than preserving them via wildcard import.

Important Python detail: `__all__` controls `from module import *`, not direct attribute access. If you only add `__all__` while keeping `from reasons import *`, the shim still binds accidental names in its namespace. To truly control the surface, use explicit imports or source-controlled `__all__` plus wildcard import.

Caveat: `find_star_imports_in_reasons_lib` reports `0` matches, which contradicts the cross-repo result showing `reasons_lib/__init__.py:2`. That targeted search is likely mispatterned; the cross-repo result is the reliable one.

Missing information before implementation: the intended public API for each `reasons/*` module, external package usage of `reasons_lib`, and whether `reasons_lib` is still published or documented for downstream users.

## Topics to Explore

- [file] `reasons/__init__.py` — Canonical definitions of `Justification`, `Node`, and `Nogood`; also shows why no `__all__` causes accidental re-exports like `dataclass` and `field`.
- [file] `reasons_lib/api.py` — Representative shim with `from reasons.api import *` on line 2; inspect `reasons/api.py` to enumerate intended explicit re-exports.
- [general] `reasons-lib-external-usage` — Check package publication, docs, tests, and git history to determine whether narrowing the shim surface would break downstream consumers.
- [general] `python-import-star-all-semantics` — Clarify that `__all__` controls star imports, while explicit imports are needed to prevent accidental names from being bound in the shim namespace.
- [repo] `reasons_lib` — Review the full set of shim modules and decide a per-module migration and compatibility-test strategy.

## Beliefs

- `reasons-lib-init-star-imports-reasons` — `reasons_lib/__init__.py:2` performs `from reasons import *`.
- `reasons-init-lacks-all-and-imports-dataclass-field` — `reasons/__init__.py` imports `dataclass` and `field` and defines no `__all__`, so those names are included in star imports.
- `no-all-declarations-found` — The repository searches found zero `__all__` declarations.
- `reasons-lib-has-wildcard-shim-modules` — The cross-repo search reports 33 wildcard imports, with matches in `reasons_lib/__init__.py:2` and shim modules such as `reasons_lib/api.py:2`.
- `reasons-lib-has-no-internal-import-usages` — The search for `from reasons_lib import` or `import reasons_lib` returned zero matches.
