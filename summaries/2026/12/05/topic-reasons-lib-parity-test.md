---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Design a robust parity test that compares actual module attributes and effective wildcard exports in a controlled import order.

## Current state

The relevant behavior is concentrated in two files:

- `reasons/__init__.py:3` imports `dataclass` and `field` into the package namespace.
- `reasons/__init__.py` defines `Justification` starting around line 6, `Node` around line 26, and `Nogood` around line 52.
- Neither `reasons/__init__.py` nor `reasons_lib/__init__.py` defines `__all__` in the observed content.
- `reasons_lib/__init__.py:2` is a compatibility shim:

```python
from reasons import *  # noqa: F401,F403
```

Because `reasons` has no `__all__`, Python’s wildcard import exports every non-underscore name in `reasons.__dict__`. Today that includes the dataclasses plus `dataclass` and `field` from line 3.

There is also an import-order trap: `tests/test_api.py:5` does:

```python
from reasons import api
```

Importing `reasons.api` attaches `api` to the `reasons` package namespace. After that, `from reasons import *` also exports `api`. So `reasons_lib`’s effective attributes depend on whether `reasons.api` was imported before `reasons_lib` was imported.

The search results report no existing parity tests and no `__all__` usage, but note that `find_wildcard_in_sources` reports zero matches even though `reasons_lib/__init__.py:2` clearly contains `from reasons import *`. Treat the file content as authoritative here, or rerun the search with corrected scope/pattern.

## Parity invariant to test

A robust parity test should assert:

> After a controlled import order, the public/effective wildcard exports of `reasons` are exactly the attributes copied into `reasons_lib`, and each copied name refers to the same object.

More concretely:

1. Compute effective wildcard exports of `reasons` using actual Python import semantics:
   ```python
   ns = {}
   exec("from reasons import *", ns)
   expected = set(ns) - {"__builtins__"}
   ```
   Using `exec` is better than reimplementing `__all__` rules manually. It automatically respects `__all__` if someone adds it later.

2. Compute actual non-dunder attributes of `reasons_lib`:
   ```python
   actual = {
       name for name in vars(reasons_lib)
       if not (name.startswith("__") and name.endswith("__"))
   }
   ```
   Prefer `vars(module)` over `dir(module)`: `vars` is the actual module namespace, which is what wildcard imports copy from.

3. Assert:
   - `expected == actual`
   - For every `name in expected`: `getattr(reasons_lib, name) is getattr(reasons, name)`

Identity matters because a shim should re-export the same class/function objects, not replacements.

## Why controlled import order is required

`reasons_lib` copies names at import time. It does not stay dynamically synchronized with `reasons`.

So this order:

```python
import reasons
import reasons_lib
```

can produce a different `reasons_lib` namespace than:

```python
import reasons.api
import reasons_lib
```

Because the second order makes `reasons.api` available before the wildcard copy happens.

Also, a pytest process may already have imported `reasons.api` via `tests/test_api.py:5`. That means an in-process parity test can pass or fail depending on test ordering. The safest design is to run each parity scenario in a fresh subprocess.

## Example robust test design

```python
# tests/test_wildcard_parity.py
import json
import subprocess
import sys
from pathlib import Path

import pytest

ROOT = Path(__file__).resolve().parents[1]

PROBE = r"""
import importlib
import json
import sys


def is_dunder(name: str) -> bool:
    return name.startswith("__") and name.endswith("__")


def wildcard_exports(module) -> set[str]:
    ns = {}
    exec(f"from {module.__name__} import *", ns)
    return set(ns) - {"__builtins__"}


order = sys.argv[1]

if order == "bare":
    reasons = importlib.import_module("reasons")
    reasons_lib = importlib.import_module("reasons_lib")
elif order == "after_api_import":
    importlib.import_module("reasons.api")
    reasons = importlib.import_module("reasons")
    reasons_lib = importlib.import_module("reasons_lib")
else:
    raise AssertionError(order)

expected = wildcard_exports(reasons)
actual = {name for name in vars(reasons_lib) if not is_dunder(name)}

print(json.dumps({
    "order": order,
    "expected": sorted(expected),
    "actual": sorted(actual),
    "missing": sorted(expected - actual),
    "extra": sorted(actual - expected),
    "identity_mismatch": sorted(
        name
        for name in expected & actual
        if getattr(reasons_lib, name, object()) is not getattr(reasons, name, object())
    ),
}))
"""


def run_probe(order: str) -> dict:
    proc = subprocess.run(
        [sys.executable, "-c", PROBE, order],
        cwd=ROOT,
        text=True,
        capture_output=True,
        check=True,
    )
    return json.loads(proc.stdout)


@pytest.mark.parametrize("order", ["bare", "after_api_import"])
def test_reasons_lib_matches_reasons_wildcard_exports(order: str) -> None:
    result = run_probe(order)

    assert result["missing"] == []
    assert result["extra"] == []
    assert result["identity_mismatch"] == []

    if order == "after_api_import":
        assert "api" in result["expected"]
```

This test does three important things:

- It isolates import state in a subprocess, avoiding pytest module-cache pollution.
- It uses actual `from ... import *` semantics rather than a hand-rolled approximation.
- It checks both names and object identity.

If the desired invariant is that `reasons_lib` exports are stable regardless of import order, add a third probe order:

```python
elif order == "shim_before_api":
    reasons_lib = importlib.import_module("reasons_lib")
    reasons = importlib.import_module("reasons")
    importlib.import_module("reasons.api")
```

That scenario will reveal the current order-dependent behavior: after `reasons.api` is imported, `reasons` has `api`, but `reasons_lib` may not. The fix would be either adding an explicit `__all__` to `reasons/__init__.py`, making `reasons_lib` a module alias, or using lazy attribute forwarding.

## Topics to Explore

- [file] `reasons/__init__.py` — Shows the actual dataclass model and the missing `__all__` that determines wildcard exports.
- [file] `reasons_lib/__init__.py` — The compatibility shim that copies `from reasons import *` at import time.
- [file] `tests/test_api.py` — Line 5 imports `reasons.api`, which is the concrete source of import-order pollution.
- [general] `python-wildcard-import-semantics` — Explore how `__all__`, module dicts, and package submodule attributes affect `from module import *`.
- [general] `import-order-isolation` — Understand why subprocess-based tests or `sys.modules` cleanup are needed for import parity tests.

## Beliefs

- `reasons-init-lacks-all` — `reasons/__init__.py` does not define `__all__`, so wildcard exports include all non-underscore module attributes.
- `reasons-lib-reexports-wildcard` — `reasons_lib/__init__.py:2` copies `from reasons import *` into the shim namespace.
- `reasons-api-import-adds-api-to-reasons` — Importing `reasons.api` attaches `api` to the `reasons` package and changes later wildcard exports.
- `reasons-lib-parity-is-order-dependent` — `reasons_lib` only receives `api` if it is imported after `reasons.api`.
- `parity-test-needs-process-isolation` — In-process parity tests are polluted by `tests/test_api.py:5`, which already imports `reasons.api`.
