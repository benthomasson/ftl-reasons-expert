---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Explore how `pyproject.toml`, wheel metadata, editable installs, and `importlib.metadata` can diverge.

# How `pyproject.toml`, Wheel Metadata, Editable Installs, and `importlib.metadata` Can Diverge

The short version: **only `pyproject.toml` is the source of truth at build time, but `reasons/metadata.py` never reads it — it reads whatever `.dist-info/METADATA` happens to be installed in the current environment.** Everything between those two points is a potential drift surface.

## The four places a version/name can live

| Layer | Declared / stored where | Observation |
|---|---|---|
| Source of truth | `pyproject.toml` `[project]` `name = "ftl-reasons"`, `version = "0.59.0"` | `pyproject.toml` lines 6–7 |
| Build artifact | Wheel `.dist-info/METADATA`, generated from `pyproject.toml` by `setuptools.build_meta` | `pyproject.toml` lines 1–3 |
| Editable install | PEP 660 editable wheel installs a `.dist-info` frozen *at install time* | grep shows no `editable` marker in code; only the pattern itself was searched |
| Runtime read | `importlib.metadata.version("ftl-reasons")` reading the installed `.dist-info` | `reasons/metadata.py:17`, `reasons/cli.py:13` |

These four can all disagree, and nothing in the codebase cross-checks them.

## Where the code reads the version

`reasons/metadata.py` (`_get_generator`, around line 14):

```python
def _get_generator() -> str:
    """Return the generator string, e.g. 'ftl-reasons/0.40.0'."""
    try:
        from importlib.metadata import version
        v = version("ftl-reasons")
    except Exception:
        v = "unknown"
    return f"ftl-reasons/{v}"
```

And `reasons/cli.py:13` does the same lookup independently:

```python
from importlib.metadata import version as _pkg_version
```

Notice two things:

1. **`"ftl-reasons"` is hardcoded** in `_get_generator`. It must match the installed distribution **name**, not the importable package name (`reasons`). If `pyproject.toml`'s `name` were ever changed, or the project were installed under a different name, the string lookup would fail — and no static analyzer would catch it because the lookup target is a bare string at line 18.
2. **The docstring is already stale.** `reasons/metadata.py` line 15 says `'ftl-reasons/0.40.0'` while `pyproject.toml` line 7 says `0.59.0`. This is a tiny, but instructive, example of the general problem: the version has leaked into multiple places (pyproject, docstring) with no enforcement that they agree.

## How divergence actually arises

### 1. Not installed → "unknown"

`_get_generator` catches `Exception` broadly. If you run the source tree directly (`python -m pytest`, `python reasons/cli.py`) without a `pip install` in the active environment, `version("ftl-reasons")` raises `PackageNotFoundError` and the catch-all converts it to `"ftl-reasons/unknown"` (`reasons/metadata.py:19–22`). The public output — JSON export meta, markdown frontmatter, SQLite `network_meta` — silently records an `unknown` version rather than failing.

### 2. Editable install staleness (PEP 660)

`[tool.setuptools] packages = ["reasons", "reasons_lib"]` (`pyproject.toml` lines 30–31) with `build-backend = "setuptools.build_meta"` (line 3) means `pip install -e .` produces an editable wheel whose `.dist-info/METADATA` is written from `pyproject.toml` **at install time**. If you bump `version = "0.60.0"` in `pyproject.toml` but don't re-run `pip install -e .`, `importlib.metadata.version("ftl-reasons")` still returns `0.59.0`. The installed metadata is stale relative to the source tree — a classic editable-install failure mode. The `ftl-reasons/0.59.0` string in exported JSON then misrepresents the running code.

### 3. Wheel parity

If a wheel is built at 0.59.0 and installed later from a repo where `pyproject.toml` has moved to 0.59.1 (or vice versa), the wheel's `.dist-info/METADATA` is frozen and the runtime will report the wheel's version, not the git-checkout's. The builder reads `pyproject.toml` at build time; the runtime reader at `reasons/metadata.py:18` has no way to know what's in the source tree.

### 4. Two independent lookups

`reasons/cli.py:13` and `reasons/metadata.py:17` both do the `version()` lookup independently. If their exception handling diverges (we can only see the import in `cli.py`, not the fallback), `reasons --version` and the `generator` field in an exported JSON file could report different strings. The three shim/entry surfaces involved are:
- `reasons/metadata.py::_get_generator`
- `reasons/cli.py:13` (`_pkg_version`)
- `reasons/cli:main` — the `reasons` script in `pyproject.toml` line 27

