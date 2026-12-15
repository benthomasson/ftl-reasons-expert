---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Build a wheel and inspect it to verify exactly which modules and packages are installed.

## Building and Inspecting the `ftl-reasons` Wheel

The goal is to confirm what actually lands inside `dist/*.whl`, because the source tree (and its `pyproject.toml`) is not the same thing as the installed artifact. Based on the observations, the wheel should contain exactly two top-level packages, no runtime dependencies, and two console scripts — but that expectation is worth verifying rather than assuming.

### 1. What the build config actually declares

Everything that determines wheel *contents* comes from `pyproject.toml`:

- **Build backend**: `setuptools.build_meta` with `requires = ["setuptools>=68.0"]`.
- **Identity**: `name = "ftl-reasons"`, `version = "0.59.0"`, `requires-python = ">=3.10"`, `license = "MIT"`.
- **Runtime deps**: `dependencies = []` — so the wheel's `METADATA` should contain **no** `Requires-Dist:` lines for runtime dependencies.
- **Extras**: `test`, `pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm` — these appear as `Requires-Dist: ... ; extra == "..."` in `METADATA`.
- **Console scripts**: `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`.
- **Package list**: `[tool.setuptools] packages = ["reasons", "reasons_lib"]`.

That last line is the single most important fact for this exercise: **auto-discovery is bypassed**. With an explicit `packages = [...]` list:

- Any individual `.py` **module** directly inside `reasons/` or `reasons_lib/` (e.g. `reasons/cli.py`, `reasons/mcp_server.py` referenced by `project.scripts`) **is** included automatically.
- Any **subpackage** (a subdirectory with its own `__init__.py`, e.g. `reasons/cluster/`) is **not** included unless listed explicitly.
- Data files (templates, `.json`, `py.typed`, etc.) are **not** included by default, because `include-package-data` has not been enabled.
- Any top-level `.py` file outside these packages is excluded because `py-modules` is not set.

### 2. Build the wheel

From a clean tree (the repo has no documented wheel command — `CONTRIBUTING.md:13` only documents `pip install -e ".[test]"`, and `README.md:20` documents installing from PyPI — so this step must be supplied):

```bash
rm -rf build/ dist/ *.egg-info
python -m build --wheel       # requires: pip install build
# or, without the `build` package:
python -m pip wheel . --no-deps -w dist/
```

The artifact filename will follow the normalized name: `dist/ftl_reasons-0.59.0-py3-none-any.whl`. Note the hyphen in the project name becomes an underscore in the filename — that's PEP 427 normalization, not a bug.

### 3. Inspect the wheel without installing it

A wheel is a zip file, so listing it is enough to confirm the file tree:

```bash
python -m zipfile -l dist/ftl_reasons-0.59.0-py3-none-any.whl
# or
unzip -l dist/ftl_reasons-0.59.0-py3-none-any.whl
```

Then pull out the metadata files that define the installed surface:

```bash
unzip -p dist/*.whl '*/METADATA'          # name, version, Requires-Dist (runtime + extras), Requires-Python
unzip -p dist/*.whl '*/entry_points.txt'  # console_scripts: reasons, reasons-mcp
unzip -p dist/*.whl '*/top_level.txt'     # the two top-level packages
unzip -p dist/*.whl '*/RECORD'            # every file in the wheel + sha256
```

What to verify against the `pyproject.toml`:

| Check | Expected |
|---|---|
| Top-level packages | Exactly `reasons/` and `reasons_lib/` |
| `reasons/__init__.py` present | Contains only the three dataclasses: `Justification`, `Node`, `Nogood` |
| `reasons/cli.py`, `reasons/mcp_server.py` present | Required by `[project.scripts]` — otherwise `reasons` and `reasons-mcp` entry points fail at runtime |
| `reasons_lib/__init__.py` present | Contains only `from reasons import *` |
| Extra subpackages | None, unless explicitly listed |
| `*.dist-info/METADATA` | `Requires-Python: >=3.10`; **no** `Requires-Dist:` without `; extra == ...` |
| `*.dist-info/entry_points.txt` | Exactly `reasons = reasons.cli:main` and `reasons-mcp = reasons.mcp_server:main` |
| `tests/` | Absent (default `packages` list excludes it) |
| Non-`.py` data files | Absent, because `include-package-data` is not enabled |

### 4. Verify by installation, not just by listing

Listing the zip proves presence; installing in an isolated venv proves *importability*:

