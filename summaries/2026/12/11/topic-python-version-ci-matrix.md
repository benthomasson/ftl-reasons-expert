---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Confirm which Python versions are actually tested, since `pyproject.toml` only declares `>=3.10`.

## Short answer

You **cannot confirm the actual tested Python versions** from the available observations. `pyproject.toml` only declares install compatibility:

- `requires-python = ">=3.10"` in the `[project]` table — this is a package metadata lower bound, not a CI test matrix.

The only CI workflow file is `.github/workflows/tests.yml`, but the provided greps found **zero matches** for `python-version`, `python_version`, `3.10`/`3.11`/`3.12`/`3.13`, or `matrix` in workflow files. So there is no evidence in the observations that CI explicitly tests multiple Python versions.

## Evidence

- `.github/workflows/tests.yml` is the sole file in `.github/workflows` (`total_entries: 1`).
- `grep_workflow_python_versions_yml` returned `total_count: 0` for the Python-version/matrix pattern.
- `grep_workflow_python_versions_yaml` also returned `total_count: 0`.
- In the returned `pyproject.toml` content:
  - `requires-python = ">=3.10"` appears at returned-content line 10 in `[project]`.
  - The `test` extra is `["pytest", "pytest-cov", "pyyaml"]` at returned-content line 14.
  - `[tool.pytest.ini_options]` only sets `testpaths = ["tests"]` around returned-content lines 32–33.
- `grep_contributing_supported_python` and `grep_readme_supported_python` both returned `total_count: 0`, so the observed documentation does not state supported/tested Python versions.

## Conclusion

The actual tested Python versions are **unconfirmed**. The workflow may be using the GitHub runner’s default Python, a container image, a reusable workflow, `tox`/`nox`, or another command that the grep did not match. To answer definitively, inspect the full `.github/workflows/tests.yml` and recent CI run logs.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read the full workflow for `actions/setup-python`, `strategy.matrix`, container images, `tox`/`nox`, env vars, and default runner Python.
- [general] `ci-python-version-matrix` — Search all CI/test configs such as `tox.ini`, `noxfile.py`, `.gitlab-ci.yml`, or Hatch config for Python version matrices.
- [general] `recent-ci-run-logs` — Check GitHub Actions logs or artifacts to see the actual `python --version` used in recent test runs.
- [file] `pyproject.toml` — Verify whether classifiers or other metadata mention Python versions; the observed snippet has none.
- [file] `README.md` — Check badges or documentation for Python support claims, even though the observed grep found no matches.

## Beliefs

- `pyproject-declares-python-minimum` — `pyproject.toml` sets `requires-python = ">=3.10"` in `[project]`.
- `workflow-version-grep-empty` — The provided grep for Python version/matrix patterns in `.github/workflows/tests.yml` returned zero matches.
- `test-extra-lacks-version-runner` — The `test` optional dependency group contains `pytest`, `pytest-cov`, and `pyyaml`, with no observed multi-version test runner dependency.
- `pytest-config-does-not-set-python-version` — `[tool.pytest.ini_options]` only sets `testpaths = ["tests"]`; it does not configure tested Python versions.
- `tested-python-versions-unconfirmed` — No observed file explicitly identifies which Python versions are exercised by CI.
