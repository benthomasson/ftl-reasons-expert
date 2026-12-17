---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: A clean-wheel install + `python -c "import reasons_lib.api"` step that would catch manifest drift after any lazy-resolution change.

## The step

Add a clean-wheel smoke test to `.github/workflows/tests.yml` — the only workflow present in the observations:

```yaml
- name: Clean-wheel import smoke test
  run: |
    set -euo pipefail
    tmp="$(mktemp -d)"

    # Build the wheel from packaging metadata, not from the source tree in-place.
    python -m pip wheel --no-deps --wheel-dir "$tmp/dist" .

    # Install only the built wheel into an isolated venv.
    python -m venv "$tmp/venv"
    "$tmp/venv/bin/python" -m pip install --no-deps "$tmp"/dist/*.whl

    # Import from outside the repo with isolated mode so cwd/source cannot mask
    # missing wheel contents.
    (
      cd "$tmp"
      "$tmp/venv/bin/python" -I -c "import reasons_lib.api; print('reasons_lib.api OK')"
    )
```

For a stronger lazy-resolution check, assert that the compatibility shim still exposes a stable public symbol used by `tests/test_api.py`, such as `init_db` or `add_node`:

```bash
"$tmp/venv/bin/python" -I -c "
import reasons_lib.api as api

assert hasattr(api, 'init_db')
assert hasattr(api, 'add_node')
print('reasons_lib.api symbols OK')
"
```

## Why this catches manifest drift

- `reasons_lib/api.py:2` is the compatibility shim: `from reasons.api import *`. Its whole job is to make the old import path work.
- `reasons_lib/__init__.py:2` is also a shim: `from reasons import *`. A lazy-resolution change there or in `reasons` can alter what `import reasons_lib.api` actually resolves.
- The source test suite does **not** directly import `reasons_lib.api`. `tests/test_api.py:7` imports `from reasons import api`, and the search for `import reasons_lib.api|from reasons_lib import api|reasons_lib.api` returned **0 matches**. So source-tree tests can pass while the compatibility wheel path is broken.
- `pyproject.toml` declares packaging explicitly under `[tool.setuptools]` as `packages = ["reasons", "reasons_lib"]` — around line 31 in the shown file. If a lazy-resolution change introduces a new subpackage or a non-Python manifest/data file, the wheel may not contain it unless packaging metadata is updated. This step installs the real wheel and imports from it.
- Running from `$tmp` with `python -I` prevents the repo checkout, `PYTHONPATH`, or the current directory from shadowing the installed wheel. Without that isolation, `import reasons_lib.api` may accidentally load the source tree and hide a packaging bug.
- `CHANGELOG.md:136` describes `reasons_lib.api` as a Python API layer, so this is a public/back-compat path worth smoke-testing independently.

Caveat: a bare `import reasons_lib.api` validates module loading and wheel inclusion, but it does **not** fully validate symbol parity after a lazy `__getattr__` / `from ... import *` change. `from reasons.api import *` can silently export fewer names if `__all__` or lazy resolution changes. The symbol assertions above are the stronger guard.

## Topics to Explore

- [file] `pyproject.toml` — Check whether `[tool.setuptools] packages = ["reasons", "reasons_lib"]` and missing `package-data` configuration would omit any new lazy-resolution subpackages or manifest files.
- [file] `reasons_lib/api.py` — The compatibility shim under test; confirm which public names it is expected to re-export from `reasons.api`.
- [file] `reasons_lib/__init__.py` — The parent package shim that runs before `reasons_lib.api` is imported; lazy changes here can affect the import path.
- [function] `tests/test_api.py:TestInitDb` — Existing API tests use `from reasons import api`, so they do not cover `reasons_lib.api` compatibility drift.
- [general] `wheel-RECORD-inspection` — Inspect the built wheel’s `RECORD` or use `importlib.metadata.files("ftl-reasons")` to verify `reasons_lib/api.py` and any lazy manifest files are actually installed.

## Beliefs

- `reasons-lib-api-requires-reasons-api` — `reasons_lib/api.py:2` re-exports `from reasons.api import *`.
- `reasons-lib-api-has-no-direct-test-imports` — Search for `import reasons_lib.api` returns zero matches; `tests/test_api.py:7` imports `from reasons import api` instead.
- `pyproject-packages-has-explicit-package-list` — `pyproject.toml` declares `packages = ["reasons", "reasons_lib"]` under `[tool.setuptools]`, so new subpackages must be added explicitly.
- `clean-wheel-import-requires-isolation` — Importing from the repo root can load local source and hide missing wheel files; use a venv plus `python -I` outside the checkout.
- `import-smoke-test-does-not-check-symbol-parity` — Bare `import reasons_lib.api` can pass even if lazy `from reasons.api import *` exports fewer names, unless explicit symbol assertions are added.
