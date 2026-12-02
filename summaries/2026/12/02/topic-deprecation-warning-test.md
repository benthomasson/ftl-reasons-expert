---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Sketch a `pytest` test that asserts `import reasons_lib` emits a `DeprecationWarning`, as the lowest-cost mitigation if the data says "keep the shim for one more minor"

The shim is currently just a wildcard re-export at `reasons_lib/__init__.py` line 1:

```python
from reasons import *  # noqa: F401,F403
```

There are no existing `DeprecationWarning`/`warnings.warn` matches, no existing tests referencing `reasons_lib`, and no `filterwarnings` configuration in `pyproject.toml`. That means the lowest-cost “keep the shim for one more minor” mitigation is:

1. Add a `DeprecationWarning` inside `reasons_lib/__init__.py` before the wildcard import.
2. Add one pytest test that forces the shim module to be imported and asserts the warning.

Example shim change:

```python
# reasons_lib/__init__.py
import warnings

warnings.warn(
    "reasons_lib is deprecated and will be removed in a future minor release; "
    "import from reasons instead",
    DeprecationWarning,
    stacklevel=2,
)

from reasons import *  # noqa: F401,F403
```

A lowest-cost pytest sketch, e.g. `tests/test_reasons_lib_deprecation.py`:

```python
import importlib
import sys

import pytest


def test_import_reasons_lib_emits_deprecation_warning(monkeypatch):
    # Module imports only execute once per interpreter. Remove any cached
    # reasons_lib so this test actually executes reasons_lib/__init__.py.
    monkeypatch.delitem(sys.modules, "reasons_lib", raising=False)

    with pytest.warns(DeprecationWarning, match=r"reasons_lib.*deprecated"):
        importlib.import_module("reasons_lib")
```

This depends on the warning message implemented in the shim. A broader `match=r"reasons_lib"` is less brittle if the exact wording is not finalized.

If import-order caching is a concern, use a fresh interpreter instead:

```python
import subprocess
import sys
import textwrap


def test_import_reasons_lib_emits_deprecation_warning_in_fresh_process():
    code = textwrap.dedent(
        """
        import warnings
        with warnings.catch_warnings(record=True) as caught:
            warnings.simplefilter("always")
            import reasons_lib
        assert any(
            issubclass(w.category, DeprecationWarning) and "reasons_lib" in str(w.message)
            for w in caught
        ), caught
        """
    )
    subprocess.run([sys.executable, "-c", code], check=True, text=True)
```

The observations do not include the desired removal version or final warning text, so the sketch uses a generic message and should be adjusted once the deprecation policy is decided.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The shim where the `DeprecationWarning` must be inserted before `from reasons import *`
- [file] `pyproject.toml` — Contains `testpaths = ["tests"]` and packages `reasons_lib`, but no `filterwarnings` config
- [function] `tests/conftest.py:pytest_configure` — Existing pytest configuration hook; useful if warning filters or markers need registration
- [general] `reasons-lib-removal-policy` — Decide the target minor release, warning message, and whether CI should turn this warning into an error

## Beliefs

- `reasons-lib-shim-reexports-reasons` — `reasons_lib/__init__.py` line 1 re-exports every public name from `reasons` via `from reasons import *`.
- `reasons-lib-has-no-current-warning` — No `DeprecationWarning` or `warnings.warn` usage exists in the observed codebase.
- `reasons-lib-has-no-existing-tests` — No test files or usages currently reference `reasons_lib`.
- `pyproject-ships-reasons-lib` — `[tool.setuptools] packages` includes both `reasons` and `reasons_lib`, so the shim is part of the distribution.
- `pytest-config-has-no-filterwarnings` — `[tool.pytest.ini_options]` sets `testpaths` but does not configure `filterwarnings`, so the test should assert warnings explicitly.
