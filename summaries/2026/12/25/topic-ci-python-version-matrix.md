---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Search all CI/test configs such as `tox.ini`, `noxfile.py`, `.gitlab-ci.yml`, or Hatch config for Python version matrices.

# Python Version Matrix Search — Findings

## TL;DR

There is **no Python version matrix anywhere in this repo's CI configuration**. The only Python version constraint is a floor declared in `pyproject.toml`, and the single GitHub workflow appears to run on one Python version at most. Nothing in the repo actually *verifies* compatibility across the claimed range.

## What exists

**One CI workflow.** The `.github/workflows` directory contains exactly one file — `tests.yml` (`total_entries: 1`). There are no other workflow files.

**One Python version declaration.** `pyproject.toml` declares, in the `[project]` table (0-indexed line 10):

```toml
requires-python = ">=3.10"
```

This is a floor with **no upper bound** — anything from 3.10 onward is *claimed* to work, but no CI config tests that claim across versions.

## What doesn't exist (per the greps)

- **No matrix strategy.** Greps for `python-version|matrix|strategy` across `.yml` and `.yaml` files returned **0 matches**. If `tests.yml` used `actions/setup-python` with a `strategy.matrix` block, both `python-version` and `strategy` would have matched. So CI does not fan out across Python versions — at best it pins one, or relies on the runner's default.
- **No tox / nox / hatch.** The grep for `tox|nox|hatch|Python 3` in docs returned 0 matches. Combined with the fact that pytest config lives directly in `pyproject.toml` (`[tool.pytest.ini_options]`, `testpaths = ["tests"]`, line 33), the test entry point appears to be plain `pytest` — not a multi-environment runner.
- **No classifiers.** `pyproject.toml` has no `classifiers` section, so there are no `Programming Language :: Python :: 3.x` trove entries advertising per-minor-version support anywhere.

## Caveats — what the observations don't prove

1. **`tests.yml` was never actually read.** We only know it exists. The zero-match grep *suggests* no matrix, but a grep miss could also mean the grep ran over a limited path set. To know how Python is installed (e.g., `actions/setup-python` with `python-version: "3.12"` vs. a runner default), the file must be read directly.
2. **Root-level config files weren't enumerated.** The directory listing covered only `.github/workflows`. The existence (or absence) of `tox.ini`, `noxfile.py`, `.gitlab-ci.yml`, `hatch.toml`, `setup.cfg`, or `azure-pipelines.yml` at the repo root was **not** directly checked — only indirectly via the docs grep, which is weak evidence.
3. **One grep contradicts the file content.** `grep_python_version_specs_in_toml` reported 0 matches for `requires-python`, yet `pyproject.toml` plainly contains that exact string on line 10. That's a false negative — likely a pattern-escaping or path-scoping issue in the grep tooling. Treat the direct file read as authoritative, and apply the same skepticism to the `.yml`/`.yaml` zero-match results before relying on them.

## Practical implication

The repo's effective compatibility contract is: *"works on ≥3.10, tested on whatever single Python version `tests.yml` happens to use."* If 3.11–3.13 support actually matters, either a matrix needs to be added to `tests.yml`, or the `requires-python` floor is aspirational and unenforced.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The sole CI workflow; reading it will confirm which Python version is installed, which extras (`test` vs `test-pg`) are exercised, and whether the grep truly missed a matrix.
- [general] `root-ci-config-audit` — Enumerate the repo root for `tox.ini`, `noxfile.py`, `.gitlab-ci.yml`, `hatch.toml`, `setup.cfg`, and `azure-pipelines.yml` to definitively rule out other test runners.
- [file] `pyproject.toml` — The `[project.optional-dependencies]` groups (test, test-pg, cluster, mcp, api, llm) define what a CI matrix would need to install per job.
- [general] `python-version-matrix-design` — Decide whether to add a 3.10–3.13 matrix to `tests.yml`, since the `>=3.10` floor currently has no enforcement anywhere in CI.
- [general] `grep-tool-reliability` — Investigate why the TOML grep returned a false negative for `requires-python` before trusting other zero-match grep results.

## Beliefs

- `repo-contains-single-github-workflow` — `.github/workflows` contains exactly one CI file, `tests.yml`, and no other workflow definitions.
- `ftl-reasons-requires-python-ge-310` — `pyproject.toml` line 10 (0-indexed) declares `requires-python = ">=3.10"` with no upper bound.
- `ci-lacks-python-version-matrix` — No `.yml`/`.yaml` file in the repo contains `python-version`, `matrix`, or `strategy` tokens, so CI tests at most one Python version.
- `pyproject-omits-python-classifiers` — `pyproject.toml` declares no trove classifiers, so supported minor Python versions are advertised nowhere in package metadata.
- `pyproject-configures-pytest-directly` — Pytest configuration lives in `pyproject.toml` (`[tool.pytest.ini_options]`, `testpaths = ["tests"]`), indicating tests execute via plain pytest rather than a tox/nox environment runner.
