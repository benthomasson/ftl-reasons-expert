---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Coverage or artifact collection could be configured outside the repository via org-level CI, Codecov, or required checks.

## Explanation

The observation states a *gap* rather than a fact about in-repo configuration: the repository itself defines no coverage collection, but such collection could still exist one layer up (organization settings, GitHub App, or branch protection rules). Let's see what the repo actually shows and what it doesn't.

### What the repository shows

1. **Only one CI workflow exists**: `.github/workflows/tests.yml` (only entry in `.github/workflows`).
2. **No coverage, codecov, artifact, or upload references in CI**: the pattern search over `.github/workflows` (`coverage|codecov|artifact|upload|pytest|required checks|branch protection`) returned **0 matches**. So `tests.yml` does not — on the evidence we have — run `pytest --cov`, upload an artifact, or invoke Codecov.
3. **No repo-level coverage config**:
   - `pyproject.toml` declares `pytest-cov` as a test extra: `test = ["pytest", "pytest-cov", "pyyaml"]` under `[project.optional-dependencies]` — so the tooling is *available* but not *driven*.
   - The closing `[tool.pytest.ini_options]` section sets only `testpaths = ["tests"]` — **no `addopts` with `--cov`**, no `[tool.coverage.*]` section.
   - Root listing has **no `.coveragerc`, `.codecov.yml`, `tox.ini`, `setup.cfg`, or `pytest.ini`**.
4. **Docs contradict the absence**: `CONTRIBUTING.md` (the `## Running tests` section) says *"The project uses pytest with no additional plugins beyond pytest-cov."* — i.e., coverage was anticipated.
5. **README tests command is bare**: `uv run --extra test pytest tests/ -v` — no `--cov`, no report path.
6. **No hits in docs/config**: the search across docs/config for `coverage|codecov|artifact|required checks|branch protection` returned 0 matches.

So the repo's own artifacts form a consistent picture: **pytest-cov is a declared dependency, but nothing in the repo turns it on or uploads its output.**

### Why "outside the repository" is the remaining explanation

Because in-repo config is silent, any coverage/artifact production would have to originate from a layer the repository listing cannot see:

- **Organization-level reusable workflows / required workflows** — an org can host a `.github` repo with a shared workflow and (via rulesets) require it to run on every PR in every repo. The repo would only need `.github/workflows/tests.yml` (which exists) and would not need to include the coverage step itself.
- **Codecov GitHub App installed org-wide** — Codecov can be configured at the org level, and its status checks (`codecov/project`, `codecov/patch`) can appear on PRs without a `.codecov.yml` in the repo. However, Codecov normally still needs the CI to emit a coverage report file and upload it; the *dashboard*, *thresholds*, and *comment* settings can all live outside the repo.
- **Required status checks / branch protection (org rulesets)** — an org can require a check like `codecov/project` to pass before merge. This is entirely repo-external and would be invisible in the file tree.

The phrase is essentially saying: *"Don't conclude from the absence of in-repo coverage config that coverage isn't being collected — it could be layered in from org settings."*

### What the observations cannot confirm (missing evidence)

- The **contents** of `.github/workflows/tests.yml`. We only have a pattern-search result (0 matches), not the file's `name`, `on:`, or `jobs:` block. A workflow could be a thin `uses:` call to an org reusable workflow whose name doesn't match the search pattern.
- **GitHub org settings**: org rulesets, required workflows, and branch protection are not in the repo tree.
- **Codecov dashboard / org settings**: no `.codecov.yml` exists locally, but the Codecov *service-side* config is not observable from files.
- **The org's `.github` repository**, which would hold any shared workflow used by `tests.yml`.
- **Git history / previous commits** that might show a `--cov` step that was moved out of the repo.

Without the actual `tests.yml` and GitHub/Codecov settings, the most defensible reading is: **the repo declares pytest-cov but does not activate it; external configuration is plausible but unverified.**

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read the full file: does it call an org reusable workflow, set any env for coverage, or just run `pytest`? This is the single most direct way to falsify the "coverage is external" claim.
- [file] `pyproject.toml` — Verify there is no `[tool.coverage.*]` section, and confirm `pytest-cov` sits only in the `test`/`test-pg` extras (i.e., available, not scheduled).
- [general] `org-level-workflow-inheritance` — Investigate whether the owning GitHub org has a `.github` repo with reusable workflows and whether rulesets mark any of them required.
- [general] `codecov-dashboard-audit` — Check the Codecov UI for `ftl-reasons` to see whether reports exist despite no `.codecov.yml` in the repo, and which status checks it publishes.
- [general] `branch-protection-required-checks` — Inspect branch protection / rulesets on `main` to see whether any coverage-related check (e.g., `codecov/project`) is a required merge gate.

## Beliefs

- `pytest-cov-is-declared-as-test-dependency` — `pyproject.toml` lists `pytest-cov` in the `test` and `test-pg` optional-dependency groups, so the tooling is installed by `pip install -e ".[test]"` / `uv run --extra test`.
- `pytest-config-declares-no-coverage-addopts` — The `[tool.pytest.ini_options]` section of `pyproject.toml` sets only `testpaths = ["tests"]`; there is no `addopts = "--cov ..."` and no `[tool.coverage.*]` section.
- `ci-has-no-coverage-or-artifact-upload` — The pattern search over `.github/workflows` for `coverage|codecov|artifact|upload|...` returns 0 matches, so `tests.yml` does not contain an explicit coverage/upload step.
- `repo-has-no-codecov-or-coveragerc-config` — The repo root contains no `.codecov.yml`, `.coveragerc`, `tox.ini`, `setup.cfg`, or `pytest.ini`, ruling out in-tree coverage configuration.
- `contributing-documents-pytest-cov-usage` — `CONTRIBUTING.md` explicitly says the project uses pytest "with no additional plugins beyond pytest-cov," indicating coverage was anticipated even though it is not wired up in-repo.
