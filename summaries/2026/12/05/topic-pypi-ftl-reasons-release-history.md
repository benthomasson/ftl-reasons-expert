---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Enumerate published versions on PyPI; this is the only artifact trail that preserves the pre- and post-`rms`→`reasons` compat surfaces.

## What the statement means

The repository is a **current snapshot**, not a complete release history. To understand the `rms` → `reasons` rename and all compatibility shims, you must enumerate every published version on PyPI and inspect each release artifact: sdists, wheels, metadata, package contents, and entry points.

That matters because the rename changed multiple public surfaces at once:

- distribution/project name
- importable package name
- CLI command name(s)
- console-script entry points
- backward-compat shim packages/modules

The current tree only shows the **post-rename** state.

## Evidence from the current tree

- `pyproject.toml:6` declares the current PyPI distribution name as `ftl-reasons`.
- `pyproject.toml:7` declares the current version as `0.59.0`.
- `pyproject.toml:27-28` declares current scripts `reasons` and `reasons-mcp`. There is no `rms` script in the current `pyproject.toml`.
- `pyproject.toml:31` includes both `reasons` and `reasons_lib` packages.
- `reasons_lib/__init__.py:1` says it is a “Backwards-compatibility shim — use `import reasons` instead.”
- Many other modules under `reasons_lib/` are also shims, e.g. `reasons_lib/api.py:1`, `reasons_lib/cli.py:1`, `reasons_lib/mcp_server.py:1`.
- `CLAUDE.md:24` says `reasons/` is importable as `import reasons` and is also aliased as `reasons_lib` for backwards compatibility.
- `CLAUDE.md:35` explicitly calls `reasons_lib/` a backwards-compat shim.
- `CHANGELOG.md:109-110` says version `0.3.0` renamed the project from `rms` to `reasons` and published it to PyPI as `ftl-reasons`.
- `CHANGELOG.md:115` says `0.2.0` added PyPI packaging.
- `CHANGELOG.md:136` says `0.1.0` already had a Python API layer at `reasons_lib.api`.

So the current codebase shows one important compat surface: `reasons_lib` exists as a shim over `reasons`. But it does **not** show the earlier released surfaces, such as whether `rms` was a console script, whether `rms` was an import package, whether `reasons_lib` was ever the primary package rather than a shim, or what the pre-0.3 PyPI distribution name was.

## Why PyPI versions are the artifact trail

The changelog is not a complete release record in this tree. The top changelog entry is `0.18.0`, while `pyproject.toml:7` says the current version is `0.59.0`. That means many published versions are not represented in the observed changelog.

PyPI release artifacts preserve what users actually installed:

- `METADATA` / `PKG-INFO`: project name, version, Python requirement, extras, dependencies.
- `entry_points.txt`: console scripts such as `rms`, `reasons`, `reasons-mcp`.
- wheel `RECORD` / `top_level.txt`: top-level packages such as `rms`, `reasons`, `reasons_lib`.
- sdist contents: `pyproject.toml`, `setup.py`, `setup.cfg`, package directories.
- per-version differences around `0.2.0` → `0.3.0` and later releases.

To enumerate them, query the PyPI JSON API for `ftl-reasons`, e.g. `https://pypi.org/pypi/ftl-reasons/json`, read the `releases` keys, sort them, download sdists/wheels, and inspect metadata and package contents. Also search for possible pre-rename distribution names, because the observations do **not** establish what PyPI project name was used for `0.1.0`/`0.2.0`; `CHANGELOG.md:110` only says `0.3.0` was published as `ftl-reasons`.

## What is missing from the observations

The observations do not include:

- an actual PyPI JSON response
- any downloaded wheel/sdist contents
- PyPI release dates, filenames, or version list
- the pre-0.3 PyPI distribution name
- historical `entry_points.txt` files
- historical package lists for `rms`, `reasons`, or `reasons_lib`

So we can explain the method and the reason, but we cannot truthfully list published versions from the given codebase alone.

## Topics to Explore

- [general] `pypi-json-api-ftl-reasons` — Fetch `https://pypi.org/pypi/ftl-reasons/json` to enumerate all published versions and artifact URLs.
- [diff] `0.2.0..0.3.0` — Compare pre- and post-rename wheels/sdists for package names, console scripts, and metadata.
- [file] `pyproject.toml` — Current post-rename surface: `ftl-reasons`, version `0.59.0`, scripts `reasons`/`reasons-mcp`, packages `reasons`/`reasons_lib`.
- [file] `reasons_lib/__init__.py` — Shows the current backward-compat shim direction: `reasons_lib` re-exports `reasons`.
- [general] `pypi-old-distribution-name` — Determine whether pre-0.3 releases were published as `rms`, `ftl-rms`, or another project name.

## Beliefs

- `ftl-reasons-current-version-is-0-59-0` — `pyproject.toml` declares distribution `ftl-reasons` at version `0.59.0` on lines 6-7.
- `reasons-lib-is-backward-compat-shim` — `reasons_lib/__init__.py:1` and other `reasons_lib/*.py` files re-export from `reasons` and identify themselves as backward-compatibility shims.
- `current-pyproject-declares-reasons-and-reasons-mcp-scripts` — `pyproject.toml:27-28` defines only `reasons` and `reasons-mcp` as project scripts.
- `changelog-lags-behind-pyproject-version` — The top changelog entry is `0.18.0`, while `pyproject.toml:7` declares `0.59.0`, so the observed changelog is not a complete release enumeration.
- `rms-to-reasons-rename-occurred-in-0-3-0` — `CHANGELOG.md:109-110` states that version `0.3.0` renamed the project from `rms` to `reasons` and published it to PyPI as `ftl-reasons`.
