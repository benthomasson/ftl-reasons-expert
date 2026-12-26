---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Check the Codecov UI for `ftl-reasons` to see whether reports exist despite no `.codecov.yml` in the repo, and which status checks it publishes.

# Checking Codecov for `ftl-reasons`: What the Repo Predicts

## TL;DR

The codebase evidence is unambiguous: **nothing in this repo uploads coverage data to Codecov**, so the Codecov UI for `ftl-reasons` should show **no reports**, and Codecov should publish **no status checks** (`codecov/project`, `codecov/patch`, or anything else). Importantly, the missing `.codecov.yml` is a red herring — that file is optional in Codecov and only *customizes* behavior. Reports exist only if CI **uploads** them, and this repo's CI never even generates coverage data, let alone uploads it.

One caveat: everything below is a prediction from the current file snapshot. Whether *historical* reports exist on codecov.io (e.g., from a since-removed upload step) can only be confirmed by actually opening the dashboard.

## How Codecov reports come to exist

Codecov is passive. It stores and displays whatever CI uploads via the `codecov/codecov-action` step, the `codecov` CLI, or the legacy bash uploader. The config file — `.codecov.yml` at the repo root or `.github/.codecov.yml` — is optional; without it, Codecov applies defaults. Its absence never blocks reports. Status checks are posted per-commit, and only for commits that have uploaded reports.

## The evidence chain

| Observation | Result | Implication |
|---|---|---|
| `.github/` listing | Only `workflows/` and `workflows/tests.yml` (2 entries) | Rules out `.github/.codecov.yml` (one of Codecov's two config locations); `tests.yml` is the *only* workflow |
| Repo-wide grep for `codecov` | **0 matches** | No codecov-action step, no uploader invocation (the legacy `curl .../codecov.io/bash` would match), no Codecov badge in the README |
| Grep for `coverage` in workflows | **0 matches** | `tests.yml` never runs coverage or references coverage artifacts |
| Grep for `fail_under\|fail-under\|fail_ci_if_error` | **0 matches** | No coverage gate anywhere; `fail_ci_if_error` is a codecov-*action* input, so its absence corroborates no action usage |
| `pyproject.toml` line 15 | `test = ["pytest", "pytest-cov", "pyyaml"]` | pytest-cov is installable via `pip install -e ".[test]"` |
| `pyproject.toml` lines 33–34 | `[tool.pytest.ini_options]` sets only `testpaths = ["tests"]` | No `addopts = "--cov ..."`, so bare `pytest` produces **no** coverage data |
| `CONTRIBUTING.md` lines 19, 22–23 | Documented command is bare `pytest`; "no additional plugins beyond pytest-cov" | Coverage is a manual developer opt-in, not part of any documented workflow |

The causal chain: pytest-cov is installed → but CI never passes `--cov` (zero `coverage` matches in workflows) → no coverage artifact is generated → and there's no uploader step anyway (zero `codecov` matches) → Codecov receives nothing.

## What you should expect in the UI

At `https://codecov.io/gh/benthomasson/ftl-reasons` (repo URL from `CONTRIBUTING.md` line 9):

- The repo is likely **not activated**, or shows a commit list with no coverage percentages on recent commits.
- On GitHub PRs and commits: no `codecov/*` contexts among status checks; no Codecov PR comments.
- GitHub Settings → Webhooks/Apps: likely no Codecov integration.

**Which status checks would it publish if it were integrated?** With no `.codecov.yml`, only the two defaults: `codecov/project` (whole-repo coverage vs. base) and `codecov/patch` (lines touched by the PR), using default thresholds. But that's moot — no uploads means no statuses at all.

## What the observations cannot confirm

- **The Codecov UI itself is external.** No observation touches codecov.io or GitHub settings. The repo can't tell you whether the repo is claimed, whether the Codecov app is installed, or whether reports exist from history.
- **We never read `tests.yml`'s content** — we only know via greps that it lacks "coverage"/"codecov" strings. Reading it would confirm what CI actually runs.
- **Historical integration is invisible from a snapshot.** If a codecov step was removed from `tests.yml` at some point, Codecov retains old reports. Check `git log --follow .github/workflows/tests.yml`.
- **Grep case sensitivity isn't specified** — a capitalized "Codecov" in docs could theoretically be missed, though that wouldn't change CI behavior.
- **Root-level `.codecov.yml`** is ruled out by the task premise, not by an observation — note that a `.codecov.yml`'s *content* typically starts with `coverage:` and might not contain the literal string "codecov", so the content grep alone wouldn't prove its absence.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The repo's only workflow; reading it confirms exactly what CI runs (test command, Python matrix given `requires-python = ">=3.10"`) and definitively rules out any upload mechanism the greps only imply.
- [general] `ci-workflow-git-history` — Run `git log --follow -- .github/workflows/tests.yml` to see whether a Codecov upload step ever existed and was removed — the main explanation for stale reports on the dashboard.
- [general] `codecov-config-locations` — Codecov reads `.codecov.yml` from the root or `.github/.codecov.yml`; understanding that config is optional clarifies that report existence depends on uploads, not configuration.
- [file] `pyproject.toml` — The `test` (line 15) and `test-pg` (line 16) extras both bundle pytest-cov, yet `[tool.pytest.ini_options]` (line 33) has no coverage `addopts`; shows coverage is developer-opt-in only.
- [general] `codecov-ui-verification` — Visit codecov.io/gh/benthomasson/ftl-reasons and GitHub's Settings → Apps/Webhooks to confirm the repo is unclaimed and no `codecov/*` contexts appear on recent commits.

## Beliefs

- `repo-has-zero-codecov-references` — A repo-wide grep for `codecov` returns zero matches, so `ftl-reasons` contains no codecov-action step, uploader invocation, or Codecov badge anywhere.
- `tests-workflow-produces-no-coverage-data` — `.github/workflows/tests.yml` never invokes pytest with coverage flags, so CI generates no coverage artifacts that could be uploaded.
- `pytest-cov-not-wired-into-defaults` — pytest-cov appears in the `test` and `test-pg` extras of `pyproject.toml` (lines 15–16), but `[tool.pytest.ini_options]` sets only `testpaths`, so coverage is produced only when a developer explicitly passes `--cov`.
- `no-coverage-thresholds-configured` — No `fail_under`, `fail-under`, or `fail_ci_if_error` appears anywhere in the repo, so no coverage gate can fail CI.
- `codecov-reports-require-uploads-not-config` — The absence of `.codecov.yml` cannot suppress Codecov reports; only the missing upload step explains an empty Codecov page for `ftl-reasons`.
