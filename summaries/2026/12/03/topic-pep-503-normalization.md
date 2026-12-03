---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Verify the regex `re.sub(r"[-_.]+", "-", name).lower()` against `packaging.utils.canonicalize_name`, and test `version("FTL_Reasons")` to see normalization in action.

The regex is the PEP 503 name-normalization rule:

```python
re.sub(r"[-_.]+", "-", name).lower()
```

`packaging.utils.canonicalize_name` implements the same normalization for valid distribution names: it collapses runs of `-`, `_`, and `.` into a single `-`, then lowercases. For `FTL_Reasons`, both produce:

```python
"ftl-reasons"
```

`canonicalize_name` can additionally validate names and returns a `NormalizedName` type, but for ordinary valid names it matches the regex exactly.

In this repo, neither the regex nor `canonicalize_name` is used: the observations show zero matches for both. The relevant code is `reasons/metadata.py::_get_generator` (near lines 14-21), which calls:

```python
v = version("ftl-reasons")
```

and returns:

```python
f"ftl-reasons/{v}"
```

`pyproject.toml` lines 5-6 declare:

```toml
name = "ftl-reasons"
version = "0.59.0"
```

So the code already uses a normalized name. Testing `version("FTL_Reasons")` is an experiment in `importlib.metadata`’s own PEP 503 normalization, not something currently exercised by the codebase.

## Verification script

Run this in the project environment after installing the package, e.g. `pip install -e .`:

```python
import re
from importlib.metadata import version, PackageNotFoundError
from packaging.utils import canonicalize_name


def regex_norm(name: str) -> str:
    return re.sub(r"[-_.]+", "-", name).lower()


for name in ["FTL_Reasons", "ftl-reasons", "ftl.reasons", "FTL__Reasons"]:
    print(f"{name!r:16} regex={regex_norm(name)!r:16} packaging={canonicalize_name(name)!r}")

try:
    print("version(FTL_Reasons) =", version("FTL_Reasons"))
except PackageNotFoundError:
    print("version(FTL_Reasons) -> PackageNotFoundError")
```

Expected normalization results:

| Input | `re.sub(...).lower()` | `canonicalize_name(...)` |
|---|---|---|
| `FTL_Reasons` | `ftl-reasons` | `ftl-reasons` |
| `ftl-reasons` | `ftl-reasons` | `ftl-reasons` |
| `ftl.reasons` | `ftl-reasons` | `ftl-reasons` |
| `FTL__Reasons` | `ftl-reasons` | `ftl-reasons` |

If `ftl-reasons` is installed, the version lookup should resolve:

```text
version(FTL_Reasons) = 0.59.0
```

If the package is not installed, `version("FTL_Reasons")` raises `PackageNotFoundError`. In `_get_generator`, that exception is caught broadly and the generator becomes:

```text
ftl-reasons/unknown
```

The existing tests only assert the prefix, not the exact version. For example, `tests/test_metadata_extended.py::TestBuildMetaEdgeCases::test_generator_format` checks that the generator starts with `"ftl-reasons/"` and that the version part is non-empty. `"unknown"` would pass that assertion. The observations do not include installed-package metadata, so the exact `version("FTL_Reasons")` result depends on the environment.

## Topics to Explore

- [file] `reasons/metadata.py` — Contains `_get_generator` and the `version("ftl-reasons")` lookup/fallback
- [function] `reasons/metadata.py:_get_generator` — Shows the broad exception handling that turns lookup failures into `unknown`
- [file] `pyproject.toml` — Declares the distribution name `ftl-reasons` and version `0.59.0`
- [general] `pep-503-normalization` — Explains why `[-_.]+` collapses to `-` and why lowercasing matters
- [file] `tests/test_metadata_extended.py` — Contains generator-format and metadata edge-case assertions

## Beliefs

- `canonicalize-name-matches-regex-for-valid-names` — For valid PEP 503 names, `canonicalize_name` and `re.sub(r"[-_.]+", "-", name).lower()` produce identical normalized names.
- `generator-uses-normalized-distribution-name` — `_get_generator()` calls `version("ftl-reasons")` and returns `ftl-reasons/{v}`.
- `version-lookup-failure-falls-back-to-unknown` — Any exception from `importlib.metadata.version` in `_get_generator` is caught and `v` becomes `"unknown"`.
- `pyproject-declares-ftl-reasons-0-59-0` — `pyproject.toml` sets the project name to `ftl-reasons` and version to `0.59.0`.
- `generator-tests-only-assert-prefix` — Existing generator tests assert the `ftl-reasons/` prefix and non-empty version part, not the exact installed version.
