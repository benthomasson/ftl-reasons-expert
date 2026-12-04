---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Whether to add a test asserting `build_meta()["generator"] == f"ftl-reasons/{pyproject_version}"` so drift is caught in CI.

## Recommendation

**Yes — add the exact test**, but compare `build_meta()["generator"]` against the version parsed from `pyproject.toml`, not against another `importlib.metadata.version("ftl-reasons")` call. The latter would be tautological because `_get_generator()` already uses that same API.

Today the tests only verify the generator is shaped like `ftl-reasons/...`, not that it carries the current package version:

- `tests/test_metadata.py:22` asserts `"ftl-reasons/" in meta["generator"]`
- `tests/test_metadata.py:45` asserts the same substring for exported JSON metadata
- `tests/test_metadata.py:115` asserts `"generator: ftl-reasons/" in md`
- `tests/test_export_card.py:107` asserts `"ftl-reasons/" in fm["generator"]`
- `tests/test_metadata_extended.py:53-57` only checks `startswith("ftl-reasons/")` and that the version segment is non-empty

Those would all pass for `ftl-reasons/unknown`, `ftl-reasons/0.1.0`, or any other stale/wrong version.

The code under test is clear:

- `build_meta()` is defined at `reasons/metadata.py:24`
- it sets `"generator": _get_generator()` at `reasons/metadata.py:54`
- `_get_generator()` reads `importlib.metadata.version("ftl-reasons")` at `reasons/metadata.py:18`
- and returns `f"ftl-reasons/{v}"` at `reasons/metadata.py:21`
- `pyproject.toml` declares `version = "0.59.0"` at `pyproject.toml:8`

So an exact assertion such as:

```python
assert build_meta()["generator"] == f"ftl-reasons/{pyproject_version}"
```

would catch real drift: a version bump in `pyproject.toml` without updated installed package metadata, missing package metadata causing the fallback to `"unknown"`, or an accidental change to the generator prefix/format.

**Important caveat:** the observations show `.github/workflows/tests.yml` exists, but its contents are not provided. The test is only useful for CI drift detection if CI actually installs the project, e.g. editable or wheel install, before running tests. If CI runs `pytest` from a source checkout without installing `ftl-reasons`, `importlib.metadata.version("ftl-reasons")` may raise and `_get_generator()` will return `"ftl-reasons/unknown"`, causing the exact test to fail for environment reasons. That may be desirable if you want CI to enforce packaging installation, but it should be an intentional choice.

Also note the project supports Python `>=3.10` per `pyproject.toml:11`, so parsing `pyproject.toml` with `tomllib` is not universally available. Use `tomli` as a test dependency or a narrowly scoped regex/helper.

Best placement: near `tests/test_metadata_extended.py:53`, replacing or supplementing `test_generator_format`, or in a small packaging-focused test module.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Check whether CI installs `ftl-reasons` before running tests; the exact assertion depends on installed package metadata being current.
- [function] `reasons/metadata.py:_get_generator` — Understand the `importlib.metadata.version("ftl-reasons")` lookup and the broad fallback to `"unknown"`.
- [file] `tests/test_metadata_extended.py` — Existing generator-format tests are the natural place to add the exact pyproject-version assertion.
- [general] `packaging-version-drift` — Explore how `pyproject.toml`, wheel metadata, editable installs, and `importlib.metadata` can diverge.
- [file] `pyproject.toml` — The static version at `pyproject.toml:8` is the source of truth this test should compare against.

## Beliefs

- `generator-version-comes-from-installed-metadata` — `_get_generator()` resolves the version via `importlib.metadata.version("ftl-reasons")`, not by reading `pyproject.toml`.
- `build-meta-includes-generator` — `build_meta()` sets `"generator"` to `_get_generator()` at `reasons/metadata.py:54`.
- `current-generator-tests-allow-wrong-version` — Existing assertions only check the `"ftl-reasons/"` prefix/substring or a non-empty version segment, so they pass for `"ftl-reasons/unknown"` and stale versions.
- `pyproject-version-is-static` — `pyproject.toml` declares `version = "0.59.0"` under `[project]`.
- `export-formats-render-generator` — `reasons/export_card.py` and `reasons/export_markdown.py` include `meta["generator"]` in their output.
