---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Build the wheel and verify `reasons_lib/py.typed` is present inside the archive and after installation.

## Current state

From the observations, the repository **cannot currently pass** the requested verification:

- `pyproject.toml` declares both packages in the `[tool.setuptools]` block, around lines 29–30 in the returned excerpt:
  ```toml
  [tool.setuptools]
  packages = ["reasons", "reasons_lib"]
  ```
  That includes `reasons_lib` as a Python package, but it does **not** declare any non-Python package data such as `py.typed`.
- The `reasons_lib` directory listing has 33 entries and **does not include** `py.typed`.
- A search for `py\.typed` returned **0 matches**, so there is no current config or code referencing the marker.
- A search for build/install/wheel verification commands returned **0 matches**, so there is no existing CI or script doing this verification.
- `reasons_lib/__init__.py:1` does:
  ```python
  from reasons import *  # noqa: F401,F403
  ```
  That matters because import-based post-install checks will execute `reasons_lib.__init__`, which imports `reasons`.

So the first required change is to add `reasons_lib/py.typed` and ensure setuptools includes it in the wheel.

## Required packaging change

Create the marker file. It can be empty:

```bash
touch reasons_lib/py.typed
```

Then add explicit package data in `pyproject.toml`:

```toml
[tool.setuptools.package-data]
reasons_lib = ["py.typed"]
```

Place it after `[tool.setuptools]` and before `[tool.pytest.ini_options]`. The key `reasons_lib` must match the package name, and `py.typed` is relative to that package directory.

Without an explicit package-data entry like this, the marker file is not reliably included as non-Python package data in the wheel.

## Build the wheel

From the repository root:

```bash
python -m build --wheel
```

If `build` is not installed:

```bash
python -m pip install build
```

The wheel should be written under `dist/`; because the project name is `ftl-reasons`, expect a filename like:

```text
dist/ftl_reasons-0.59.0-py3-none-any.whl
```

## Verify `reasons_lib/py.typed` inside the wheel archive

Use `zipfile` so the result is portable:

```bash
python - <<'PY'
from pathlib import Path
from zipfile import ZipFile

wheel = next(Path("dist").glob("ftl_reasons-0.59.0-*.whl"))
target = "reasons_lib/py.typed"

with ZipFile(wheel) as zf:
    names = zf.namelist()

print(wheel)
print(target in names)
print([n for n in names if n.endswith("py.typed")])
assert target in names, f"{target} missing from {wheel}"
PY
```

Equivalent shell check:

```bash
unzip -l dist/ftl_reasons-0.59.0-*.whl | grep 'reasons_lib/py.typed'
```

The archive entry must be exactly `reasons_lib/py.typed`; checking only for `py.typed` is not precise enough.

## Verify `reasons_lib/py.typed` after installation

Install the built wheel into a clean virtual environment. Run the post-install check from outside the repository so the source-tree `reasons_lib/` does not shadow the installed package:

```bash
python -m venv /tmp/ftl-reasons-verify
. /tmp/ftl-reasons-verify/bin/activate

python -m pip install --force-reinstall --no-deps \
  dist/ftl_reasons-0.59.0-py3-none-any.whl

cd /tmp
python - <<'PY'
from importlib.metadata import files
from pathlib import Path

matches = [
    p for p in files("ftl-reasons")
    if str(p).endswith("reasons_lib/py.typed")
]

assert matches, "reasons_lib/py.typed missing from installed distribution"
installed_path = Path(matches[0].locate())
print(installed_path)
assert installed_path.is_file(), f"missing installed file: {installed_path}"
PY
```

Using `importlib.metadata.files("ftl-reasons")` avoids importing `reasons_lib`, which is useful because `reasons_lib/__init__.py:1` imports `reasons` and may execute package initialization code.

An `importlib.resources` check is also possible:

```python
from importlib.resources import files

p = files("reasons_lib").joinpath("py.typed")
print(p)
assert p.is_file()
```

But prefer the metadata-based check when you only want to verify the installed wheel contents.

## What is missing from the observations

The observations do **not** include actual wheel contents or an installed-file listing, so they cannot prove the verification succeeds. They do show that the prerequisite file and package-data configuration are missing today. The actual verification must be performed after adding `reasons_lib/py.typed` and the package-data entry.

## Topics to Explore

- [file] `pyproject.toml` — Add and validate the `[tool.setuptools.package-data]` entry for `reasons_lib`.
- [file] `reasons_lib/py.typed` — The PEP 561 marker file that must exist in the package and wheel.
- [general] `pep-561-inline-package-types` — How `py.typed` tells type checkers that a package ships inline type information.
- [general] `wheel-content-verification` — How to inspect `.whl` archives with `zipfile` and verify installed distribution files with `importlib.metadata`.
- [file] `reasons_lib/__init__.py` — Line 1 re-exports `reasons`, so import-based checks can trigger additional package initialization.

## Beliefs

- `pyproject-toml-declares-two-packages` — `pyproject.toml` declares `packages = ["reasons", "reasons_lib"]` in the `[tool.setuptools]` block.
- `reasons-lib-lacks-py-typed-marker` — The `reasons_lib` directory listing contains 33 entries and does not include `py.typed`.
- `py-typed-has-no-references` — A repository search for `py\.typed` returned zero matches.
- `no-existing-wheel-build-verification` — A search for build/install/wheel commands returned zero matches.
- `reasons-lib-init-reexports-reasons` — `reasons_lib/__init__.py:1` executes `from reasons import *`, so importing `reasons_lib` triggers `reasons` package initialization.
