---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Inspect built wheels/sdists for `ftl-reasons` to confirm what `reasons_lib` files actually ship and whether submodules like `reasons_lib.api` exist.

## What the observations tell us

The direct inspection of built wheels/sdists **cannot be completed from the provided observations**: there is no `dist/` or `build/` directory in the root listing, and the CI workflow grep found no `python -m build`, `pip wheel`, `sdist`, `wheel`, or `dist/` commands in `.github/workflows/tests.yml`.

However, the packaging configuration strongly indicates what *would* ship if `ftl-reasons` were built from this source tree.

Key observations:

- `pyproject.toml:6` sets the distribution name to `ftl-reasons`.
- `pyproject.toml:31` explicitly configures setuptools packages:

  ```toml
  [tool.setuptools]
  packages = ["reasons", "reasons_lib"]
  ```

- The source tree contains `reasons_lib/__init__.py` and `reasons_lib/api.py`.
- `reasons_lib/__init__.py:2` is a compatibility shim:

  ```python
  from reasons import *  # noqa: F401,F403
  ```

- `reasons_lib/api.py:2` is also a compatibility shim:

  ```python
  from reasons.api import *  # noqa: F401,F403
  ```

Because `reasons_lib` is explicitly listed as a setuptools package and contains an `__init__.py`, setuptools should treat it as a package and include its Python modules in the wheel/sdist. `reasons_lib/api.py` is a module inside that package, so it should ship as `reasons_lib/api.py` and be importable as `reasons_lib.api`.

In other words, based on `pyproject.toml:31`, a wheel built from this tree should contain both:

```text
reasons_lib/__init__.py
reasons_lib/api.py
```

along with the other `reasons_lib/*.py` modules.

This is a strong inference from the packaging config and source tree, but it is **not an actual artifact inspection**. To confirm it, build and list the archive contents:

```bash
python -m build
unzip -l dist/*.whl | grep reasons_lib
tar tzf dist/*.tar.gz | grep reasons_lib
```

If the wheel contains only `reasons_lib/__init__.py` but not `reasons_lib/api.py`, then the build did not come from this exact source/config or something else is overriding package contents.

## Topics to Explore

- [file] `pyproject.toml` — Contains the explicit `tool.setuptools.packages` list that determines which top-level packages are included in wheels/sdists.
- [file] `reasons_lib/__init__.py` — Compatibility shim that re-exports `reasons`; verify its import behavior in an installed wheel.
- [file] `reasons_lib/api.py` — Compatibility shim for `reasons.api`; confirm it appears in the built wheel/sdist listing.
- [repo] `ftl-reasons` — The source repository; build artifacts must be produced from it before direct archive inspection is possible.
- [general] `setuptools-package-inclusion` — Understand how explicit `packages = [...]` differs from package discovery for modules versus subpackages.

## Beliefs

- `pyproject-packages-include-reasons-lib` — `pyproject.toml:31` explicitly lists `reasons_lib` in `tool.setuptools.packages`.
- `reasons-lib-is-a-package` — `reasons_lib/__init__.py` exists, so `reasons_lib` is a Python package in the source tree.
- `reasons-lib-api-is-a-module` — `reasons_lib/api.py` exists as a module inside the `reasons_lib` package.
- `reasons-lib-api-re-exports-reasons-api` — `reasons_lib/api.py:2` performs `from reasons.api import *`.
- `no-build-artifacts-observed` — The root listing contains no `dist/` or `build/` directory, and the CI workflow grep found no build commands.
