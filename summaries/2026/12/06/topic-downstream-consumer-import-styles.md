---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Confirm whether external code uses `import reasons_lib.foo` (needs alias machinery) or only `from reasons_lib import foo` (a PEP 562 `__getattr__` would suffice).

## Answer

Based on the observations, **there is no evidence in the observed codebase that external code uses `import reasons_lib.foo`**, and likewise no evidence that it uses `from reasons_lib import foo`.

The three import searches all returned zero matches:

- `import\s+reasons_lib\.` → `total_count: 0`
- `from\s+reasons_lib\.` → `total_count: 0`
- `from\s+reasons_lib\s+import` → `total_count: 0`

The only `reasons_lib` references found are documentation/comments:

- `CHANGELOG.md:136` mentions `reasons_lib.api`
- `CLAUDE.md:24` says `reasons/` is importable as `import reasons` and aliased as `reasons_lib`
- `CLAUDE.md:35` describes `reasons_lib/` as a backwards-compat shim

The actual shim is minimal:

```python
# reasons_lib/__init__.py:1-3
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

This means the current shim supports direct attribute-style names re-exported from `reasons`, such as `from reasons_lib import Justification`, because `reasons/__init__.py` defines `Justification` at line 7, `Node` at line 29, and `Nogood` at line 55.

However, the current shim does **not** support submodule imports like:

```python
import reasons_lib.api
from reasons_lib.api import something
```

unless such a submodule or alias machinery exists elsewhere. The observed `pyproject.toml` packages only `["reasons", "reasons_lib"]`, and no `reasons_lib/<submodule>.py` or `sys.modules` alias setup was observed.

### Practical conclusion

- For the observed usage, **no alias machinery is required**.
- A PEP 562 `__getattr__` in `reasons_lib/__init__.py` would be sufficient for `from reasons_lib import foo` / attribute access patterns.
- A PEP 562 `__getattr__` alone would **not** be sufficient for `import reasons_lib.foo`; that requires real submodules or alias machinery such as `sys.modules["reasons_lib.foo"] = reasons.foo`.
- If the documented `reasons_lib.api` path in `CHANGELOG.md:136` is still a supported public import path, that compatibility is not demonstrated by the current shim.

The missing information is external consumer usage outside this repository. To fully confirm, you would need to search dependent repos, tests, published package consumers, or telemetry for `import reasons_lib`, `reasons_lib.` attribute access, and `reasons_lib.api`.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The current shim uses `from reasons import *`; inspect whether it should be replaced with a lazy PEP 562 `__getattr__`.
- [file] `reasons/__init__.py` — Defines the public dataclasses re-exported through `reasons_lib`, including `Justification`, `Node`, and `Nogood`.
- [general] `external-consumer-usage` — Search downstream repositories or package dependents for `import reasons_lib`, `from reasons_lib import`, and `reasons_lib.` attribute access.
- [general] `pep-562-vs-submodule-alias` — Understand why module `__getattr__` handles `from pkg import name` but not `import pkg.submodule`.
- [file] `CHANGELOG.md` — Line 136 references `reasons_lib.api`; determine whether this is historical documentation or a still-supported compatibility path.

## Beliefs

- `reasons-lib-init-star-reexports-reasons` — `reasons_lib/__init__.py` line 2 re-exports public names from `reasons` via `from reasons import *`.
- `no-reasons-lib-imports-observed` — The observed repository contains zero matches for `import reasons_lib.`, `from reasons_lib.`, or `from reasons_lib import`.
- `reasons-lib-api-is-documented-only` — The only observed `reasons_lib.api` reference is in `CHANGELOG.md:136`, not in executable import code.
- `pep-562-getattr-is-insufficient-for-import-submodule` — PEP 562 module `__getattr__` can support from-import/attribute access but does not by itself make `import reasons_lib.foo` resolve.
- `reasons-public-dataclasses` — `reasons/__init__.py` defines `Justification`, `Node`, and `Nogood` at lines 7, 29, and 55, which are the likely names exposed through the shim.
