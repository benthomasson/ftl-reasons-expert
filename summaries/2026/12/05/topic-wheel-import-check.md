---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Build/install the package and run `import reasons_lib.api` and `import reasons_lib.network` to verify runtime packaging.

The goal is to prove that the built distribution, when installed outside the source tree, can resolve the compatibility package `reasons_lib` and its `api` / `network` submodules. This matters because the import can work in a checkout while still failing from a wheel if packaging is incomplete.

## Why this check should exercise the right things

- `pyproject.toml:31` explicitly packages both top-level packages:  
  `packages = ["reasons", "reasons_lib"]`
- The distribution name is `ftl-reasons` (`pyproject.toml:6`), but the compatibility import package is `reasons_lib`. This is also why the README says `pip install ftl-reasons` at `README.md:20`.
- `reasons_lib/__init__.py:2` does `from reasons import *`, so importing any `reasons_lib` submodule also executes the parent package import and requires `reasons` to be installed.
- `reasons_lib/api.py:2` does `from reasons.api import *`.
- `reasons_lib/network.py:2` does `from reasons.network import *`.

So `import reasons_lib.api` and `import reasons_lib.network` are meaningful smoke tests: they verify that the wheel contains `reasons_lib`, its shim modules, and the target `reasons.api` / `reasons.network` modules.

## Build/install/run procedure

Use a clean environment and run the import check from outside the repo so the local source tree cannot shadow the installed wheel.

```bash
python -m venv .venv
. .venv/bin/activate          # Windows: .venv\Scripts\activate
python -m pip install --upgrade pip build

python -m build
python -m pip install --force-reinstall dist/ftl_reasons-0.59.0-*.whl

cd /tmp
python -I -c "import reasons_lib.api; import reasons_lib.network; print('runtime packaging OK')"
```

Notes:

- `python -I` helps avoid importing from the current working directory.
- If you use `pip install -e .`, that is an editable install and is not a strong runtime-packaging check.
- If `reasons.api` imports an optional dependency at module import time, install the corresponding extra from `pyproject.toml:14-24`, for example an API-related extra, before running the smoke test.
- The `reasons` and `reasons-mcp` console scripts are declared at `pyproject.toml:26-28`, but these imports do not test the CLI entry points.

## What is verified and what is not

Verified by this procedure:

- The wheel installs both `reasons` and `reasons_lib`.
- `reasons_lib/api.py` and `reasons_lib/network.py` are present in the installed package.
- Their imports of `reasons.api` and `reasons.network` resolve at runtime.

Not verified by the observations:

- The contents of `reasons/api.py` and `reasons/network.py` are not shown, so we cannot confirm what they export.
- The observed CI workflow search returned no packaging/import smoke-test matches, so this check is manual unless added elsewhere.
- The import check does not verify API compatibility beyond importability; `from ... import *` only proves module loading and re-export, not full behavioral parity.

## Topics to Explore

- [file] `reasons/api.py` — Confirm the target module exists and inspect what public names it exports to the `reasons_lib.api` shim.
- [file] `reasons/network.py` — Confirm the target module exists and whether it imports optional runtime dependencies.
- [file] `pyproject.toml` — Review package inclusion, extras, and entry-point declarations that affect install behavior.
- [general] `wheel-content-check` — Inspect the built wheel contents to confirm `reasons_lib/api.py`, `reasons_lib/network.py`, and the `reasons` modules are present.
- [general] `clean-venv-import-smoke-test` — Add an automated post-install import smoke test outside the source tree.

## Beliefs

- `distribution-name-is-ftl-reasons` — The distribution name is `ftl-reasons`, while the compatibility import package is `reasons_lib`.
- `reasons-lib-requires-reasons-package` — `reasons_lib/__init__.py:2` imports from `reasons`, so importing any `reasons_lib` submodule requires the `reasons` package to be installed.
- `reasons-lib-api-shim-imports-reasons-api` — `reasons_lib/api.py:2` re-exports from `reasons.api`.
- `reasons-lib-network-shim-imports-reasons-network` — `reasons_lib/network.py:2` re-exports from `reasons.network`.
- `pyproject-packages-include-reasons-and-reasons-lib` — `pyproject.toml:31` explicitly lists `reasons` and `reasons_lib` as packaged top-level packages.
