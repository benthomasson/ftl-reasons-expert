---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Check whether tests cover old `reasons_lib` import paths.

## Explanation

The check for old `reasons_lib` import paths is based on searching the test suite for the pattern `reasons_lib`:

- `old_imports_in_tests.matches` is `[]`
- `old_imports_in_tests.total_count` is `0`

That means no test file in the observed test suite imports from the old compatibility namespace. The shared fixture file confirms the tests use the new namespace instead: `tests/conftest.py:49` defines `pg_api`, and `tests/conftest.py:54` imports `PgApi` with:

```python
from reasons.pg import PgApi
```

There is no `reasons_lib` import in `tests/conftest.py`. Since `pyproject.toml:34` sets `testpaths = ["tests"]`, this is the intended test scope.

The old compatibility modules do exist:

- `reasons_lib/__init__.py:2` contains `from reasons import *`
- `reasons_lib/api.py:2` contains `from reasons.api import *`

They are also still packaged: `pyproject.toml:31` includes `"reasons_lib"` in `[tool.setuptools] packages`. However, because no test imports `reasons_lib` or any old submodule such as `reasons_lib.api`, the shim lines are not executed by the test suite. The repo-wide old-import search also reports zero `reasons_lib` import matches.

**Conclusion:** tests do not cover old `reasons_lib` import paths. To cover them, the suite would need tests that import `reasons_lib` and `reasons_lib.api` — or other old submodules — and assert that they expose the same API as `reasons` and `reasons.api`. The observations do not include a coverage report, but the zero import matches are sufficient to conclude there is no direct test coverage of the compatibility shims.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Backward-compatibility shim re-exporting `reasons`; inspect which symbols it exposes.
- [file] `reasons_lib/api.py` — Old `reasons_lib.api` shim; verify it matches `reasons.api`.
- [general] `backward-compatibility-tests` — Add or locate tests that import deprecated paths and assert API parity.
- [file] `pyproject.toml` — Packaging still includes `reasons_lib` at line 31; check whether the shim should remain shipped.
- [function] `tests/conftest.py:pg_api` — Shared fixture imports `reasons.pg` at line 54, showing tests use the new namespace.

## Beliefs

- `tests-do-not-import-reasons-lib` — The observed test search for `reasons_lib` imports returns zero matches.
- `tests-use-new-reasons-namespace` — `tests/conftest.py:54` imports `PgApi` via `from reasons.pg import PgApi`, not via `reasons_lib`.
- `reasons-lib-is-packaged-but-untested` — `pyproject.toml:31` includes `reasons_lib` in the package list, while no observed test imports it.
- `reasons-lib-init-reexports-reasons` — `reasons_lib/__init__.py:2` executes `from reasons import *`.
- `reasons-lib-api-reexports-reasons-api` — `reasons_lib/api.py:2` executes `from reasons.api import *`.
