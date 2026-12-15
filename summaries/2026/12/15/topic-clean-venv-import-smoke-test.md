---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Add an automated post-install import smoke test outside the source tree.

## What the change is

Add a CI step that installs `ftl-reasons` into an isolated environment, changes to a temporary directory outside the checkout, and then runs `import reasons` / `import reasons_lib`. The point is to prove that the **installed distribution** is importable without the repository root accidentally satisfying the import via `sys.path`.

This matters because the repo root contains `reasons/`, so a smoke test run from the checkout can pass even if packaging metadata is broken. The existing CI only runs pytest from the checkout:

- `.github/workflows/tests.yml:26` — `uv run --extra test pytest tests/ -v`
- `.github/workflows/tests.yml:57` — pg test
- `.github/workflows/tests.yml:73` — cluster test

None of those observed steps runs an import check from outside the source tree.

## Current packaging and import behavior

`pyproject.toml` declares both packages:

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]
```

So the smoke test should import both names.

`reasons/__init__.py` only imports `dataclass` and `field` and defines `Justification`, `Node`, and `Nogood`. Importing `reasons` does **not** require optional dependencies such as `psycopg`, `mcp`, `langchain-anthropic`, etc.

`reasons_lib/__init__.py` is a compatibility shim:

```python
from reasons import *
```

So `reasons_lib` can only import successfully if `reasons` imports successfully.

`tests/conftest.py` already has a useful invariant: it records repo-root entries in `pytest_sessionstart` and fails in `pytest_sessionfinish` if the test session leaves new root artifacts. That protects the checkout during pytest, but it does **not** verify post-install import resolution.

## Recommended CI step shape

A robust step should avoid relying on `uv run` from the repo root, because that can leave the checkout first on `sys.path` and may use an editable install. The smoke test should use a fresh environment and a temporary working directory.

Example Linux step:

```yaml
      - name: Post-install import smoke test outside source tree
        run: |
          SMOKE_ROOT="$RUNNER_TEMP/ftl-reasons-import-smoke"
          rm -rf "$SMOKE_ROOT"
          python -m venv "$SMOKE_ROOT/venv"
          "$SMOKE_ROOT/venv/bin/python" -m pip install --upgrade pip
          "$SMOKE_ROOT/venv/bin/python" -m pip install "$GITHUB_WORKSPACE"

          cd "$SMOKE_ROOT"
          "$SMOKE_ROOT/venv/bin/python" - <<'PY'
          import os
          import pathlib

          import reasons
          import reasons_lib

          repo = pathlib.Path(os.environ["GITHUB_WORKSPACE"]).resolve()
          reasons_path = pathlib.Path(reasons.__file__).resolve()

          assert repo not in reasons_path.parents, (
              f"imported reasons from source tree: {reasons_path}"
          )

          assert reasons_lib.Node is reasons.Node
          assert reasons.Node(id="smoke", text="smoke").truth_value == "IN"

          print(f"imported reasons from {reasons_path}")
          print(f"imported reasons_lib from {pathlib.Path(reasons_lib.__file__).resolve()}")
          PY
```

Key points:

- `python -m venv` creates a clean environment.
- `pip install "$GITHUB_WORKSPACE"` installs a non-editable copy from the project.
- `cd "$SMOKE_ROOT"` runs Python outside the checkout.
- The import-time assertion checks that `reasons.__file__` is not under `$GITHUB_WORKSPACE`.
- `reasons_lib.Node is reasons.Node` verifies the shim actually re-exports the same public API.
- Instantiating `reasons.Node(...)` proves the import did more than just locate the package.

If the workflow prefers `uv`, the equivalent idea is to build/install a wheel or install the project into a fresh `uv venv`, then run that venv’s Python from `$RUNNER_TEMP`. A plain `uv run python -c "import reasons"` from the repo root is weaker because the working directory and editable install can mask packaging problems.

## Placement and missing context

The exact insertion point cannot be determined from the observations because only matched lines from `.github/workflows/tests.yml` were returned, not the full YAML. The new step should go in the same job as the normal test/install step after the environment is prepared, or in a small dedicated job that checks out the repo, installs the project, and runs the smoke test.

The observations are also missing whether the existing `uv run` setup installs the project editably. If it does, a source-tree import can succeed even outside the checkout because an editable install points back to the repo. That is why the example uses a fresh non-editable install.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Full job structure and the best place to insert the smoke step after the existing pytest invocations at lines 26, 57, and 73.
- [function] `tests/conftest.py:pytest_sessionfinish` — Shows the existing repo-root artifact guard; compare it with the temp-directory isolation needed by the import smoke test.
- [file] `pyproject.toml` — Packaging metadata, optional extras, console scripts, and the `[tool.setuptools] packages` list that determines what must be importable.
- [file] `reasons/__init__.py` — Defines the public dataclasses used by the smoke test and confirms base import does not need optional dependencies.
- [general] `uv-editable-vs-wheel-install` — Whether CI imports from an editable checkout or an installed wheel; this determines how strong the “outside source tree” smoke test really is.

## Beliefs

- `packaging-declares-reasons-and-reasons-lib` — `pyproject.toml` lists both `reasons` and `reasons_lib` under `[tool.setuptools] packages`.
- `reasons-import-has-no-optional-extras` — `reasons/__init__.py` imports only `dataclass` and `field`, so importing `reasons` does not require `pg`, `cluster`, `mcp`, `api`, or other optional dependencies.
- `reasons-lib-import-requires-reasons` — `reasons_lib/__init__.py` line 2 uses `from reasons import *`, so the shim depends on a successful `reasons` import.
- `ci-tests-run-inside-checkout` — `.github/workflows/tests.yml` lines 26, 57, and 73 invoke `uv run ... pytest`, and no observed step runs an import smoke test from outside the checkout.
- `pytest-session-fails-on-new-root-artifacts` — `tests/conftest.py:pytest_sessionfinish` marks the pytest session failed if tests leave new non-tool entries in the repository root.
