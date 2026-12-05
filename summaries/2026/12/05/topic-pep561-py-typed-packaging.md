---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Understand how `py.typed` affects installed-package type checking and how it must be included in wheels.

# How `py.typed` affects installed-package type checking

`py.typed` is a PEP 561 marker file for static type checkers such as mypy and pyright. It has no runtime effect. Its purpose is to tell a type checker:

> This installed package ships its own type information, so you may use its inline annotations or included stubs instead of treating the package as untyped.

For an installed package, type checkers generally look for a marker at the package root, for example:

```text
site-packages/reasons_lib/py.typed
```

If that marker is absent from the installed wheel, a downstream type checker may treat `reasons_lib` as untyped and skip or suppress its inline annotations. This is different from working inside the source tree: local source is usually analyzed regardless, but installed-package analysis is gated by `py.typed`.

## What this repository currently shows

The repository does **not** currently appear to ship or configure a `py.typed` marker:

- Search for `py\.typed` across the repository returned `0` matches.
- The observed `reasons_lib` directory contains 33 entries, including files such as `reasons_lib/__init__.py` and `reasons_lib/api.py`, but no `reasons_lib/py.typed`.
- `pyproject.toml` has `[tool.setuptools]` at line 30 and `packages = ["reasons", "reasons_lib"]` at line 31.
- `pyproject.toml` does **not** show a `[tool.setuptools.package-data]` section for `py.typed`.
- The build backend is setuptools via `requires = ["setuptools>=68.0"]` at line 2 and `build-backend = "setuptools.build_meta"` at line 3.

So, as observed, an installed wheel for `ftl-reasons` would not be recognized as PEP 561 typed by downstream type checkers. Even though `reasons_lib` contains many modules, those inline annotations will not be trusted for installed-package analysis without the marker in the wheel.

## How it must be included in a wheel

The marker must be placed inside the package directory that consumers import:

```text
reasons_lib/py.typed
```

If `reasons` is also a typed public package, it would need:

```text
reasons/py.typed
```

Then the build configuration must include it as package data. With this setuptools layout, a minimal explicit addition to `pyproject.toml` would be:

```toml
[tool.setuptools.package-data]
reasons_lib = ["py.typed"]
```

If both packages are typed:

```toml
[tool.setuptools.package-data]
reasons = ["py.typed"]
reasons_lib = ["py.typed"]
```

`[tool.setuptools] packages = [...]` at line 31 selects Python packages to install, but it is safer to explicitly declare `py.typed` as package data. Recent setuptools versions may auto-include `py.typed`, but this project’s floor is `setuptools>=68.0` at line 2, so relying on newer implicit behavior is fragile unless the setuptools floor is raised or verified in CI.

After adding the marker and package-data entry, build a wheel and verify the marker is actually inside it:

```bash
python -m build
unzip -l dist/*.whl | grep py.typed
```

You can also verify from an installed environment:

```python
from importlib.resources import files
print(files("reasons_lib").joinpath("py.typed").is_file())
```

The key packaging point: including `py.typed` in the source tree or sdist is not enough. It must survive into the **wheel**, because that is what users install into `site-packages`.

## Topics to Explore

- [file] `pyproject.toml` — Add or verify `[tool.setuptools.package-data]` for `reasons_lib/py.typed`.
- [file] `reasons_lib/api.py` — Inspect the public API annotations that downstream type checkers would gain access to after shipping `py.typed`.
- [general] `pep-561` — Learn the exact marker semantics, including inline types versus stub packages and `partial` markers.
- [general] `wheel-inspection` — Build the wheel and verify `reasons_lib/py.typed` is present inside the archive and after installation.
- [file] `.github/workflows/tests.yml` — Consider adding a CI assertion that the built wheel contains `py.typed`.

## Beliefs

- `reasons-lib-layout-lacks-py-typed` — The observed `reasons_lib` directory has 33 entries and none is `py.typed`; repository search for `py.typed` returns 0 matches.
- `pyproject-does-not-declare-py-typed-package-data` — `pyproject.toml` configures `[tool.setuptools]` at line 30 and `packages` at line 31, but contains no `package-data` entry for `py.typed`.
- `py-typed-enables-installed-package-type-analysis` — A downstream PEP 561-aware type checker will only trust installed `reasons_lib` inline annotations if `reasons_lib/py.typed` is present in the installed wheel.
- `build-backend-is-setuptools` — `pyproject.toml` lines 2–3 require `setuptools>=68.0` and use `setuptools.build_meta`.
- `no-type-checking-docs-found` — The observed documentation search found no `py.typed`, `mypy`, `pyright`, or `typing` references.
