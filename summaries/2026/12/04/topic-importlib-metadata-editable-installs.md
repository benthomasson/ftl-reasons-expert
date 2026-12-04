---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: How editable installs expose package metadata and why the current code has no editable-specific branch

## How editable installs expose package metadata

Editable installs change **where the package code is imported from**, not how the installed distribution is registered.

With a modern PEP 660 editable install such as `pip install -e .`, `pip` asks the declared build backend to create an editable install. Here the backend is setuptools:

- `pyproject.toml:1-2` declares `setuptools>=68.0` and `setuptools.build_meta`
- `pyproject.toml:5` declares the distribution name: `ftl-reasons`
- `pyproject.toml:6` declares the version: `0.59.0`

The editable install typically creates:

1. An editable import mechanism, such as a `.pth` file or import finder, that points `import reasons` at the source tree.
2. A normal installed distribution metadata directory in `site-packages`, e.g. `ftl_reasons-0.59.0.dist-info/`, containing `METADATA` with the distribution name and version.

`importlib.metadata.version("ftl-reasons")` does **not** need to import `reasons` or inspect `reasons.__file__`. It searches installed distribution metadata on `sys.path` for a matching `*.dist-info` or legacy `*.egg-info` entry. Therefore it works the same for:

- a normal wheel install,
- an editable source install,
- possibly a legacy `setup.py develop` egg-link/egg-info install.

The important point is that editable installs still expose the same distribution metadata API. The only difference is how package modules are located.

## Why the current code has no editable-specific branch

The code reads distribution metadata only through `importlib.metadata.version(...)`.

In `reasons/metadata.py:13-20`, `_get_generator()` does:

```python
try:
    from importlib.metadata import version
    v = version("ftl-reasons")
except Exception:
    v = "unknown"
return f"ftl-reasons/{v}"
```

This uses the distribution name `"ftl-reasons"`, which matches `pyproject.toml:5`. It does not ask whether the install is editable, does not inspect `.dist-info`, `.egg-info`, `.pth`, or `reasons.__file__`, and does not read `pyproject.toml` at runtime.

The same pattern appears in `reasons/cli.py:13`:

```python
from importlib.metadata import version as _pkg_version
```

The compatibility shim `reasons_lib/metadata.py:2` only re-exports from `reasons.metadata`, so it introduces no separate metadata logic.

The search results also confirm there is no editable-specific branching. The only matches for `editable|importlib.metadata|metadata.version|distribution(|dist-info|egg-info|__version__` are:

- `reasons/metadata.py:17` — `from importlib.metadata import version`
- `reasons/cli.py:13` — `from importlib.metadata import version as _pkg_version`

There is no `__version__` constant in `reasons/__init__.py`, and no code detects editable mode.

That is intentional. Since the only install-dependent value being consumed is the distribution version, and `importlib.metadata` already abstracts over editable vs non-editable installs, an editable-specific branch would be redundant. A branch could also become less accurate if it tried to read `pyproject.toml` directly instead of asking the installed distribution metadata.

The fallback matters too: if the project is run from a source checkout without being installed, `_get_generator()` returns `"ftl-reasons/unknown"` rather than failing. The tests tolerate this shape: `tests/test_metadata.py:TestBuildMeta.test_basic_fields` checks for the `"ftl-reasons/"` prefix, and `tests/test_metadata_extended.py:TestBuildMetaEdgeCases.test_generator_format` checks that the version component is non-empty. Under an editable install, that component should be `0.59.0`.

One caveat: the observations do not include the actual `site-packages` contents or the CI/install command, so we cannot verify whether this environment uses PEP 660 `.pth`/finder metadata or a legacy egg-info path. However, both mechanisms expose metadata through the same `importlib.metadata` lookup used here.

## Topics to Explore

- [file] `pyproject.toml` — Declares the distribution name, version, and setuptools backend that editable installs rely on.
- [function] `reasons/metadata.py:_get_generator` — The single place where runtime distribution version is resolved and fallback behavior is defined.
- [file] `tests/test_metadata_extended.py` — Contains generator-format assertions that exercise both real version metadata and the `unknown` fallback.
- [general] `pep-660-editable-installs` — Explains how modern editable installs create `.pth`/finder files and accompanying `.dist-info` metadata.
- [general] `importlib-metadata-resolution` — Explains how `importlib.metadata` discovers dist-info/egg-info on `sys.path` and normalizes distribution names.

## Beliefs

- `editable-installs-expose-distribution-metadata` — Editable installs still create installed distribution metadata that `importlib.metadata.version` can query.
- `metadata-generator-requires-installed-distribution` — `_get_generator()` returns `ftl-reasons/unknown` when `importlib.metadata.version("ftl-reasons")` raises, so a real version requires installed distribution metadata.
- `metadata-module-has-no-editable-branch` — The codebase has no editable/dist-info/egg-info/`__version__` branch; only `importlib.metadata.version` calls exist in `reasons/metadata.py` and `reasons/cli.py`.
- `ftl-reasons-name-maps-to-pyproject-project-name` — The distribution name queried by `importlib.metadata` matches `[project].name` in `pyproject.toml`.
- `reasons-lib-metadata-is-shim` — `reasons_lib/metadata.py` only re-exports `reasons.metadata`, so it cannot introduce separate metadata logic.
