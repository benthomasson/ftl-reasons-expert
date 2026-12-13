---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Compare where metadata lives for `pip install -e .` versus a normal wheel install.

# Where metadata lives: `pip install -e .` vs. a normal wheel install

There are two different “metadata” concepts in this codebase:

1. **Application/export metadata** built by `reasons/metadata.py:build_meta` — `schema_version`, `project_name`, `created_at`, `node_count`, `generator`, etc. This is stored in exported JSON, markdown frontmatter, and SQLite/PostgreSQL tables.
2. **Packaging/distribution metadata** generated from `pyproject.toml` — distribution name, version, dependencies, entry points, etc. This is what `importlib.metadata.version("ftl-reasons")` reads.

The install-mode question is about the second one.

## Short answer

Both modern editable installs and normal wheel installs put the **runtime distribution metadata** in a `.dist-info` directory in `site-packages`. The difference is whether the **package code** is copied into `site-packages` or remains in the source tree.

| Aspect | `pip install -e .` | Normal wheel install |
|---|---|---|
| Source of truth at build time | `pyproject.toml` `[project]` | `pyproject.toml` `[project]` |
| Runtime distribution metadata | `site-packages/ftl_reasons-0.59.0.dist-info/` | `site-packages/ftl_reasons-0.59.0.dist-info/` |
| Package code location | Stays in the project checkout; `site-packages` gets an editable finder / `.pth` hook | Copied into `site-packages/reasons/` and `site-packages/reasons_lib/` |
| Runtime use of `pyproject.toml` | None | None |
| `importlib.metadata.version("ftl-reasons")` | Reads the installed `.dist-info` | Reads the installed `.dist-info` |
| Updating version metadata | Requires re-running `pip install -e .` after changing `pyproject.toml` | Requires rebuilding/reinstalling the wheel |

## What `pyproject.toml` controls

`pyproject.toml` is the build-time source of truth:

- `[build-system]` lines 1–3 specify `setuptools>=68.0` and `setuptools.build_meta`.
- `[project]` lines 5–12 define `name = "ftl-reasons"` and `version = "0.59.0"`.
- `[project.optional-dependencies]` lines 14–24 become `Provides-Extra` / `Requires-Dist` metadata.
- `[project.scripts]` lines 26–28 become `entry_points.txt` entries such as `reasons` and `reasons-mcp`.
- `[tool.setuptools]` lines 30–31 declares `packages = ["reasons", "reasons_lib"]`.

That metadata is baked into the wheel’s `.dist-info` directory during build. It is not read from `pyproject.toml` at runtime.

## Normal wheel install

A normal install, for example `pip install .` or `pip install ftl_reasons-0.59.0-py3-none-any.whl`, builds or consumes a wheel containing:

```text
ftl_reasons-0.59.0.dist-info/
    METADATA
    entry_points.txt
    RECORD
    WHEEL
reasons/
reasons_lib/
```

When installed, both the package directories and the `.dist-info` directory are extracted into `site-packages`.

So `reasons/metadata.py:_get_generator` around lines 15–22:

```python
from importlib.metadata import version
v = version("ftl-reasons")
```

finds the installed distribution metadata in `site-packages/ftl_reasons-0.59.0.dist-info/METADATA`.

## Editable install

With modern pip + setuptools and this `pyproject.toml`, `pip install -e .` uses PEP 660 editable installs. It builds an editable wheel, but the wheel mainly contains:

- the `.dist-info` directory with generated metadata;
- an editable import hook, such as a `.pth` file or finder module, in `site-packages`;
- optionally `direct_url.json` pointing back to the source checkout.

The package code for `reasons` and `reasons_lib` is **not copied** into `site-packages`. Imports resolve back to the original checkout via the editable hook.

Runtime metadata still lives in `site-packages/ftl_reasons-0.59.0.dist-info/`. Therefore `importlib.metadata.version("ftl-reasons")` works the same way as in a normal wheel install, as long as the editable install’s `.dist-info` is present.

A key practical consequence: with an editable install, Python source changes are live immediately, but changes to `pyproject.toml`’s `version`, dependencies, or entry points are **not** live until you reinstall editable. The installed `.dist-info` metadata is a snapshot from install time.

## Legacy editable note

Older `setup.py develop`-style editable installs can leave `.egg-info` metadata in the source tree and an `.egg-link` in `site-packages`. This repo has no `setup.py`, uses `setuptools.build_meta`, and requires `setuptools>=68.0`, so the modern expectation is PEP 660 `.dist-info` metadata rather than source-tree `.egg-info`.

The `.gitignore` line 3 ignores `*.egg-info/`, which is consistent with generated packaging metadata being build artifacts rather than committed source.

## What is missing from the observations

The observations do not show the actual installed `site-packages` layout, the pip version, or the setuptools version in the active environment. Exact editable-shim filenames vary by setuptools version. However, the `pyproject.toml` build-backend and `setuptools>=68.0` requirement strongly indicate PEP 660 editable install behavior.

## Topics to Explore

- [file] `pyproject.toml` — Shows the build-time metadata source: name, version, dependencies, scripts, and package list.
- [function] `reasons/metadata.py:_get_generator` — Demonstrates runtime distribution metadata lookup via `importlib.metadata.version`.
- [general] `PEP 660 editable installs` — Explains how modern pip installs editable wheels, `.pth`/finder hooks, and `.dist-info` metadata.
- [file] `.gitignore` — Shows generated metadata paths like `*.egg-info/` are ignored as build artifacts.
- [function] `tests/test_metadata_extended.py:TestBuildMetaEdgeCases.test_generator_format` — Verifies the generator string format but only requires a non-empty version, so it tolerates the `"unknown"` fallback.

## Beliefs

- `pyproject-is-build-metadata-source-of-truth` — The `[project]` table in `pyproject.toml` defines the distribution name `ftl-reasons` and version `0.59.0` that are baked into installed `.dist-info` metadata.
- `runtime-version-lookup-uses-importlib-metadata` — `reasons/metadata.py:_get_generator` calls `importlib.metadata.version("ftl-reasons")` instead of reading `pyproject.toml` directly.
- `editable-install-keeps-code-in-source-tree` — A PEP 660 editable install leaves `reasons` and `reasons_lib` in the project checkout and installs an editable finder plus `.dist-info` metadata into `site-packages`.
- `wheel-install-copies-code-to-site-packages` — A normal wheel install copies `reasons` and `reasons_lib` into `site-packages` and places the `.dist-info` metadata alongside them.
- `missing-distribution-metadata-falls-back-to-unknown` — If `importlib.metadata.version("ftl-reasons")` raises, `_get_generator` returns `ftl-reasons/unknown`.
