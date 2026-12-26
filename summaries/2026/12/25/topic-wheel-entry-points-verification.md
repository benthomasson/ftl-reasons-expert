---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Add the `python -m build` plus `unzip entry_points.txt` check to CI so packaging regressions are caught automatically.

# Adding a packaging regression gate to CI

## What the task means

The repo currently has exactly one workflow file, `.github/workflows/tests.yml`, and nothing in it validates that the project *packages correctly*. The task is to add a step (or a small job) that:

1. Runs `python -m build` to produce the sdist and wheel, and
2. Unzips the wheel and asserts that `entry_points.txt` — the file pip reads to create the `reasons` and `reasons-mcp` commands — contains exactly what `pyproject.toml` promises.

Today, the 211 pytest tests (per `CLAUDE.md`) run against the **source tree** (`uv run --extra test pytest tests/ -v`). They import `reasons` directly, so a wheel that installs zero working commands would pass the entire suite. This check closes that gap by validating the *artifact*, not the code.

## The two pieces

### 1. `python -m build`

The PyPA `build` frontend reads the `[build-system]` table in `pyproject.toml` (lines 1–3: `setuptools>=68.0`, backend `setuptools.build_meta`), provisions the backend in an isolated venv, and writes:

- `dist/ftl_reasons-0.59.0.tar.gz` (sdist)
- `dist/ftl_reasons-0.59.0-py3-none-any.whl` (pure-Python wheel — `dependencies = []` on line 12, so the build is fast and needs no network beyond setuptools)

Two useful properties:

- `python -m build` builds the wheel **from the sdist** by default, so one command also exercises sdist completeness — a module missing from the sdist won't silently appear in the wheel.
- The setuptools pin is a floor (`>=68.0`), so CI builds with whatever setuptools is *current*. That's exactly where deprecation-turned-error regressions surface before a release attempt.

### 2. The `unzip entry_points.txt` check

A wheel is a zip archive. Setuptools renders `[project.scripts]` (pyproject.toml lines 26–28) into `entry_points.txt` inside the wheel's `.dist-info` directory:

```
[console_scripts]
reasons = reasons.cli:main
reasons-mcp = reasons.mcp_server:main
```

pip reads *this file* to generate the `reasons` / `reasons-mcp` executables. Note the directory name derives from the **distribution** name (`ftl-reasons` → normalized `ftl_reasons-0.59.0.dist-info`), not the import package `reasons` — a detail that matters when writing the glob.

## Concrete sketch

```yaml
  packaging:
    runs-on: ubuntu-latest   # unzip is preinstalled
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }   # any >=3.10 works; wheel is py3-none-any
      - run: pip install build
      - name: Build sdist + wheel
        run: python -m build
      - name: Assert console scripts survived packaging
        run: |
          unzip -p dist/ftl_reasons-*.whl '*dist-info/entry_points.txt' > ep.txt
          cat ep.txt
          grep -qx 'reasons = reasons.cli:main' ep.txt
          grep -qx 'reasons-mcp = reasons.mcp_server:main' ep.txt
```

Failure modes this turns red:

- `python -m build` fails → malformed metadata, missing `README.md` (referenced line 9), a package directory from line 31 (`packages = ["reasons", "reasons_lib"]`) that no longer exists, or backend breakage.
- `unzip -p` matches nothing → `[project.scripts]` was dropped or the section was mangled.
- A `grep -qx` misses → the mapping changed (renamed module, moved `main`, renamed script).

## Why this repo specifically is exposed

- **Three-way name mismatch**: distribution `ftl-reasons` (line 6), import packages `reasons`/`reasons_lib` (line 31), commands `reasons`/`reasons-mcp` (lines 27–28). Any link in that chain can break independently and silently.
- **A rename already happened once**: `CLAUDE.md` records the project was renamed from "rms" to "reasons". Entry points are precisely what breaks in module renames, and there's no guard against a repeat.
- **No existing packaging steps**: the search for `twine|sdist|wheel|pip install|-m build` found nothing — though see the caveat below.

## What the check does *not* catch

It validates the **declaration**, not **resolution**. Notably, `reasons-mcp = "reasons.mcp_server:main"` (line 28) targets a module that does **not** appear in `CLAUDE.md`'s structure listing of `reasons/` (which shows `cli.py` but no `mcp_server.py`). If that module is missing, `entry_points.txt` still contains the correct line, the check passes, and the installed `reasons-mcp` crashes on import. Closing that gap needs an install smoke test: `pip install dist/*.whl && reasons --help`.

## What the observations can't tell us

- **The actual content of `.github/workflows/tests.yml` is unknown.** The `ci_workflow_structure` search for `name:|runs-on:|uses:|run:` returned **zero** matches — impossible for a functioning workflow. The same applies to `find_entry_point_references` searching for `project.scripts` and finding nothing, even though pyproject.toml line 26 literally contains `[project.scripts]`. Conclusion: the grep tooling didn't index `pyproject.toml` or the YAML workflow. So we don't know the existing jobs, matrix, triggers, or whether CI uses `uv` (locally it does, per `CLAUDE.md`; `uv build` would be an equivalent frontend). The standalone job above must be adapted to the real file.
- Whether `reasons/mcp_server.py` and `reasons/cli.py:main` actually exist.
- Whether `README.md` is committed (line 9 references it; a missing file fails the build).
- Whether any release/publish workflow exists (the "no twine" result carries the same YAML-indexing caveat).

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The repo's only workflow; its content wasn't captured by the searches, so read it to see existing jobs, the Python matrix, and whether CI standardizes on `uv` before inserting the packaging job.
- [function] `reasons/cli.py:main` — The import target behind the `reasons` script; confirm it exists and check its `--help` behavior, since the `entry_points.txt` assertion cannot detect a missing or moved `main`.
- [general] `wheel-metadata-layout` — How `.dist-info/entry_points.txt` is generated from `[project.scripts]` and consumed by pip; this defines exactly what the unzip assertion proves and doesn't.
- [diff] `pyproject.toml` — Git history of lines 26–28 to see whether the rms→reasons rename ever touched the scripts table — direct evidence of how real the regression risk is.
- [general] `install-smoke-test` — Extending the check with `pip install dist/*.whl && reasons --help && reasons-mcp --help` to validate entry-point resolution, closing the gap for the `reasons.mcp_server` target.

## Beliefs

- `ci-contains-single-workflow` — `.github/workflows/` contains exactly one file, `tests.yml`, so the packaging check must either extend it or be added as a new sibling workflow.
- `project-scripts-contains-two-console-scripts` — `pyproject.toml` lines 26–28 declare exactly two console scripts, `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`, and these are the literal lines the CI assertion must grep for.
- `dist-info-name-maps-to-distribution-name` — The wheel's metadata directory is `ftl_reasons-0.59.0.dist-info` (derived from `name = "ftl-reasons"` and `version = "0.59.0"`, lines 6–7, with hyphens normalized to underscores), not from the import package `reasons`, so the unzip glob must target `ftl_reasons-*`.
- `entry-points-check-verifies-declaration-not-resolution` — The unzip assertion passes even if `reasons/mcp_server.py` is absent; only an install-and-run smoke test can catch a broken entry-point target.
- `tests-import-from-source-tree` — The 211-test suite runs against the working tree via `uv run --extra test pytest tests/ -v`, so no existing test fails when the wheel is broken — the gap this CI addition closes.
