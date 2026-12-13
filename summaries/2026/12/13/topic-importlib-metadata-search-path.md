---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Understand why `version('ftl-reasons')` depends on `sys.path` and generated `.dist-info`/`.egg-info` directories.

## Why `version('ftl-reasons')` depends on `sys.path` and generated `.dist-info` / `.egg-info` directories

### The mechanism

`importlib.metadata.version("ftl-reasons")` is **not** a function that reads `pyproject.toml`. It is a function that looks up an **installed distribution** on disk. Under the hood it walks `sys.path` (the same sequence of directories Python uses to find importable modules), and for each entry it looks for directories whose names match the normalized distribution name:

- `*.dist-info/` — produced by `pip install` (wheels) and by PEP 660 editable installs
- `*.egg-info/` — produced by legacy `setup.py`/`pip install -e .`

The version returned comes from `METADATA` (in `.dist-info/`) or `PKG-INFO` (in `.egg-info/`), not from the `[project]` table in `pyproject.toml`.

### Walk-through of this repo

1. **The only runtime version source is `importlib.metadata`.** In `reasons/metadata.py:17-18`:
   ```python
   from importlib.metadata import version
   v = version("ftl-reasons")
   ```
   That `v` is then interpolated into the generator string at line 21 (`return f"ftl-reasons/{v}"`), which tests like `tests/test_metadata.py:22`, `tests/test_metadata_extended.py:55`, and `tests/test_export_card.py:107` assert on (`startswith("ftl-reasons/")` — deliberately not an exact version, because the installed version can differ).

2. **The CLI has a second consumer.** In `reasons/cli.py:13`:
   ```python
   from importlib.metadata import version as _pkg_version
   ```
   and line 3395 uses it for `--version`.

3. **`pyproject.toml` is the source of truth at build time only.** Line 5 declares `version = "0.59.0"`, but setuptools only propagates that into `.dist-info/METADATA` (or `.egg-info/PKG-INFO`) when the project is built/installed. At runtime, editing `pyproject.toml` alone will not change what `version("ftl-reasons")` returns — only a re-install (or re-generating the egg-info) will.

4. **No code compensates for missing metadata.** The `find_packaging_metadata_references` scan for `dist-info|egg-info|sys.path` returned **no matches**, so `reasons/metadata.py` and `reasons/cli.py` do not manipulate search paths or provide a fallback. They rely entirely on the ambient environment:
   - Running the source tree **without installing** it (no `.dist-info` / `.egg-info` on `sys.path`) makes `version("ftl-reasons")` raise `PackageNotFoundError`, which then propagates out of `generator_string()` and the `--version` action.
   - Running from a checkout where an **editable install** has placed an `.egg-info` (legacy `pip install -e .`) or a `.dist-info` plus an `__editable__` finder (modern PEP 660) makes the lookup succeed — but the returned version is whatever was written at install time, not whatever is currently in `pyproject.toml`.
   - If two copies exist on different `sys.path` entries (e.g., a stale site-packages install plus a fresh editable install), **the first match in `sys.path` order wins**, so the reported version depends on ordering, not just presence.

5. **Name normalization matters.** `importlib.metadata` normalizes `ftl-reasons` to `ftl_reasons` when matching directory names, so the on-disk directory you need is `ftl_reasons-0.59.0.dist-info/` (or `.egg-info`). A differently named directory (e.g., `ftl-reasons.dist-info/`) won't be found.

### What this means in practice

- The value of `version("ftl-reasons")` answers "what distribution metadata is visible on `sys.path` right now?", not "what is the version in the repository?" — which is why the tests are assertion-light (`startswith`, not equality).
- Tests that depend on the exact version (e.g., round-tripping a card and checking the generator string) become environment-sensitive: they pass under `pip install -e .` but fail when the source tree is put on `sys.path` without installing it, or when a stale installation shadows the editable one.
- Any code path that produces `ftl-reasons/<version>` in output — the generator string in `reasons/metadata.py:21`, the CLI `--version` in `reasons/cli.py:3395` — will fail loudly if no `.dist-info`/`.egg-info` for `ftl-reasons` is reachable on `sys.path`.

### What the observations do not show

- The full body of the function containing `metadata.py:18` (lines 14–22 are only partially shown), so a possible fallback (e.g., a `try/except PackageNotFoundError`) can't be ruled out from the visible fragments alone.
- The install method used in CI/`tox.ini`/`Makefile` / `[tool.setuptools]` customization (e.g., whether `.dist-info` is generated, whether `.egg-info` is committed). The scan would suggest neither `.egg-info` nor `.dist-info` is committed, but the "no matches" result is only about source text, not about untracked/generated directories.

## Topics to Explore

- [file] `reasons/metadata.py` — Read the full `generator_string`/metadata builder to confirm whether any `PackageNotFoundError` fallback exists around line 18
- [general] `importlib-metadata-lookup` — Understand how `importlib.metadata` walks `sys.path` and which directory names (`.dist-info` vs `.egg-info`) it accepts in your Python version
- [file] `pyproject.toml` — See the setuptools configuration that determines what gets written into `.dist-info`/`.egg-info` at build time
- [general] `editable-install-modes` — Compare PEP 660 `.dist-info` editable installs with legacy `.egg-info` installs, since they place metadata differently on `sys.path`
- [file] `tests/test_metadata_extended.py` — See why the assertions use `startswith("ftl-reasons/")` instead of pinning an exact version string

## Beliefs

- `ftl-reasons-version-reads-installed-metadata` — `version("ftl-reasons")` reads `Version:` from an installed `.dist-info/METADATA` or `.egg-info/PKG-INFO`, not from `pyproject.toml`.
- `pyproject-version-requires-install-to-be-visible` — Editing `version = "0.59.0"` in `pyproject.toml` has no effect on `version("ftl-reasons")` until the project is rebuilt/reinstalled to refresh its distribution metadata.
- `metadata-lookup-depends-on-sys-path-order` — If multiple `ftl_reasons-*.dist-info`/`.egg-info` directories exist on different `sys.path` entries, the first one encountered wins.
- `package-name-lookup-normalizes-underscores` — `importlib.metadata` matches the distribution name after PEP 503-style normalization, so `ftl-reasons` is found via directories named `ftl_reasons-*`.
- `missing-distribution-metadata-causes-package-not-found-error` — If no matching metadata directory is on `sys.path`, `version("ftl-reasons")` raises `importlib.metadata.PackageNotFoundError`, which propagates through `generator_string` and the CLI `--version` action.
- `metadata-module-has-no-path-fallback` — `reasons/metadata.py` and `reasons/cli.py` do not manipulate `sys.path` or supply a fallback version; the scan for `dist-info|egg-info|sys.path` found zero matches in the codebase.
