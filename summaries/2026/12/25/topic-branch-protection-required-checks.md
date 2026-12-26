---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Inspect branch protection / rulesets on `main` to see whether any coverage-related check (e.g., `codecov/project`) is a required merge gate.

# Is a coverage check a required merge gate on `main`?

## Short answer

**Nothing in this repository produces a coverage-related check, so `codecov/project` cannot be a required merge gate — there is no check by that name for GitHub to require.** The only possible source of required status checks is `.github/workflows/tests.yml`. But note the limit of this inspection: branch protection and rulesets live in GitHub's *server-side settings*, which a file-tree walk cannot see. The observations prove the repo-side half of the question; the server-side half needs the API.

(Line references below use the 0-indexed offsets reported by the file reads.)

## The evidence, piece by piece

### 1. One workflow, no rulesets-as-code

The `.github/` tree contains exactly two entries: `workflows/` and `workflows/tests.yml`. That means:

- `tests.yml` is the **only** GitHub Actions workflow, hence the only thing that can create check runs / status contexts on a PR.
- There is **no `.github/rulesets/` directory**. GitHub's "repository rulesets as code" feature materializes ruleset YAML there. The repo-wide grep for `branch.?protect|required.?status|ruleset` returned **0 matches**, so no ruleset is stored in-repo and no documentation (including `CONTRIBUTING.md`) mentions required checks or branch protection.

### 2. Zero codecov references — Codecov was never integrated

A repo-wide grep for `codecov` returns **0 matches**. For a `codecov/project` status to exist, three things must happen: CI generates a coverage report, that report is uploaded to Codecov (typically via a `codecov/codecov-action` step), and Codecov posts statuses back to the PR. Zero matches means there is no upload step (not in `tests.yml`), no `.codecov.yml`, and **not even a README badge** — a badge URL contains the string `codecov` and would have matched. The `codecov/project` context has never been produced for this repo.

This matters mechanically: branch protection matches required checks against names that CI actually reports. Requiring a check that never reports leaves every PR stuck on "Expected — Waiting for status to be reported" and blocks all merges. So if PRs merge at all, `codecov/project` is not required.

### 3. pytest-cov is installed, but coverage is unconfigured and ungated

`pyproject.toml` declares `pytest-cov` in two extras — line 14 (`test = ["pytest", "pytest-cov", "pyyaml"]`) and line 17 (`test-pg = ["psycopg[binary]>=3.1", "pytest", "pytest-cov"]`). But the file's entire pytest config is two lines (32–33):

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
```

There is no `addopts = [..., "--cov", ...]`, no `[tool.coverage.run]` / `[tool.coverage.report]` sections, no `fail_under`. And a repo-wide grep for `coverage` also returns **0 matches** — no `.coveragerc`, no thresholds, nothing in the workflow file either.

One caveat: a literal-string grep for `coverage` wouldn't catch a bare `--cov=reasons` flag in `tests.yml`, since that string doesn't contain the word. So coverage might be *measured* in CI. But even if it is, the zero `codecov` matches prove it is never *reported* to anything that could gate a merge.

### 4. The documented PR gate is plain pytest

`CONTRIBUTING.md` states the repo's own merge expectations in "Submitting changes" (lines 24–30): branch from `main`, add tests, **"Make sure the full test suite passes (`pytest`)"** (line 28), open a PR. No coverage percentage, no required-check names, no Codecov. Line 21–22 ("The project uses pytest with no additional plugins beyond pytest-cov") confirms pytest-cov is a local-testing convenience, not a gate.

## What this inspection cannot see

Branch protection on `main` and repo rulesets are configured in **Settings → Branches / Rules → Rulesets** — server-side, invisible to the file tree unless deliberately stored as code (which, per the greps, they are not here). So repo inspection proves *"no repo-side coverage check exists"* but cannot prove *"no required checks exist at all."* The `main` branch could still require, e.g., the `tests` job from `tests.yml` to pass.

The definitive answer requires:

```bash
gh api repos/benthomasson/ftl-reasons/branches/main/protection   # classic protection
gh api repos/benthomasson/ftl-reasons/rulesets                   # rulesets
```

Inspect `required_status_checks.contexts` for anything resembling `codecov/project` or `coverage`. Given the evidence, any required contexts can only be job names produced by `tests.yml`.

## What's missing from the observations

1. **Contents of `.github/workflows/tests.yml`** — we know it exists and contains no `codecov`/`coverage` strings, but not its job IDs (which become the actual check names protection could require), its triggers (`on: pull_request`? branch filters for `main`?), or whether it uses bare `--cov` flags.
2. **GitHub API / settings data for branch protection and rulesets** — the actual subject of the question, not derivable from files.
3. **Org-level rulesets** — the clone URL in `CONTRIBUTING.md` line 8 (`https://github.com/benthomasson/ftl-reasons.git`) suggests a personal-user repo, where org rulesets don't apply, but repo-level rulesets still could.

## Bottom line

`codecov/project` is not a required merge gate — Codecov was never integrated (0 matches), coverage is never configured or uploaded despite pytest-cov being installed, and the documented gate is plain `pytest` success. If `main` has any protection at all, its required checks can only reference job names from `.github/workflows/tests.yml`. Confirm the server-side half with the API calls above.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The only CI workflow; read it to learn its job IDs (the actual check names protection could require), its triggers, and whether it passes bare `--cov` flags the string grep couldn't catch.
- [general] `branch-protection-api` — Query `repos/benthomasson/ftl-reasons/branches/main/protection` and `/rulesets` to see `required_status_checks`, which no amount of repo-file inspection can reveal.
- [file] `pyproject.toml` — Confirm the absence of `[tool.coverage.*]` and `addopts`, and how pytest-cov (line 14, `test` extra) sits declared but unused by any gate.
- [general] `rulesets-as-code` — GitHub's `.github/rulesets/*.yml` convention that makes merge gating inspectable in-repo; its absence here is exactly why the answer must come from the API.
- [diff] `add-codecov-gate` — Sketch the minimal change that would make `codecov/project` a real required gate (codecov-action step in tests.yml + ruleset entry + thresholds) to understand precisely what's missing today.

## Beliefs

- `repo-has-zero-codecov-references` — A repo-wide grep for `codecov` returns zero matches, so no CI step can produce a `codecov/project` status on any PR.
- `tests-yml-is-sole-check-producer` — `.github/workflows/tests.yml` is the repository's only GitHub Actions workflow, making it the only possible source of required status check contexts on `main`.
- `pytest-cov-declared-without-coverage-config` — `pyproject.toml` declares pytest-cov in the `test` and `test-pg` extras but contains no `[tool.coverage.*]` sections, `addopts`, or `fail_under`, so coverage is never configured or enforced by repo config.
- `branch-protection-not-materialized-in-repo` — No `.github/rulesets/` files or branch-protection references exist in the repository, so any required-check gating on `main` lives solely in GitHub's server-side settings.
- `contributing-defines-gate-as-pytest-pass` — CONTRIBUTING.md's PR checklist requires the full pytest suite to pass and mentions no coverage threshold, consistent with the absence of coverage gating in CI.
