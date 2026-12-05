---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Add a test that enumerates canonical modules and asserts matching `reasons_lib` import paths and public symbols.

## What the test should verify

The observations point to a package-compatibility gap:

- `reasons` is the canonical package. `reasons/__init__.py` defines the public dataclasses `Justification`, `Node`, and `Nogood`.
- `reasons_lib` is a backwards-compatibility shim. `reasons_lib/__init__.py:1-2` contains only:
  ```python
  """Backwards-compatibility shim — use ``import reasons`` instead."""
  from reasons import *  # noqa: F401,F403
  ```
- `pyproject.toml` explicitly ships both packages:
  ```toml
  [tool.setuptools]
  packages = ["reasons", "reasons_lib"]
  ```
- There are currently no tests that reference `reasons_lib` at all. The observation `find_reasons_lib_references_in_tests` returned `total_count: 0`.

So the new test should prevent `reasons_lib` from drifting from `reasons`: whenever a canonical module or public symbol exists under `reasons`, the corresponding `reasons_lib` import path/symbol should exist and re-export the same object.

The search for `"canonical"` did not reveal a canonical module registry. Its matches are about duplicate/canonical node IDs, e.g. `reasons/api.py:1314`, `reasons/cli.py:3263`, and a comment at `reasons/network.py:30`. Therefore the test likely needs to discover canonical modules dynamically rather than rely on an existing list.

## Suggested test shape

Add a test such as `tests/test_reasons_lib_compat.py`:

```python
import importlib
import pkgutil

import pytest

import reasons
import reasons_lib


def public_names(module):
    if hasattr(module, "__all__"):
        return set(module.__all__)
    return {name for name in dir(module) if not name.startswith("_")}


def canonical_module_names():
    def onerror(name):
        # Optional dependency missing; don't abort enumeration.
        pass

    for info in pkgutil.walk_packages(
        reasons.__path__, prefix="reasons.", onerror=onerror
    ):
        leaf = info.name.rsplit(".", 1)[-1]
        if not leaf.startswith("_"):
            yield info.name


@pytest.mark.parametrize("canonical_name", sorted(canonical_module_names()))
def test_reasons_lib_mirrors_canonical_module(canonical_name):
    try:
        canonical = importlib.import_module(canonical_name)
    except ModuleNotFoundError as exc:
        pytest.skip(f"{canonical_name} unavailable: {exc}")

    legacy_name = canonical_name.replace("reasons.", "reasons_lib.", 1)
    legacy = importlib.import_module(legacy_name)

    expected = public_names(canonical)
    actual = public_names(legacy)

    assert actual == expected, (
        f"{legacy_name} public symbols differ from {canonical_name}: "
        f"missing={expected - actual}, extra={actual - expected}"
    )

    for name in expected:
        assert getattr(legacy, name) is getattr(canonical, name), (
            f"{legacy_name}.{name} is not the same object as "
            f"{canonical_name}.{name}"
        )


def test_reasons_lib_top_level_exports_match_reasons():
    expected = public_names(reasons)
    actual = public_names(reasons_lib)

    assert actual == expected, (
        f"reasons_lib top-level symbols differ from reasons: "
        f"missing={expected - actual}, extra={actual - expected}"
    )

    for name in expected:
        assert getattr(reasons_lib, name) is getattr(reasons, name)
```

This test does three important things:

1. **Enumerates canonical modules dynamically** with `pkgutil.walk_packages` over `reasons.__path__`, so new modules under `reasons` are covered automatically.
2. **Checks import-path parity** by asserting that `importlib.import_module("reasons_lib.<module>")` succeeds for each canonical `reasons.<module>`.
3. **Checks public-symbol parity** by comparing names and, ideally, object identity. Identity ensures `reasons_lib` is re-exporting the canonical object rather than defining a divergent copy.

## Caveats from the observations

- There is no explicit `__all__` in the observed `reasons/__init__.py`. Because it imports `dataclass` and `field` at `reasons/__init__.py:3`, a fallback `dir()`-based public-name filter will include those names as “public.” The test may need to add or respect `__all__` to define the intended API precisely.
- The observations do not show a full directory listing of `reasons_lib`; only `reasons_lib/__init__.py` was read. If `reasons_lib` only contains `__init__.py`, then submodule import-path tests such as `import reasons_lib.api` will fail until per-module shims are added, or the test must be restricted to package-level exports.
- Optional dependencies in `pyproject.toml` such as `pg`, `mcp`, `api`, and `vertex` mean importing every canonical module may fail in a minimal test environment. The test should skip unavailable optional modules or use `pytest.importorskip`.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Backwards-compatibility shim that currently only performs `from reasons import *`.
- [file] `reasons/__init__.py` — Canonical top-level exports, including `Justification`, `Node`, and `Nogood`, and the current absence of `__all__`.
- [file] `pyproject.toml` — Packaging includes both `reasons` and `reasons_lib`, and optional dependencies affect module importability.
- [general] `reasons-lib-submodule-shims` — Determine whether `reasons_lib.api`, `reasons_lib.storage`, etc. exist or need to be added for import-path parity.
- [function] `pkgutil.walk_packages` — How to recursively enumerate modules while handling import errors from optional packages.

## Beliefs

- `reasons-lib-is-backwards-compat-shim` — `reasons_lib/__init__.py` is a 3-line shim whose second line is `from reasons import *`.
- `reasons-lib-currently-untested` — `find_reasons_lib_references_in_tests` found zero `reasons_lib` references in `tests/`.
- `reasons-init-defines-three-dataclasses` — `reasons/__init__.py` defines `Justification`, `Node`, and `Nogood`.
- `reasons-init-has-no-explicit-all` — The observed `reasons/__init__.py` content contains no `__all__`, so fallback public-name discovery includes imported names like `dataclass` and `field`.
- `optional-dependencies-can-fail-module-enumeration` — `pyproject.toml` declares optional dependencies such as `pg` and `mcp`, so importing every `reasons` module may require skip logic.
