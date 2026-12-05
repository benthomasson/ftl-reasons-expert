---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Build the distribution and inspect wheel contents to verify whether `py.typed` is actually present in installed artifacts.

## What the observations already tell us

The project uses setuptools as its build backend:

- `pyproject.toml` lines 2–3:
  - `requires = ["setuptools>=68.0"]`
  - `build-backend = "setuptools.build_meta"`
- Distribution metadata is `ftl-reasons` version `0.59.0` (`pyproject.toml` lines 6–7).
- The packages are explicitly listed at `pyproject.toml` lines 30–31:
  ```toml
  [tool.setuptools]
  packages = ["reasons", "reasons_lib"]
  ```

Critically, the observations show no `py.typed` file at either package root:

- `reasons/` has 34 entries and no `reasons/py.typed`.
- `reasons_lib/` has 33 entries and no `reasons_lib/py.typed`.
- `search_py_typed_references` searched for `py\.typed` and returned **0 matches**.

So, if you build the distribution from the current tree, there is no source `py.typed` marker to package. The wheel cannot contain a file that does not exist in the source tree unless the build backend generates it, which this standard setuptools configuration does not indicate.

There is also no explicit package-data configuration visible:

- `search_package_data_config` found only `pyproject.toml` lines 2, 3, 30, and 31.
- There is no `package-data`, `include-package-data`, or `package_data` setting in the observed `pyproject.toml`.

That means even after adding `py.typed`, you should explicitly verify packaging rather than assuming setuptools includes it. Modern setuptools may handle `py.typed` specially depending on version and configuration, but the wheel is the source of truth.

## Build and inspect the wheel

From a clean checkout:

```bash
rm -rf dist build *.egg-info
python -m pip install --upgrade build
python -m build
```

This should produce an sdist and wheel under `dist/`. The wheel name will be normalized, likely:

```text
dist/ftl_reasons-0.59.0-py3-none-any.whl
```

Use a glob rather than hard-coding the full filename.

### Inspect the wheel as a zip archive

`py.typed` must appear as a file inside the package directory in the wheel, e.g.:

```text
reasons/py.typed
reasons_lib/py.typed
```

List the wheel contents:

```bash
python -m zipfile -l dist/ftl_reasons-0.59.0-*.whl
```

Or use `unzip`:

```bash
unzip -l dist/ftl_reasons-0.59.0-*.whl | grep py.typed
```

A more robust check that fails if the expected markers are missing:

```bash
python - <<'PY'
import glob
import sys
import zipfile

wheel = sorted(glob.glob("dist/ftl_reasons-0.59.0-*.whl"))[-1]
with zipfile.ZipFile(wheel) as zf:
    names = zf.namelist()

markers = [name for name in names if name.endswith("/py.typed")]
print(f"wheel: {wheel}")
print("py.typed entries:", markers)

# Adjust this set depending on which packages are supposed to be typed.
expected = {"reasons/py.typed", "reasons_lib/py.typed"}
missing = expected - set(markers)

if missing:
    sys.exit(f"missing py.typed markers: {sorted(missing)}")
PY
```

Given the current observations, this check should report `py.typed entries: []` and fail because both markers are absent from the source tree.

### Verify the installed artifact, not just the source tree

An editable install can make a source-tree file visible even if it is not included in the wheel. The observed `CONTRIBUTING.md` line 13 uses:

```text
pip install -e ".[test]"
```

That is useful for development, but it is not sufficient to verify wheel contents.

Create a clean virtual environment and install the built wheel:

```bash
python -m venv /tmp/ftl-reasons-verify
/tmp/ftl-reasons-verify/bin/python -m pip install dist/ftl_reasons-0.59.0-*.whl
```

Then check the installed packages:

```bash
/tmp/ftl-reasons-verify/bin/python - <<'PY'
from importlib.resources import files

for package in ("reasons", "reasons_lib"):
    marker = files(package).joinpath("py.typed")
    print(package, marker, marker.is_file())
PY
```

With the current source, this should print `False` for both packages. If only one package is intended to be PEP 561 typed, adjust the expected package list accordingly.

You can also inspect installed files with:

```bash
/tmp/ftl-reasons-verify/bin/python -m pip show -f ftl-reasons
```

and look for `reasons/py.typed` or `reasons_lib/py.typed` in the file list.

## Interpreting the result

The current observations establish that:

- `py.typed` is not present in the observed `reasons/` or `reasons_lib/` directories.
- The repository search found zero references to `py.typed`.
- The observed `pyproject.toml` has explicit package selection but no explicit package-data configuration.

Therefore, building the distribution today should not produce a wheel containing `py.typed`. If the goal is to ship PEP 561 typing metadata, the next step is to add the marker files at the package roots:

```text
reasons/py.typed
reasons_lib/py.typed
```

and then ensure they are included in wheels, for example with explicit package-data configuration:

```toml
[tool.setuptools.package-data]
reasons = ["py.typed"]
reasons_lib = ["py.typed"]
```

Then rebuild and re-run the wheel inspection and clean-venv install checks above.

What is missing from the observations:

- The contents of `.github/workflows/tests.yml` are not shown, so we cannot tell whether CI builds a wheel or checks package contents.
- We do not know whether a `MANIFEST.in` exists.
- We do not know whether setuptools 68+ would auto-include an added `py.typed`; therefore the wheel must be inspected directly.
- We do not know which packages are intended to be typed. If both top-level packages are public typed APIs, both need markers.

## Topics to Explore

- [file] `pyproject.toml` — Add and verify package-data configuration for `py.typed` under `reasons` and `reasons_lib`.
- [repo] `.github/workflows/tests.yml` — Check whether CI builds a wheel and asserts that `py.typed` appears in the artifact.
- [general] `pep-561-py-typed` — Understand how type checkers discover `py.typed` and when `partial` is appropriate.
- [general] `setuptools-package-data` — Explore how `package-data`, `include-package-data`, and `MANIFEST.in` interact for non-Python files.
- [file] `CONTRIBUTING.md` — Compare the documented editable-install workflow with a wheel-based release verification workflow.

## Beliefs

- `pyproject-uses-setuptools-build-backend` — `pyproject.toml` lines 2–3 configure setuptools `>=68.0` with `setuptools.build_meta`.
- `distribution-name-is-ftl-reasons` — `pyproject.toml` lines 6–7 declare the distribution as `ftl-reasons` version `0.59.0`.
- `setuptools-packages-explicitly-list-reasons-and-reasons-lib` — `pyproject.toml` lines 30–31 explicitly package `reasons` and `reasons_lib`.
- `no-py-typed-marker-present-in-source` — The directory listings and the `py\.typed` search show no `py.typed` file in `reasons/` or `reasons_lib/`.
- `no-explicit-package-data-config-observed` — The observed `pyproject.toml` contains no `package-data` or `include-package-data` setting.
