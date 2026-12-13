---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Explains how `importlib.metadata` discovers dist-info/egg-info on `sys.path` and normalizes distribution names.

# How `importlib.metadata` Finds Dist-Info/Egg-Info and Normalizes Names

## Scope note first

The codebase only shows **callers** of `importlib.metadata`. The discovery and normalization machinery itself lives in CPython's `importlib/metadata` module, which is not part of the observed files. So the first half below describes what the repository proves; the second half explains the stdlib behavior those calls invoke, clearly separated so you know which claims are code-backed.

## What the code actually does

### 1. Two call sites, one distribution name

- `reasons/metadata.py:17` — inside `_get_generator()`, the module does a lazy `from importlib.metadata import version` and calls `version("ftl-reasons")`.
- `reasons/cli.py:13` — imports `from importlib.metadata import version as _pkg_version` for the CLI's own `--version` reporting.

Both ask for the same logical name: `"ftl-reasons"`.

### 2. The installed package name comes from `pyproject.toml`

`pyproject.toml` declares:

```toml
[project]
name = "ftl-reasons"
version = "0.59.0"
```

with `build-backend = "setuptools.build_meta"` and `packages = ["reasons", "reasons_lib"]`.

When pip builds/installs this project, setuptools writes a directory into `site-packages` (which is on `sys.path`) whose name follows the **PEP 427/643 wheel convention**:

```
ftl_reasons-0.59.0.dist-info/
  METADATA
  RECORD
  WHEEL
```

Note the name segment: `ftl_reasons` (underscored), not `ftl-reasons` (hyphenated). This mismatch is exactly why normalization exists.

### 3. The return value is a string, not a `Distribution`

`_get_generator()` in `reasons/metadata.py` formats:

```python
return f"ftl-reasons/{v}"
```

Tests pin this contract:

- `tests/test_metadata.py:TestBuildMeta.test_basic_fields` asserts `"ftl-reasons/" in meta["generator"]`.
- `tests/test_metadata_extended.py:TestBuildMetaEdgeCases.test_generator_format` asserts the string splits on `/` into exactly **two** parts, and `parts[1]` is non-empty. That last assertion implicitly proves that `version("ftl-reasons")` resolves — i.e., a real `.dist-info` is being found during the test run.

### 4. Failure is swallowed

```python
try:
    from importlib.metadata import version
    v = version("ftl-reasons")
except Exception:
    v = "unknown"
```

`version()` raises `PackageNotFoundError` (a `LookupError` subclass) when discovery fails, e.g., running from a source checkout that was never installed. The helper degrades to `ftl-reasons/unknown` so exports/storage never crash on missing install metadata. This broad `except Exception` also masks import errors on pre-3.8 Pythons, though `pyproject.toml` requires `>=3.10`, so `importlib.metadata` is always present.

### 5. The `reasons_lib` shim adds nothing

`reasons_lib/metadata.py` is three lines — a wildcard re-export. It contains no discovery logic; all version resolution still funnels through `reasons/metadata.py:_get_generator`.

## How `importlib.metadata` performs that resolution (stdlib behavior)

Not in the repo, but this is what `version("ftl-reasons")` invokes:

### Step 1 — Capture the search path

`version(name)` calls `Distribution.from_name(name)` with a `DistributionFinder.Context` whose `.path` defaults to `sys.path` (in order). First entry wins on name collisions.

### Step 2 — `MetadataPathFinder` walks each path entry

`MetadataPathFinder` (registered on `sys.meta_path` as a `DistributionFinder`) implements `find_distributions(context)`. For each path entry it constructs a `FastPath`, which:

- lists the directory (or the zip root for `.egg`/zipped wheels),
- caches that listing for the life of the `FastPath` object,
- yields children whose names match either:
  - **`*.dist-info`** (modern wheel installs — what setuptools produces for `ftl-reasons`), or
  - **`*.egg-info`** (legacy `setup.py develop` / `pip install -e` old style — directory or single `PKG-INFO` file).

### Step 3 — Extract the distribution segment

