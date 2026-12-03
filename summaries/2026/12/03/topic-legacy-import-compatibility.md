---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Test imports such as `import reasons_lib.api`, `from reasons_lib.cli import main`, and `import reasons_lib.mcp_server`.

## Summary

`reasons_lib` is a **backward-compatibility shim** for the newer `reasons` package. The observed package setup shows it is installed (`pyproject.toml` → `[tool.setuptools] packages = ["reasons", "reasons_lib"]`), but its implementation mostly re-exports names from `reasons`.

However, the gathered observations show **zero `reasons_lib` imports in tests** (`reasons_lib_imports_in_tests.total_count == 0`), so the three example imports are not actually present in the observed test snapshot. They are useful as compatibility-path examples, but based on the provided files they do not all resolve.

## What each import does

| Import | What Python resolves | Observed support |
|---|---|---|
| `import reasons_lib.api` | Loads `reasons_lib`, then looks for `reasons_lib/api.py` or `reasons_lib.api` submodule | **Not supported in observations.** No `reasons_lib/api.py` is shown. `reasons_lib/__init__.py` only does `from reasons import *`, which re-exports names from `reasons/__init__.py`, not submodules like `reasons.api`. |
| `from reasons_lib.cli import main` | Loads `reasons_lib.cli`, then imports `main` from it | **Likely supported.** `reasons_lib/cli.py` exists and does `from reasons.cli import *`. The canonical `main` is defined at `reasons/cli.py:3199`. Unless `reasons.cli` defines an `__all__` that excludes `main`, the star import exposes it as `reasons_lib.cli.main`. |
| `import reasons_lib.mcp_server` | Loads `reasons_lib`, then looks for `reasons_lib/mcp_server.py` or `reasons_lib.mcp_server` submodule | **Not supported in observations.** No `reasons_lib/mcp_server.py` is shown. The canonical MCP entry point is `reasons/mcp_server.py:main` at line 592, exposed as `reasons-mcp = "reasons.mcp_server:main"` in `pyproject.toml`. |

## Why `reasons_lib.cli` works but `reasons_lib.api` / `reasons_lib.mcp_server` do not

`reasons_lib/__init__.py` is just:

```python
"""Backwards-compatibility shim — use ``import reasons`` instead."""
from reasons import *  # noqa: F401,F403
```

That re-exports the public top-level objects from `reasons/__init__.py`, currently `Justification`, `Node`, and `Nogood`. It does **not** import submodules such as `reasons.cli`, `reasons.api`, or `reasons.mcp_server`.

For `reasons_lib.cli`, there is an explicit shim file, `reasons_lib/cli.py`, which does:

```python
from reasons.cli import *
```

So `from reasons_lib.cli import main` reaches the real `main` from `reasons/cli.py:3199` through a star import.

For `reasons_lib.api` and `reasons_lib.mcp_server`, there is no equivalent shim file in the observations. Python does not automatically map `reasons_lib.mcp_server` to `reasons.mcp_server` just because the package is named similarly. Those imports would raise `ModuleNotFoundError` unless the missing shim files exist outside the gathered snapshot.

## Test / packaging context

- `pyproject.toml` declares console scripts pointing at the canonical package, not the shim:

  ```toml
  reasons = "reasons.cli:main"
  reasons-mcp = "reasons.mcp_server:main"
  ```

- `tests/conftest.py` uses the canonical package directly for PostgreSQL tests:

  ```python
  from reasons.pg import PgApi
  ```

  inside the `pg_api` fixture, not `reasons_lib.pg`.

- Pytest is configured with `testpaths = ["tests"]`, and `conftest.py` does not manipulate `sys.path`. Imports resolve via the installed package or the repository root being importable.

If the test suite truly contains imports like `import reasons_lib.api` or `import reasons_lib.mcp_server`, they would need corresponding shim files in `reasons_lib/`. The gathered observations do not show those files, so those imports are compatibility gaps in this snapshot.

## Topics to Explore

- [file] `reasons_lib/cli.py` — Shows the exact star-import shim that likely re-exports `main`.
- [file] `reasons/cli.py` — Contains the canonical `main` at line 3199 and the real CLI implementation.
- [file] `reasons/mcp_server.py` — Contains the canonical MCP `main` at line 592.
- [general] `backward-compatibility-shims` — Determine whether `reasons_lib.api` and `reasons_lib.mcp_server` should exist for old import paths.
- [file] `tests/conftest.py` — Shows the observed test import style using `reasons.pg` directly.

## Beliefs

- `reasons-lib-is-backward-compat-shim` — `reasons_lib/__init__.py` re-exports top-level names from `reasons` and documents `import reasons` as the preferred path.
- `pyproject-entry-points-use-reasons-not-reasons-lib` — Console scripts target `reasons.cli:main` and `reasons.mcp_server:main`, not `reasons_lib`.
- `reasons-lib-cli-forwards-main-via-star-import` — `reasons_lib/cli.py` imports `*` from `reasons.cli`, exposing `main` unless `__all__` excludes it.
- `no-reasons-lib-api-or-mcp-server-shim-observed` — The gathered observations contain no `reasons_lib/api.py` or `reasons_lib/mcp_server.py`.
- `observed-tests-do-not-import-reasons-lib` — The `reasons_lib` pattern has zero matches in the observed tests.
