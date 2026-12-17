---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: How to attach a `DeprecationWarning` to old import paths (e.g., via a `__getattr__` proxy) so migration is observable rather than silent.

# Attaching a `DeprecationWarning` to the Old `reasons_lib` Import Path

## What ships today

`reasons_lib/__init__.py` is a **3-line, unnamed, silent** shim:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

Line 1 is the docstring, line 2 does an *eager* `from reasons import *`. Per `pyproject.toml`, both `reasons` and `reasons_lib` are declared under `[tool.setuptools] packages = ["reasons", "reasons_lib"]`, so `reasons_lib` is a *top-level* module — it is not merely an alias inside `reasons`. Downstream code doing `import reasons_lib` / `from reasons_lib import Node` therefore works today, but emits nothing that would appear in logs, CI, or a `-W` run. The repo also has **zero** `DeprecationWarning` usages and **zero** module-level `__getattr__` proxies (from `find_deprecation_warning_usage` and `find_getattr_proxies`), so this would be the first instance of the pattern.

## Why today's shim is silent (three layers)

1. **No warning is wired in** — there's no `warnings.warn` call at all in `reasons_lib/__init__.py`.
2. **`sys.modules` caches the module body** — even if you added a `warnings.warn(...)` on line 2, it only executes the *first* time `reasons_lib` is imported in a process. A later `from reasons_lib import Node` in the same process would bypass the module body entirely.
3. **Default warning filters hide it** — Python's default filter is `default::DeprecationWarning:__main__` plus `ignore::DeprecationWarning` everywhere else. And pytest, as configured, has no `[tool.pytest.ini_options] filterwarnings` entry (the block in `pyproject.toml` only sets `testpaths = ["tests"]`), so even a correctly-emitted `DeprecationWarning` will be filtered out of test output.

A `__getattr__` proxy solves #2 by letting the module warn *per attribute access* even when the module object itself is already cached, and pytest config solves #3.

## The PEP 562 `__getattr__` proxy pattern

Replace `reasons_lib/__init__.py` (i.e. lines 1–2 of that file) with a lazy proxy:

```python
"""Deprecated — use ``import reasons`` instead.

This shim will be removed in a future release. Every name access emits a
``DeprecationWarning`` so downstream migration is observable in logs and CI.
"""
from __future__ import annotations

import warnings

import reasons as _new

# `from reasons_lib import *` needs this because names are resolved lazily
# via __getattr__ and therefore never live in this module's __dict__.
__all__ = getattr(_new, "__all__", ["Justification", "Node", "Nogood"])


def __getattr__(name: str):
    # Never proxy dunders — the import system and tooling probe these.
    if name.startswith("__") and name.endswith("__"):
        raise AttributeError(name)

    try:
        value = getattr(_new, name)
    except AttributeError:
        raise AttributeError(f"module 'reasons_lib' has no attribute {name!r}") from None

    warnings.warn(
        f"'reasons_lib.{name}' is deprecated; import 'reasons.{name}' instead.",
        DeprecationWarning,
        stacklevel=2,
    )
    return value


def __dir__():
    return sorted(set(globals()) | set(dir(_new)))
```

Why each piece matters:

- **`__getattr__` fires on every access** whenever `name` is not in `reasons_lib.__dict__`. Because we removed the eager `from reasons import *`, nothing is in `__dict__` initially, so `from reasons_lib import Node` and `reasons_lib.Node` both route through the warning. This is the property that survives `sys.modules` caching — the module body may only run once, but attribute access is derived on each call.
- **`getattr(_new, name)` preserves identity** — `reasons_lib.Node is reasons.Node` remains `True`, so `isinstance` checks, subclassing, and singledispatch keep working. The eager `from reasons import *` had the same property; the proxy just defers it.
- **`__all__` is required** — without it, `from reasons_lib import *` would read `reasons_lib.__dict__` (which is now almost empty) and import nothing useful. `from reasons import *` (line 2 today) is the *silent* behavior we're replacing; if `reasons/__init__.py` has no `__all__`, fall back to the explicit list of the three public dataclasses (`Justification`, `Node`, `Nogood` — `reasons/__init__.py` lines 7, 24, 52 approximately).
- **Dunder guard** — if `__getattr__` returns a value for `__path__`, `__class__`, or `__wrapped__`, some import-machinery versions and IDE tooling will recurse or misbehave. Always raise `AttributeError` for dunder names.
- **`__dir__`** — keeps autocomplete/tab-completion working in IDEs and the REPL after the eager star-import is gone.
- **`stacklevel=2`** — points the warning frame at the caller of `reasons_lib.<name>` rather than at the proxy itself. If the resolved frame turns out to be `importlib._bootstrap` on your Python version, bump to `3`; this is a known brittle spot for import-time warnings and should be verified empirically on 3.10+ (`requires-python = ">=3.10"` per `pyproject.toml`).

## Don't forget the "bare import" case

`import reasons_lib` on its own does not trigger `__getattr__` — nothing is looked up. If you want the migration to be observable at *import time* too, add a module-body warning alongside `__all__`:

```python
warnings.warn(
    "The 'reasons_lib' package is deprecated; use 'import reasons' instead.",
    DeprecationWarning,
    stacklevel=2,
)
```

Trade-off: `from reasons_lib import Node` then produces *two* warnings (one from the module body, one from `__getattr__`). That is fine for `pytest.deprecated_call()`, and arguably correct — both the package and the symbol are deprecated. If you prefer a single warning per user action, drop the module-body call and rely on `__getattr__` alone; the cost is that a buggy `import reasons_lib` with no attribute access remains silent.

## Making the warning actually observable

