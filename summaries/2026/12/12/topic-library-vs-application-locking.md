---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Why committing a lockfile is still useful for CI even when the package is a library

## Why a lockfile is still useful for CI in a library

A lockfile is not primarily for downstream users of a library. It is for **the environment you develop and test in**. Those are different contracts:

- `pyproject.toml` describes what consumers are allowed to install.
- A lockfile describes exactly what CI and maintainers actually installed for a given commit.

In this repo, `pyproject.toml` line 12 has `dependencies = []`, so the library has no mandatory runtime dependencies. The optional extras are where most CI-relevant dependencies live:

- `pyproject.toml` line 15: `test = ["pytest", "pytest-cov", "pyyaml"]` — **no version pins at all**.
- `pyproject.toml` lines 16–24: extras like `pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, and `openai` use lower bounds such as `>=3.1`, `>=2.2`, etc., but not exact versions.
- `CONTRIBUTING.md` line 13 documents the development install as `pip install -e ".[test]"`.

Without a lockfile, that command resolves whatever `pytest`, `pytest-cov`, `pyyaml`, and their transitive dependencies happen to be latest at CI time. A new upstream release can turn CI red even when the library code did not change. Committing a lockfile fixes the CI/test dependency graph to a reviewed set of exact versions.

This is especially useful for a library because:

1. **It does not constrain consumers.** A lockfile is a development artifact. It does not become part of the package’s runtime dependency metadata. Users installing `ftl-reasons` still see the extras declared in `pyproject.toml`, not the lockfile.
2. **It makes CI reproducible.** If CI runs tests with the `test` extra from `pyproject.toml` line 15, a lockfile pins `pytest`, `pytest-cov`, `pyyaml`, and their transitive dependencies.
3. **It makes dependency upgrades intentional.** Upgrading a test tool becomes a PR with a lockfile diff, not an invisible upstream release.
4. **It helps caching and auditing.** CI caches keyed on a lockfile are more precise, and dependency review/security scanning can reason about exact resolved versions.
5. **It separates “tested together” from “supported together.”** The library can still declare broad compatible ranges in `pyproject.toml`, while CI verifies one exact, known-good set.

Caveat: committing a lockfile is only useful if CI actually installs from it. The observations show `.github/workflows/tests.yml` exists, but its content is not included. The pattern search reported no matches for `lock`, `uv sync`, `poetry install`, `pip install`, or `pip-compile` in CI. If that observation is accurate, CI may not be using a lock-aware install command at all, in which case the committed lockfile would be ignored until CI is changed to use it.

Also, this repo currently ignores `uv.lock`: `.gitignore` line 9 contains `uv.lock`. So the repository presently appears to be choosing **not** to commit that lockfile. The argument above is about why that policy is worth reconsidering for CI, not a claim that CI already benefits from it.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read the actual CI install and test commands; the observations only list the file and report no lock/install-command matches.
- [file] `pyproject.toml` — Review the optional-dependency ranges, especially `test`, `test-pg`, `cluster`, and `llm`, to decide which extras need locked CI jobs.
- [file] `.gitignore` — Confirm that `uv.lock` is ignored on line 9 and decide whether that should change for development/CI reproducibility.
- [general] `uv-lock-ci-pattern` — Explore how to make CI use a lockfile with commands such as `uv sync --locked` or equivalent lock verification.
- [general] `library-lockfile-policy` — Compare common library policies: commit a lockfile for dev/CI, do not publish it, and still declare broad consumer-facing ranges in package metadata.

## Beliefs

- `pyproject-declares-no-runtime-dependencies` — `pyproject.toml` line 12 sets `dependencies = []`, so the library has no mandatory runtime dependencies.
- `test-extra-has-unpinned-tools` — `pyproject.toml` line 15 declares `pytest`, `pytest-cov`, and `pyyaml` without version constraints, so CI resolution can drift unless a lockfile pins them.
- `optional-extras-use-lower-bound-specifiers` — `pyproject.toml` lines 16–24 specify optional dependencies with lower bounds such as `>=3.1`, `>=2.2`, and `>=1.0`, not exact versions.
- `uv-lock-is-gitignored` — `.gitignore` line 9 ignores `uv.lock`, so the current repository does not commit that lockfile.
- `contributing-uses-editable-test-install` — `CONTRIBUTING.md` line 13 documents `pip install -e ".[test]"` as the development install command.