```bash
python -m venv .venv-check
.venv-check/bin/pip install dist/ftl_reasons-0.59.0-py3-none-any.whl
.venv-check/bin/python - <<'PY'
import reasons, reasons_lib
print(reasons.__file__)       # .../site-packages/reasons/__init__.py
print(reasons_lib.__file__)   # .../site-packages/reasons_lib/__init__.py
print(dir(reasons_lib))       # only Justification, Node, Nogood are re-exported
PY
.venv-check/bin/reasons --help       # exercises the entry point
.venv-check/bin/pip show -f ftl-reasons
```

That last command prints the file list of the *installed* distribution, which is the definitive answer to "which modules and packages are installed."

### 5. The `reasons_lib` shim is worth a second look

`reasons_lib/__init__.py` is a single line: `from reasons import *`. That means `reasons_lib` re-exports only the names bound in `reasons/__init__.py` — i.e. `Justification`, `Node`, `Nogood` — and **nothing else**. It does not re-export `reasons.cli`, `reasons.mcp_server`, or any other submodule, because `__init__.py` does not re-export them. If code somewhere does `from reasons_lib import cli`, that import will fail after wheel install. Confirm this in the venv before publishing.

### 6. Gaps and inconsistencies in the observations

- **No documented wheel command anywhere.** `find_documented_build_commands` matched only `pip install -e ".[test]"` and `pip install ftl-reasons` — neither builds a wheel. The build step above is inferred from `pyproject.toml`, not from the repo.
- **No CI verification of the wheel.** `.github/workflows/tests.yml` exists but `find_ci_build_commands` returned no matches. So there is currently **no automated check** that the wheel contains the right files; a missing `reasons/cli.py` would only be discovered at install time.
- **`find_package_discovery_overrides` returned 0 matches**, yet `pyproject.toml` clearly contains `packages = ["reasons", "reasons_lib"]`. That pattern should have matched. Either the search did not scan `pyproject.toml`, or `pyproject.toml` was added after that observation. Do not rely on the "no overrides" result — the explicit `packages` list is the actual behavior.
- **`pyproject.toml` observation returned 34 of 35 lines** (`lines_returned: 34`, `total_lines: 35`). It's unclear whether the missing line is a trailing blank or the `[build-system]` header, which affects line-number references but not behavior.

## Topics to Explore

- [file] `pyproject.toml` — The `[tool.setuptools]` section at lines ~29–30 is the *only* place that determines what ships; confirm no `package-dir`, `include-package-data`, or `py-modules` is hiding elsewhere in the missing 35th line.
- [file] `reasons_lib/__init__.py` — Only re-exports `reasons`; verify its intended purpose (backward-compat alias?) and whether `reasons/__init__.py` should define `__all__` to control the star export.
- [file] `reasons/cli.py` and `reasons/mcp_server.py` — Referenced by `[project.scripts]`; confirm these modules and their `main` functions actually exist before building, or the wheel will install broken console scripts.
- [file] `.github/workflows/tests.yml` — Add a `python -m build --wheel` + `unzip -l` step here so wheel contents are verified on every CI run.
- [general] `setuptools-wheel-contents` — Explore how explicit `packages = [...]` interacts with subpackages and data files, and whether `include-package-data = true` plus `MANIFEST.in` is needed here.

## Beliefs

- `setuptools-is-build-backend` — `pyproject.toml` declares `build-backend = "setuptools.build_meta"` with `setuptools>=68.0`, so `python -m build` will produce a `setuptools`-built wheel.
- `explicit-packages-list-disables-autodiscovery` — `[tool.setuptools] packages = ["reasons", "reasons_lib"]` overrides setuptools auto-discovery, so only these two top-level packages (and their direct `.py` modules) are bundled.
- `wheel-has-no-runtime-dependencies` — Because `dependencies = []`, `dist-info/METADATA` in the built wheel should contain no `Requires-Dist:` lines except those tagged with `extra == ...` from `[project.optional-dependencies]`.
- `entry-points-map-to-reasons-submodules` — `[project.scripts]` maps console scripts `reasons` and `reasons-mcp` to `reasons.cli:main` and `reasons.mcp_server:main`, so the wheel's `entry_points.txt` must reference those exact module paths.
- `reasons-lib-reexports-only-init-names` — `reasons_lib/__init__.py` executes `from reasons import *`, so `reasons_lib` re-exports only `Justification`, `Node`, and `Nogood` from `reasons/__init__.py`, not `reasons.cli` or `reasons.mcp_server`.
- `no-ci-wheel-verification` — `find_ci_build_commands` returned zero matches in `.github/workflows/tests.yml`, so the wheel's file contents are not currently verified in CI.
