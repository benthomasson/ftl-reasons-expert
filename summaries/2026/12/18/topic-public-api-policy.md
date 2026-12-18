---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Decide whether explicit imports like `from reasons import dataclass` are supported, or only star-import exports matter.

# Explicit Imports vs. Star-Imports in `reasons`

## Short answer

**Explicit imports are fully supported — and they do not depend on star-import exports at all.** `from reasons import dataclass` works today, even though nobody intended it to. The two mechanisms are governed by different rules:

| Mechanism | Governed by | Result here |
|---|---|---|
| `from reasons import X` (explicit) | Whether `X` is an attribute of the `reasons` module object | Works for **every** name bound in `reasons/__init__.py`, including `dataclass` and `field` |
| `from reasons import *` (star) | `__all__` if defined, otherwise all non-underscore names | No `__all__` exists, so it exports the entire namespace, again including `dataclass`/`field` |

## Evidence

### 1. `dataclass` is a module-level binding in `reasons`

`reasons/__init__.py:3`:

```python
from dataclasses import dataclass, field
```

This is a plain `from ... import` at module scope, so after `reasons` is imported, `reasons.dataclass` and `reasons.field` are real attributes of the package object (used as decorators at lines 6, 26, and 52). Python's `import` statement for `from reasons import dataclass` performs a `getattr(reasons, "dataclass")` (after failing to find a `reasons.dataclass` submodule). It succeeds. There is no `__all__` gate on explicit imports — `__all__` is only consulted by `import *` and by documentation/linters.

### 2. There is no `__all__` anywhere, so even the star-import boundary is unconstrained

`grep_all_definitions` for `__all__` returned `total_count: 0` across the whole repo. Consequently:

- `from reasons import *` exports `Justification`, `Node`, `Nogood`, **and** `dataclass`, `field` (plus any submodules already imported into the namespace at that moment).
- `reasons_lib/__init__.py:2` — `from reasons import *` — therefore makes `reasons_lib.dataclass` and `reasons_lib.field` valid attributes too. That is incidental leakage, not a designed API.

### 3. The codebase's own callers use explicit imports, proving they are the intended path

The test suite consistently imports names explicitly rather than relying on the shim:

- `tests/test_access_tags.py:5` — `from reasons import Justification`
- `tests/test_add_justification.py:5` — `from reasons import Justification, api`
- `tests/test_dangling_dependents.py:7` — `from reasons import Justification, Node`

None of these would break if an `__all__` were added later. That is the key asymmetry: **`__all__` can restrict `import *` without breaking a single explicit import.**

### 4. `from reasons import api` is a different mechanism entirely

`reasons/mcp_server.py:23` and dozens of tests do `from reasons import api`. But `reasons/__init__.py` (lines 1–59) never binds `api`. This works via Python's submodule fallback: when the attribute lookup fails, the import machinery tries to import `reasons.api` as a submodule and binds it. So this import is supported by packaging (the file exists inside the `reasons` package, which `pyproject.toml` lists under `[tool.setuptools] packages = ["reasons", "reasons_lib"]`) — not by anything in `__init__.py`.

### 5. What this means practically

- `from reasons import dataclass` → **works**, but it is an accidental artifact of the implementation; `dataclass` was imported only for internal decorator use.
- `reasons_lib.dataclass` (via the shim at `reasons_lib/__init__.py:2`) → **also works**, equally accidentally.
- If you later add `__all__ = ["Justification", "Node", "Nogood"]` to `reasons/__init__.py`, `from reasons import dataclass` **still works**, `from reasons import *` stops exporting it, and `reasons_lib` silently changes its surface. That is the actual risk to watch.

### 6. What the observations do **not** establish

- No test or caller exercises `from reasons import dataclass` or `from reasons import field`, so it is unverified-by-test even though it is semantically guaranteed.
- The contents of `reasons/api.py` are not shown, nor is whether `reasons/__init__.py` imports `api` at the end (the 59 lines shown end at `Nogood`, so it does not).
- There is no linting config (e.g. ruff `F401` handling) shown that might signal intent about re-exports; `reasons_lib/__init__.py:2` carries `# noqa: F401,F403`, which shows awareness of unused/star-import warnings but adds no `__all__`.

## Topics to Explore

- [file] `reasons/__init__.py` — The entire public surface of the package; this 59-line file is the only place `Justification`, `Node`, `Nogood`, `dataclass`, and `field` become importable names
- [file] `reasons_lib/__init__.py` — The three-line backwards-compatibility shim whose behavior is entirely determined by the absence of `__all__` in `reasons`
- [file] `reasons/api.py` — The submodule behind the ubiquitous `from reasons import api` pattern; verify it has no import-time side effects on `reasons`
- [general] `public-api-surface` — Decide whether to declare `__all__` in `reasons/__init__.py`; this would tighten `from reasons import *` and the `reasons_lib` shim without breaking existing explicit imports
- [file] `pyproject.toml` — Confirms both `reasons` and `reasons_lib` are shipped packages, which is what makes the shim importable at all

## Beliefs

- `no-dunder-all-defined` — No module in the repository defines `__all__`; the grep for the pattern returned zero matches.
- `explicit-imports-resolve-module-namespace` — `from reasons import X` succeeds for any name bound at `reasons/__init__.py` module scope, independent of `__all__`.
- `dataclass-is-importable-from-reasons` — `reasons/__init__.py` line 3 binds `dataclass` and `field` at module scope, so `from reasons import dataclass` evaluates successfully.
- `star-import-leaks-internal-helpers` — Because `reasons_lib/__init__.py` star-imports `reasons` and no `__all__` exists, `reasons_lib.dataclass` and `reasons_lib.field` are exposed as attributes.
- `api-import-requires-submodule-fallback` — `from reasons import api` works only because Python falls back to importing the `reasons.api` submodule; `__init__.py` never binds `api`.
- `adding-all-would-not-break-explicit-imports` — Introducing `__all__` in `reasons/__init__.py` would constrain `import *` and the `reasons_lib` shim but would leave all existing `from reasons import Justification` / `Node` / `api` call sites unaffected.