Each matched child like `ftl_reasons-0.59.0.dist-info` is parsed back into `(name, version)` by splitting on the **last** `-` before the `.dist-info` suffix, yielding `name="ftl_reasons"`, `version="0.59.0"`. The `METADATA` file inside is parsed (`email.message` format) for `Name:` and `Version:` fields.

### Step 4 — Normalize on both sides

Because the on-disk segment (`ftl_reasons`) differs from the query (`ftl-reasons`), matching uses the **PEP 503 / PEP 685** canonical form:

```python
re.sub(r"[-_.]+", "-", name).lower()
```

So all four spellings collapse to the same key:

| Input               | Canonical     |
|---------------------|---------------|
| `ftl-reasons`       | `ftl-reasons` |
| `ftl_reasons`       | `ftl-reasons` |
| `FTL.Reasons`       | `ftl-reasons` |
| `ftl--reasons`      | `ftl-reasons` |

`Distribution.from_name("ftl-reasons")` therefore succeeds against `ftl_reasons-0.59.0.dist-info`, and `version()` returns `"0.59.0"`. If no match exists, `PackageNotFoundError` propagates to `_get_generator`'s `except` block.

### Step 5 — Aggregate vs. single lookup

- `importlib.metadata.version(name)` → single `Distribution`, fails loud if absent.
- `importlib.metadata.distributions()` → iterates **every** `.dist-info`/`.egg-info` on `sys.path`, deduplicating by resolved path. Neither call site in this repo uses `distributions()`, so this repo never enumerates the environment.

## Why the split matters for this repo

- The **user-facing label** is canonical-form `ftl-reasons` (hard-coded in `_get_generator`).
- The **disk artifact** is PEP 427 form `ftl_reasons-0.59.0.dist-info`.
- `importlib.metadata` is the adapter between those two spellings. If the project were ever renamed in `pyproject.toml` without updating the hard-coded string at `reasons/metadata.py:17`, the `except` branch would silently emit `ftl-reasons/unknown` — and `test_generator_format` would still pass (`"unknown"` is non-empty). That's the one real trap.

## What's missing from the observations

- The stdlib source for `MetadataPathFinder` / `FastPath` / `Distribution._normalized_name` is not in the repo.
- No test forces the `PackageNotFoundError` path, so the fallback to `"unknown"` is unverified.
- `reasons/cli.py` was only glimpsed at its import line; whether it also catches `PackageNotFoundError` isn't shown.

## Topics to Explore

- [file] `reasons/metadata.py` — Sole production caller of `importlib.metadata.version`; see the `except Exception` fallback at lines 14–21.
- [function] `reasons/metadata.py:_get_generator` — Encapsulates the `ftl-reasons/{version}` formatting contract asserted by tests.
- [file] `pyproject.toml` — Source of truth for the `ftl-reasons` name and `0.59.0` version that end up in `ftl_reasons-0.59.0.dist-info`.
- [general] `importlib-metadata-internals` — Read CPython's `MetadataPathFinder`, `FastPath`, and `_normalized_name` to see `.dist-info` vs `.egg-info` scanning and PEP 503 canonicalization.
- [function] `tests/test_metadata_extended.py:TestBuildMetaEdgeCases.test_generator_format` — Pins the two-segment `name/version` envelope and implicitly asserts resolution success.

## Beliefs

- `generator-depends-on-importlib-metadata` — `_get_generator()` obtains its version from `importlib.metadata.version("ftl-reasons")` at `reasons/metadata.py:17`.
- `missing-distribution-falls-back-to-unknown` — Any exception from `version()` is swallowed, producing the literal value `"unknown"` in the generator string.
- `distribution-name-is-normalized-to-pep-503` — Resolution of `"ftl-reasons"` against the installed `ftl_reasons-0.59.0.dist-info` relies on `[-_.]+` → `-` lowercasing normalization.
- `generator-is-a-two-part-name-slash-version-string` — Tests require `generator.split("/")` to yield exactly two parts with a non-empty version segment.
- `reasons-lib-metadata-is-a-pure-reexport` — `reasons_lib/metadata.py` contains only `from reasons.metadata import *` and contributes no discovery logic of its own.
