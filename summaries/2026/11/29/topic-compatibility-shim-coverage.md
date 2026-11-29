---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Add or locate a test that imports `reasons_lib` and asserts its public names are identical to those from `reasons`.

## Explanation

There is no existing test to locate: the search for `reasons_lib` returned `total_count: 0`. The implementation is only the shim in `reasons_lib/__init__.py:1`:

```python
from reasons import *  # noqa: F401,F403
```

The source package `reasons/__init__.py` imports `dataclass` and `field` on line 2, defines `Justification` around lines 5–22, `Node` around lines 25–48, and `Nogood` around lines 51–57. Neither module declares `__all__`: both searches for `__all__` returned `total_count: 0`.

Because there is no `__all__`, Python’s default star-import behavior applies. `from reasons import *` imports every non-underscore name from `reasons`. Currently that includes `Justification`, `Node`, `Nogood`, and also the imported helpers `dataclass` and `field`. A correct test should compare filtered `dir()` sets, not just the three domain classes.

The observations do not include the test directory layout or test runner config, so confirm the usual test path. A reasonable location is `tests/test_reasons_lib.py`.

```python
import reasons
import reasons_lib


def _public_names(module):
    if hasattr(module, "__all__"):
        return set(module.__all__)
    return {name for name in dir(module) if not name.startswith("_")}


def test_reasons_lib_public_names_match_reasons():
    lib_names = _public_names(reasons_lib)
    reasons_names = _public_names(reasons)

    assert lib_names == reasons_names, (
        f"missing from reasons_lib: {reasons_names - lib_names}; "
        f"extra in reasons_lib: {lib_names - reasons_names}"
    )
```

This test asserts exact public-name equality. It passes against the current code. One caveat: `reasons/__init__.py:2` exposes `dataclass` and `field` through star-import semantics. If only `Justification`, `Node`, and `Nogood` should be public, add an explicit `__all__` to `reasons/__init__.py`.

## Topics to Explore

- [file] `reasons/__init__.py` — Defines the dataclasses and imported helper names that determine the current public surface.
- [file] `reasons_lib/__init__.py` — Implements the compatibility shim via `from reasons import *`.
- [general] `python-star-import-semantics` — Explains how `__all__` and non-underscore names control `from module import *`.
- [general] `test-suite-layout` — Confirms where new tests belong and how pytest/unittest is configured.
- [general] `reasons-public-api-surface` — Decides whether `dataclass` and `field` should remain publicly exported.

## Beliefs

- `reasons-lib-reexports-reasons-with-star-import` — `reasons_lib/__init__.py:1` uses `from reasons import *`, so its namespace is populated by `reasons` star-import rules.
- `reasons-has-no-explicit-all` — Neither `reasons` nor `reasons_lib` defines `__all__`, so public names are determined by non-underscore module attributes.
- `reasons-public-names-include-imported-dataclass-helpers` — Because `reasons/__init__.py:2` imports `dataclass` and `field`, those names are public under default star-import semantics.
- `reasons-lib-has-no-existing-test-reference` — The search for `reasons_lib` returned zero matches, so there is no existing test to locate.
- `public-name-equality-test-detects-shim-drift` — Comparing filtered `dir()` sets for `reasons` and `reasons_lib` will fail if the shim misses or adds public names.
