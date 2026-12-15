---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Whether the package emits `DeprecationWarning` when imported through `reasons_lib`, or silently aliases without notice

## Answer

**The `reasons_lib` package silently aliases `reasons` — it does *not* emit a `DeprecationWarning` on import.**

### Evidence

**1. The shim module is only two effective lines of code**

`reasons_lib/__init__.py` (3 lines total):

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

The docstring *says* "use `import reasons` instead", but that is only prose. There is **no runtime warning** — no `import warnings`, no `warnings.warn(...)`, no `DeprecationWarning`, no `stacklevel`, nothing.

**2. A repository-wide search for `DeprecationWarning` returns zero matches**

The `search_deprecationwarning` observation reports `total_count: 0`. No file in the codebase references the `DeprecationWarning` class at all.

**3. The `warnings` matches are unrelated test fixtures, not the stdlib module**

All 28 hits for the pattern `warnings` come from tests (`tests/test_dangling_dependents.py`, `tests/test_network.py`). In every case, `warnings` is a **local list variable** used to filter `net.log` entries where `e["action"] == "warn"`, e.g.:

```python
# tests/test_dangling_dependents.py:54
warnings = [e for e in net.log if e["action"] == "warn"]
assert len(warnings) == 1
```

That is domain logic (the reason network's own log of "dangling dependent" warnings), not Python's `warnings` module. There is no `import warnings` anywhere.

**4. What the import actually does**

- `reasons_lib/__init__.py` line 2 executes `from reasons import *`.
- `reasons/__init__.py` (lines 1–59) defines the public API: the `Justification`, `Node`, and `Nogood` dataclasses. Without an explicit `__all__`, `import *` re-exports all non-underscore module-level names — so the shim namespace becomes a copy of everything in `reasons` (including the `dataclass` and `field` imports from line 3 of `reasons/__init__.py`).
- `pyproject.toml` line 32 installs both packages: `packages = ["reasons", "reasons_lib"]`.

So the behavior is: **import succeeds quietly, `reasons_lib.Node is reasons.Node`, and no diagnostic is surfaced.** A downstream user who still writes `import reasons_lib` gets no signal that they are on a deprecated path — the only hint is the module docstring, which they must open and read.

### Consequence

Any project that wants to detect or ban `reasons_lib` usage cannot rely on Python's `-W error::DeprecationWarning` or `pytest.warns(DeprecationWarning)` — this shim will pass silently. If the intent is to actually steer users off `reasons_lib`, the standard pattern would be:

```python
import warnings

warnings.warn(
    "reasons_lib is deprecated; use 'import reasons' instead",
    DeprecationWarning,
    stacklevel=2,
)

from reasons import *  # noqa: F401,F403
```

…but that code does not exist in the current tree.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The full shim; confirms there is no `warnings.warn` call, only the docstring and a wildcard re-export.
- [file] `reasons/__init__.py` — The real public API (`Justification`, `Node`, `Nogood`); check whether an explicit `__all__` exists to control what `import *` leaks.
- [general] `deprecation-policy` — Whether project docs/CHANGELOG declare a timeline for removing `reasons_lib`, since no runtime warning enforces it.
- [general] `wave-suppression-audit` — Grep CI/packaging config for `-W ignore::DeprecationWarning` or filterwarnings, to see if deprecations are being masked elsewhere.
- [file] `pyproject.toml` — Line 32 shows both packages ship; consider whether `reasons_lib` should be dropped from future releases.

## Beliefs

- `reasons_lib-imports-from-reasons` — `reasons_lib/__init__.py` line 2 performs `from reasons import *`, so both namespaces share identical objects.
- `reasons-lib-silently-aliases-reasons` — Importing `reasons_lib` emits no `DeprecationWarning`; the only deprecation signal is the module docstring.
- `reasons-lib-does-not-use-warnings-module` — No file in the package imports Python's `warnings` module; all `warnings` identifiers in the repo are local test variables.
- `reasons-lib-ships-via-pyproject-packages-list` — `pyproject.toml` line 32 explicitly includes both `"reasons"` and `"reasons_lib"` in `[tool.setuptools] packages`.
- `reasons-lib-has-no-__all__-in-reasons` — Because `reasons/__init__.py` defines no `__all__`, the wildcard import in the shim re-exports its `dataclass` and `field` imports in addition to the three dataclasses.