### 5. Tests don't catch it

The test suite validates *shape*, not value:

- `tests/test_metadata_extended.py` (in `TestBuildMetaEdgeCases.test_generator_format`) asserts `gen.startswith("ftl-reasons/")` and `parts[1]` is non-empty. `"ftl-reasons/unknown"` passes both.
- `tests/test_metadata.py` (`TestBuildMeta.test_basic_fields`) asserts `"ftl-reasons/" in meta["generator"]`. Same result.

So a completely broken install — wrong name, no install, stale editable metadata — still produces a green test run. The tests are checking the *format contract*, not the *version contract* from `pyproject.toml`.

### 6. No `__version__` fallback

`reasons/__init__.py` (all 59 lines) defines `Justification`, `Node`, `Nogood` — but no `__version__` attribute. The grep at `importlib.metadata|importlib_metadata|__version__|...` confirms there are exactly two relevant matches, both `from importlib.metadata import version` (`reasons/metadata.py:17` and `reasons/cli.py:13`). That means the only version exposure is the installed-metadata lookup; there is no in-package constant a maintainer could keep in sync with `pyproject.toml` as a redundancy check.

## What the grep result implies

`grep` found only **two** matches for `importlib.metadata|importlib_metadata|__version__|metadata.version|editable`. That tells us:

- No `__version__ = "..."` anywhere in the package.
- No `try: importlib_metadata except ImportError: importlib.metadata` shim (fine for `>=3.10`, per `requires-python` at `pyproject.toml` line 11).
- No `# -*- editable -*-` marker or similar in code — nothing in the repo cross-references the editable install state.
- The grep pattern `editable` matched **zero** code sites, meaning anywhere drift happens on editable installs, it happens silently.

## What's missing from the observations

- The body of `reasons/cli.py` beyond the import at line 13. We can't see whether `_pkg_version("ftl-reasons")` uses the same fallback string/except clause as `_get_generator`.
- The actual installed `.dist-info/METADATA` in the test/CI environment (or whether `pip install -e .` is even run in `.github/workflows/tests.yml`).
- Any lockfile or CI reinstall step that would re-sync editable metadata after a version bump.
- Whether `pyproject.toml` `version = "0.59.0"` is manually edited or auto-bumped (e.g., by `bump2version` or `setuptools_scm`) — the observations show static version only.

Without those, the exact divergence in this environment can't be measured — only the mechanisms by which it can happen can be identified.

## Topics to Explore

- [file] `reasons/cli.py` — See how `_pkg_version` (imported at line 13) is called and whether its fallback/exception handling matches `reasons/metadata.py::_get_generator`.
- [function] `reasons/metadata.py:_get_generator` — Trace the broad `except Exception` fallback that converts missing `ftl-reasons` metadata into `"unknown"` without any log or signal.
- [general] `pep-660-editable-metadata` — How editable wheels freeze `.dist-info/METADATA` at install time, and why `pyproject.toml` version bumps require a reinstall.
- [general] `setuptools-build-meta` — How `setuptools.build_meta` (declared at `pyproject.toml` line 3) generates `METADATA` from `[project]` in `pyproject.toml`.
- [file] `.github/workflows/tests.yml` — Verify whether CI does a wheel install, editable install, or runs from source, since that determines which layer the tests actually validate.

## Beliefs

- `generator-version-comes-from-installed-metadata` — `reasons/metadata.py:_get_generator` reads the version via `importlib.metadata.version("ftl-reasons")` at line 18, i.e., from the installed `.dist-info/METADATA`, never from `pyproject.toml`.
- `metadata-package-name-must-match-installed-distribution` — The literal string `"ftl-reasons"` in `reasons/metadata.py:18` must match the installed distribution's `Name` field (from `pyproject.toml` line 6); a mismatch makes the lookup fail rather than error visibly.
- `missing-metadata-degrades-to-unknown` — `_get_generator` catches `Exception` (line 19) and returns `"ftl-reasons/unknown"` (line 22) when the package is not installed, so export metadata reports `unknown` instead of raising.
- `generator-tests-do-not-pin-version` — `tests/test_metadata_extended.py::TestBuildMetaEdgeCases::test_generator_format` and `tests/test_metadata.py::TestBuildMeta::test_basic_fields` both accept `"ftl-reasons/unknown"`, so version drift from `pyproject.toml` is not caught by CI.
- `no-version-dunder-fallback` — `reasons/__init__.py` does not define `__version__`, and the only two `importlib.metadata` references in the repo are `reasons/metadata.py:17` and `reasons/cli.py:13`.
