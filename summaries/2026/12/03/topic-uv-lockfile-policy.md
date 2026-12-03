---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Decide whether `uv.lock` should be committed; this is the prerequisite for reproducible `uv` CI and `--frozen`.

## Decision

**Commit `uv.lock`.** It should not be listed in `.gitignore`.

The current repository state is not set up for reproducible `uv` CI or `--frozen`: `.gitignore` ignores `uv.lock` at line 9, and the only CI `uv` command runs without a frozen/locked flag.

## Why

- `.gitignore` line 9 contains `uv.lock`, so the lockfile will not be tracked unless that entry is removed. `grep_uv_lock_references` confirms the only `uv.lock` reference in the observed files is that `.gitignore` entry.
- `.github/workflows/tests.yml` line 26 runs:
  ```bash
  uv run --extra test pytest tests/ -v
  ```
  There is no `--frozen` or `--locked`, so CI is allowed to resolve/update dependencies.
- `pyproject.toml` line 15 defines the test extra as:
  ```toml
  test = ["pytest", "pytest-cov", "pyyaml"]
  ```
  These are unpinned, so without a committed lockfile CI can pick newer versions over time.
- `grep_frozen_usage` finds no CI usage of `--frozen`; it only finds Python-level `frozen=True` in `reasons/pubsub.py` and `frozenset` in `reasons/api.py`.
- `CLAUDE.md` and `README.md:191` both document uv-based test execution, so the project already expects `uv` to be the environment/dependency tool. Locking that environment in CI is consistent with that workflow.

A tracked `uv.lock` also does **not** affect downstream consumers of this library. `pyproject.toml` line 12 has `dependencies = []`, so the lockfile mostly pins development, test, and optional-extra environments. That is exactly what CI needs.

## Recommended change

1. Remove `uv.lock` from `.gitignore` line 9.
2. Generate the lockfile if needed:
   ```bash
   uv lock
   ```
3. Commit `uv.lock`.
4. Update CI to use the lockfile explicitly, for example:
   ```bash
   uv run --frozen --extra test pytest tests/ -v
   ```
   or, if you want CI to fail when the lockfile is stale:
   ```bash
   uv run --locked --extra test pytest tests/ -v
   ```

`--frozen` is only useful in CI if the lockfile is present in the checkout. Since ignored files are not checked out, the current `.gitignore` entry is a direct blocker.

## Caveat

The observations do not prove whether a local `uv.lock` file currently exists. But they do prove that it is ignored and not referenced by CI. Until that changes, CI cannot rely on a committed lockfile.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — CI currently runs `uv run --extra test` without `--frozen` or `--locked` at line 26
- [file] `pyproject.toml` — Defines empty runtime dependencies and unpinned test extras that a lockfile would pin
- [file] `.gitignore` — Line 9 ignores `uv.lock`; removing it is the concrete repo change
- [general] `uv-lockfile-operations` — Compare `uv lock`, `uv sync --locked`, and `uv run --frozen` semantics for CI
- [general] `library-vs-application-locking` — Why committing a lockfile is still useful for CI even when the package is a library

## Beliefs

- `uv-lock-is-currently-gitignored` — `.gitignore` line 9 lists `uv.lock`, and no other observed file references it except that entry.
- `ci-uses-unfrozen-uv-run` — `.github/workflows/tests.yml` line 26 runs `uv run --extra test pytest tests/ -v` without `--frozen` or `--locked`.
- `test-extra-has-unpinned-dependencies` — `pyproject.toml` line 15 defines the test extra as `pytest`, `pytest-cov`, and `pyyaml` without version constraints.
- `frozen-is-not-used-in-ci` — `grep_frozen_usage` finds only Python `frozen=True` and `frozenset`, not any uv CI frozen flag.
- `committing-uv-lock-enables-frozen-ci` — A tracked `uv.lock` is required for the CI checkout to contain the lockfile that `uv run --frozen` uses.
