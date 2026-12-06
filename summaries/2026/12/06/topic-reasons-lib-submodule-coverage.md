---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Whether `reasons_lib/api.py`, `cli.py`, etc. exist determines if `from reasons_lib.api import ...` (advertised in `CHANGELOG.md:136`) still works.

## Explanation

`from reasons_lib.api import ...` succeeds only if two separate things are true:

1. **Module path resolution:** Python can import the module `reasons_lib.api`.
2. **Symbol resolution:** The requested name(s) are actually bound in that module.

For the first point, the file that matters is `reasons_lib/api.py`, not `reasons_lib/cli.py` or other sibling modules. The observations show:

- `reasons_lib/api.py` exists and line 1 is:
  ```python
  from reasons.api import *  # noqa: F401,F403
  ```
- `reasons_lib/__init__.py` exists and line 1 is:
  ```python
  from reasons import *  # noqa: F401,F403
  ```
- `pyproject.toml:31` packages both `reasons` and `reasons_lib`:
  ```toml
  packages = ["reasons", "reasons_lib"]
  ```
- `CLAUDE.md:35` describes `reasons_lib/` as a “backwards-compat shim — re-exports from reasons/”.
- `CHANGELOG.md:136` advertises the Python API layer as `reasons_lib.api`.

So, for the import path itself, `reasons_lib/api.py` existing is relevant and observed. `reasons_lib/cli.py`, `mcp_server.py`, etc. are irrelevant to `from reasons_lib.api import ...` unless `reasons_lib/__init__.py` imported them, and the observed `__init__.py` does not. The observed `pyproject.toml` entry points also point to `reasons.cli:main` and `reasons.mcp_server:main`, not `reasons_lib.cli`.

However, `reasons_lib/api.py` existing is **not sufficient by itself** to guarantee that every symbol import works. The shim immediately imports from `reasons.api`:

```python
from reasons.api import *
```

That means:

- `reasons.api` must exist and be importable.
- The name being imported must be exported by `reasons.api`.
- Because this is a `*` import, only public names are re-exported, unless `reasons.api` defines `__all__`.

The observations do not include `reasons/api.py` itself, so we cannot verify exactly which symbols are re-exported. The test file `tests/test_api.py` imports `from reasons import api`, but it does not directly test `from reasons_lib.api import ...`.

**Conclusion:** Based on the observed files, `from reasons_lib.api import ...` should still work as a backwards-compatible shim for whatever `reasons.api` exports. Its success is not determined by whether `reasons_lib/cli.py` etc. exist. To prove full compatibility, inspect `reasons/api.py` and add a direct import test for `reasons_lib.api`.

## Topics to Explore

- [file] `reasons/api.py` — Confirm the real API module exists, inspect its public symbols, and check whether it defines `__all__`.
- [file] `reasons_lib/api.py` — Verify the full shim content and whether it adds any aliases beyond the observed `from reasons.api import *`.
- [general] `compatibility-import-test` — Add or run a test importing expected names directly from `reasons_lib.api`, e.g. `from reasons_lib.api import add_node`.
- [file] `pyproject.toml` — Confirm built wheels/sdists include `reasons_lib/api.py` and that console scripts intentionally target `reasons.cli`, not `reasons_lib.cli`.
- [general] `reasons-lib-backcompat-history` — Explore when the `reasons_lib` shim was introduced and whether compatibility is promised beyond `reasons_lib.api`.

## Beliefs

- `reasons-lib-api-requires-reasons-api` — `reasons_lib/api.py:1` imports `*` from `reasons.api`, so the shim cannot import if `reasons.api` is missing or broken.
- `reasons-lib-api-is-a-backwards-compat-shim` — `reasons_lib/api.py` is a re-export shim, not an independent API implementation.
- `reasons-lib-package-contains-api-shim` — `pyproject.toml:31` includes `reasons_lib` in `tool.setuptools.packages`, and that package contains `api.py`.
- `reasons-lib-init-does-not-depend-on-cli` — `reasons_lib/__init__.py:1` imports only from `reasons`, so `reasons_lib/cli.py` existence does not affect `reasons_lib.api` import.
- `changelog-advertises-reasons-lib-api` — `CHANGELOG.md:136` documents `reasons_lib.api` as the Python API layer returning dicts.