Emitting `DeprecationWarning` is necessary but not sufficient — the default filter hides it outside `__main__`. Two follow-ups:

1. **Teach pytest to treat it as an error.** In `pyproject.toml` under `[tool.pytest.ini_options]`, add:

   ```toml
   filterwarnings = ["error::DeprecationWarning"]
   ```

   Without this, any downstream test that imports `reasons_lib` will *pass* silently even though the proxy emitted a warning.

2. **Add a test** under `tests/` (there are currently none that import `reasons_lib` — `find_reasons_lib_imports_in_tests` is 0 matches):

   ```python
   import importlib
   import sys
   import pytest

   def test_reasons_lib_warns_on_bare_import():
       sys.modules.pop("reasons_lib", None)
       with pytest.deprecated_call(match="reasons_lib"):
           importlib.import_module("reasons_lib")

   def test_reasons_lib_warns_on_attribute_access():
       import reasons_lib
       with pytest.deprecated_call(match="Node"):
           _ = reasons_lib.Node
   ```

   The first test is what protects against the module-body warning being silently dropped in a future refactor; the second is what protects the `__getattr__` proxy.

## Other caveats worth knowing

- **PEP 562 caching behavior**: some code paths may `__getattr__` only once, some tests may need `importlib.reload`/`sys.modules.pop` — do not assume the attribute is memoized in `__dict__`. It isn't by default (we don't set it after resolving), so every access re-warns. That's desired for observability but noisy for users who touch `Node` a lot — a common follow-up is to warn once per `(module, name)` using a `set` keyed by name.
- **Pickling**: objects pickled under the fully-qualified name `reasons_lib.Node` will unpickle fine while the proxy exists, but break the day `reasons_lib` is removed. If any downstream pipelines pickle `reasons_lib` instances, the deprecation warning is your only cue to re-pickle before removal.
- **Semver**: with `[project] version = "0.59.0"`, pre-1.0, it's reasonable to schedule actual removal. Including the target removal version in the warning message (e.g. "will be removed in 1.0") makes the deprecation actionable rather than cosmetic.
- **`__all__` drift**: `reasons/__init__.py` does not currently define `__all__` (from the 59-line content shown, it only defines three dataclasses). The `getattr(_new, "__all__", [...])` fallback above is a guard against that, but the durable fix is to add `__all__ = ["Justification", "Node", "Nogood"]` to `reasons/__init__.py` and let `reasons_lib` mirror it automatically.

## What's missing in the observations

- We cannot see whether `reasons/__init__.py` actually exports anything beyond the three dataclasses (it doesn't visibly define `__all__`). If `reasons_lib` is expected to remain a full re-export surface, the proxy should forward *any* name (as written) rather than enumerate — otherwise `from reasons_lib import SomeFutureClass` will raise `AttributeError` even though `reasons.SomeFutureClass` exists.
- There is no test file for `reasons_lib` to model the deprecation test on (`find_reasons_lib_imports_in_tests` → 0 matches).
- There is no existing `DeprecationWarning` precedent in the codebase (`find_deprecation_warning_usage` → 0 matches), so the message wording, `stacklevel`, and per-process deduplication strategy must be established from scratch rather than copied.
- `pyproject.toml`'s `[tool.pytest.ini_options]` shows only `testpaths`, so we don't know whether `filterwarnings` is being set elsewhere (e.g. `pytest.ini`, `tox.ini`, `setup.cfg`) — check before promising that `-W error::DeprecationWarning` will surface the warning in CI.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The 3-line silent shim this explanation replaces; key targets are the module-body `from reasons import *` on line 2 and the missing `__all__` / `__getattr__` / `warnings.warn`.
- [file] `reasons/__init__.py` — Source of the re-exported names (`Justification`, `Node`, `Nogood`); confirm whether `__all__` needs to be added so the shim's `__all__` fallback becomes a mirror instead of a hardcoded list.
- [file] `pyproject.toml` — `[tool.setuptools] packages` proves `reasons_lib` ships as a real top-level module, and `[tool.pytest.ini_options]` is where `filterwarnings = ["error::DeprecationWarning"]` must go to make the warning observable in CI.
- [general] `pep-562-module-getattr` — Read PEP 562 to see the exact call-ordering guarantees for `__getattr__` / `__dir__` so the dunder guard and `from reasons_lib import *` behavior are specified rather than empirical.
- [general] `pytest-deprecation-testing` — `pytest.deprecated_call()` and `filterwarnings` are the canonical way to assert the migration is observable; explore how to model the bare-import case (module cache) in a test.

## Beliefs

- `reasons-lib-is-a-deprecated-shim` — `reasons_lib/__init__.py` is a 3-line backwards-compat module whose only runtime behavior is `from reasons import *`.
- `reasons-lib-has-no-built-in-warning` — The repository currently contains zero `DeprecationWarning` call sites and zero module-level `__getattr__` proxies, so the shim warns on neither import nor attribute access.
- `reasons-lib-ships-as-a-real-package` — `pyproject.toml` lists both `reasons` and `reasons_lib` under `[tool.setuptools] packages`, so `reasons_lib` is distributed as a top-level importable module rather than an in-package alias.
- `pytest-config-hides-deprecation-warnings` — `[tool.pytest.ini_options]` in `pyproject.toml` sets only `testpaths`, so `DeprecationWarning` is filtered out by pytest's default `ignore::DeprecationWarning` unless `filterwarnings` or `-W error::DeprecationWarning` is added.
- `no-tests-import-reasons-lib` — There are zero test references to `reasons_lib`, so the current deprecation shim has no regression test and the proposed `__getattr__` proxy behavior is currently unverified.
