---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: How `pyproject.toml`'s version reaches `_pkg_version("reasons")` at `reasons/cli.py:9`, and whether a lockstep test is worth writing.

## How the version actually reaches `--version`

First, a naming correction: the code at `reasons/cli.py:3204` calls `_pkg_version('ftl-reasons')`, not `_pkg_version("reasons")`. That distinction matters, because `importlib.metadata.version()` takes the **distribution name** from `pyproject.toml` (`ftl-reasons`), not the Python package/import name (`reasons`).

There's also no project-defined `_pkg_version` function — the symbol search shows 0 definitions. It's an import alias:

```python
# reasons/cli.py:13
from importlib.metadata import version as _pkg_version
```

So `_pkg_version(...)` *is* `importlib.metadata.version(...)`.

### The chain

```
pyproject.toml [project] version = "0.59.0"
        │  setuptools reads it at build/install time
        ▼
ftl_reasons-0.59.0.dist-info/METADATA   (on disk under site-packages)
        │  importlib.metadata scans sys.path for *.dist-info
        ▼
importlib.metadata.version("ftl-reasons")  →  "0.59.0"
        │  aliased at module import
        ▼
reasons/cli.py:13   from importlib.metadata import version as _pkg_version
        │  f-string evaluated eagerly when build_parser() runs
        ▼
reasons/cli.py:3204
    parser.add_argument("--version", action="version", version=f"%(prog)s {_pkg_version('ftl-reasons')}")
        │
        ▼
$ reasons --version   →   reasons 0.59.0
```

Two important consequences:

1. `pyproject.toml` is **never read at runtime**. The link between the two is the *installed* distribution metadata that setuptools generated from `pyproject.toml`. Editing `pyproject.toml` and running `reasons --version` without reinstalling will still show the old version.
2. The `f"%(prog)s {_pkg_version('ftl-reasons')}"` is evaluated when `build_parser()` is called, **not** when `--version` fires. Therefore if `ftl-reasons` is not installed at all (e.g. running from a raw source checkout without `pip install -e .`), every CLI invocation raises `PackageNotFoundError`, not just `--version`. That's a real fragility worth knowing.

3. `reasons_lib/cli.py` is a one-line wildcard re-export (`from reasons.cli import *`). Since `reasons_lib` and `reasons` are both part of the *same* distribution (`ftl-reasons`), both expose the same baked-in version string. Wildcard import also skips underscore-prefixed names, so `_pkg_version` is **not** visible in `reasons_lib.cli`'s namespace — but the `--version` argument was already constructed with the resolved string inside `reasons.cli.build_parser()`, so the re-export preserves behavior.

4. Note that `reasons/__init__.py` (58 lines, all dataclasses) defines **no `__version__` attribute**. So `importlib.metadata` is truly the only runtime version source; there is no toplevel-Version fallback.

## Is a lockstep test worth writing?

Yes — and the gap is currently wide open: `inspect_test_cli_version_coverage` searched the tests for `"version"` and found **0 matches**. Nothing protects this contract today.

The natural failure mode to guard against:

- Developer bumps `[project] version` in `pyproject.toml`, forgets to reinstall — `reasons --version` now lies in CI/release artifacts.
- Setuptools build pipeline somehow produces a wheel whose METADATA doesn't match the declared version.

A cheap test would be (Python 3.10 needs `tomli` since `requires-python = ">=3.10"` and stdlib `tomllib` is 3.11+):

```python
# pseudo-test
import tomli
from importlib.metadata import version

def test_cli_version_matches_pyproject():
    with open("pyproject.toml", "rb") as f:
        declared = tomli.load(f)["project"]["version"]
    installed = version("ftl-reasons")
    assert installed == declared
```

Caveats before you commit to writing it:

- The test only passes when `ftl-reasons` is installed in the environment. That's fine in CI that builds a wheel or does `pip install -e .`, but a bare `pytest` from a source checkout will fail with `PackageNotFoundError`. Either gate it on `importlib.util.find_spec("ftl_reasons-*.dist-info")` availability or `pytest.skip` when not installed.
- It doesn't validate `pyproject.toml` in isolation — it validates `pyproject.toml` vs. *the install state*. That's actually the property you want to test at release time; a shorter version-string sanity check (`assert version("ftl-reasons")` is a valid PEP 440 version) is not a substitute, because it doesn't catch drift.
- The other visible CLI surface — the `%(prog)s` placeholder in the f-string — depends on how the parser is invoked (`reasons`, `reasons-lib`, `python -m reasons.cli`). If you want to test the actual human-facing output, capture `build_parser().parse_args(["--version"]) → SystemExit` and assert stdout startswith the installed version; but that's a stricter test than required.

Verdict: **yes, worth writing** — one small test, gated on the package being installed, keeps `pyproject.toml` and the CLI's advertised version in lockstep and specifically catches the "version bumped but not reinstalled" class of bugs that no other test in the repo currently exercises.

## Topics to Explore

- [file] `pyproject.toml` — Only 35 lines; the entire version contract (`[project] version = "0.59.0"`, `[tool.setuptools] packages`) lives here and is the input to the chain above
- [function] `reasons/cli.py:build_parser` — The enclosing function of line 3204; confirms when `_pkg_version('ftl-reasons')` is evaluated (parser construction) and how `--version` is wired
- [file] `reasons/__init__.py` — Confirms there is no `__version__` attribute, so `importlib.metadata` is the sole runtime source; worth cross-checking against a release-process doc
- [general] `release-process` — How the version is bumped, whether reinstall is part of the flow, and whether CI builds a wheel that gets its METADATA validated
- [general] `editable-install-vs-wheel-version` — Whether devs run `pip install -e .` locally; if not, the eager-evaluation of `_pkg_version` at line 3204 will crash the whole CLI, not just `--version`

## Beliefs

- `cli-pkg-version-is-importlib-metadata` — `_pkg_version` at `reasons/cli.py:13` is an alias for `importlib.metadata.version`, not a project-defined function (0 definitions found).
- `cli-version-reads-ftl-reasons-distribution` — The `--version` value comes from `importlib.metadata.version("ftl-reasons")` at `reasons/cli.py:3204`, keyed on the distribution name, not the import package name `reasons`.
- `pyproject-version-populates-dist-metadata` — `pyproject.toml`'s `[project] version = "0.59.0"` reaches the CLI only via setuptools-written `.dist-info/METADATA`; it is never read from `pyproject.toml` at runtime.
- `reasons-init-lacks-version-attribute` — `reasons/__init__.py` (58 lines, dataclasses only) exposes no `__version__`, so `importlib.metadata` is the sole runtime version source.
- `version-lockstep-test-is-absent` — A test-tree search for `"version"` returned 0 matches, so nothing currently asserts that `pyproject.toml` and `importlib.metadata.version("ftl-reasons")` agree.
