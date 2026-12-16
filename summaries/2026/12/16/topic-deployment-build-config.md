---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Look for Dockerfile, Cloud Run, Nix, system package lists, or CI config that selects Python and SQLite versions.

## Summary

The observations show **Python version selection in two places**, but **no explicit SQLite version selection**.

### Python version selection

1. **CI test matrix**  
   `.github/workflows/tests.yml` line 14 defines the tested Python versions:
   ```yaml
   python-version: ["3.10", "3.11", "3.12", "3.13"]
   ```
   Lines 22–23 set up each matrix version using `uv`:
   ```yaml
   - name: Set up Python ${{ matrix.python-version }}
     run: uv python install ${{ matrix.python-version }}
   ```
   This is the only CI workflow present under `.github/workflows`.

2. **Package metadata**  
   `pyproject.toml` line 11 declares the minimum supported Python version:
   ```toml
   requires-python = ">=3.10"
   ```
   So the project supports Python 3.10+, and CI verifies 3.10 through 3.13.

### SQLite version selection

No explicit SQLite version selection was found in the observed configuration.

Evidence:

- `grep_ci_python_sqlite_packages_yml` searched for SQLite, system package installation, Docker, Nix, Cloud Run, etc. and only matched the Python matrix and `uv python install` lines in `.github/workflows/tests.yml`.
- `grep_toml_python_sqlite` only found `requires-python` in `pyproject.toml:11`; no `sqlite` or `libsqlite` pin.
- `grep_config_docker_nix_cloud_sqlite` returned `total_count: 0`.
- `grep_nix_files` returned `total_count: 0`.
- `grep_ci_python_sqlite_packages_yaml` returned `total_count: 0`.
- The top-level file listing does not show a `Dockerfile`, `cloudbuild.yaml`, Nix expression, or system package list.

So, based on these observations, **SQLite is not pinned or installed explicitly by the repository configuration**. If the code relies on Python’s standard-library `sqlite3`, then the SQLite version is whatever is bundled with the Python runtime installed by `uv` in CI and on the developer/deployment environment. The observations do not show what that bundled SQLite version is.

### What is missing

To fully answer “what SQLite version is selected?”, we would need:

- Full contents of `.github/workflows/tests.yml`
- Search results for `sqlite3` imports/usages in the codebase
- Any deployment configuration outside the observed top-level listing
- The SQLite version bundled with the specific Python builds installed by `uv`

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Confirm there is no additional system package or SQLite setup outside the grep matches.
- [file] `pyproject.toml` — Review Python version constraints and optional dependencies for runtime assumptions.
- [general] `sqlite3-usage` — Search the code and tests for `sqlite3` imports to determine whether SQLite version compatibility matters.
- [general] `uv-python-sqlite-bundling` — Determine which SQLite version is bundled with the CPython builds `uv` installs for Python 3.10–3.13.
- [general] `runtime-deployment-config` — Search outside the observed top-level files for Docker, Cloud Run, Nix, or system-package configuration that may select Python or SQLite.

## Beliefs

- `python-version-selected-by-ci-matrix` — `.github/workflows/tests.yml:14` defines CI Python versions 3.10, 3.11, 3.12, and 3.13.
- `ci-installs-python-with-uv` — `.github/workflows/tests.yml:22-23` sets up each matrix Python version via `uv python install`.
- `pyproject-minimum-python-is-3-10` — `pyproject.toml:11` declares `requires-python = ">=3.10"`.
- `no-explicit-sqlite-pin-observed` — None of the returned configuration or grep results contain a SQLite or libsqlite version pin.
- `no-docker-cloudrun-nix-package-config-observed` — The observed top-level listing and config grep show no Dockerfile, Cloud Run/cloudbuild, Nix, or apt/apk/yum system package configuration.
