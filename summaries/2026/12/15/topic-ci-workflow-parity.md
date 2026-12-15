---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Compare `.github/workflows/` invocation against the documented `pytest` command; divergence means the doc's merge gate is stale.

## Comparison: CI invocation vs. documented `pytest` command

Short answer: **there is a real divergence, and the stale merge-gate documentation is `CONTRIBUTING.md`.** The GitHub Actions workflow runs three pytest invocations, while `CONTRIBUTING.md` tells contributors that bare `pytest` is the full test suite. The README and CLAUDE instructions match the main CI command, but they do not document the PostgreSQL and cluster-specific CI jobs.

The workflow directory contains only one file, `.github/workflows/tests.yml`, so there is no alternate `.yaml` workflow hiding a different invocation.

| Source | Invocation | Notes |
|---|---|---|
| `.github/workflows/tests.yml:26` | `uv run --extra test pytest tests/ -v` | Main/default test job |
| `.github/workflows/tests.yml:57` | `uv run --extra test-pg pytest tests/test_pg.py -v` | PostgreSQL-specific test job |
| `.github/workflows/tests.yml:73` | `uv run --extra test --extra cluster pytest` | Cluster-extra test job |
| `README.md:236` | `uv run --extra test pytest tests/ -v` | Matches the main CI job |
| `CLAUDE.md:86` | `uv run --extra test pytest tests/ -v` | Matches the main CI job |
| `CONTRIBUTING.md:19` | `pytest` | Bare command, no `uv`, no extras |
| `CONTRIBUTING.md:29` | “Make sure the full test suite passes (`pytest`).” | This is the stale merge-gate instruction |

The clearest stale claim is in `CONTRIBUTING.md`:

- It documents bare `pytest` at line 19.
- It calls bare `pytest` the “full test suite” at line 29.
- It omits the `test-pg` and `cluster` invocations that CI runs at `.github/workflows/tests.yml:57` and `:73`.
- It says the project uses pytest with no additional plugins beyond `pytest-cov` at lines 22–23, while `pyproject.toml:15` defines the `test` extra as `["pytest", "pytest-cov", "pyyaml"]`.

So if a contributor treats `CONTRIBUTING.md` as the merge gate, they are checking a weaker and differently configured command than CI. The README and CLAUDE docs are aligned with the main workflow command, but `CONTRIBUTING.md` is not aligned with the full workflow.

There is no literal “merge gate” phrase in the markdown: the grep for `merge gate` returned zero matches. The merge-gate meaning comes from `CONTRIBUTING.md:29`, step 3 of “Submitting changes.”

What is missing from the observations: the full `.github/workflows/tests.yml` body, including job names, triggers, service setup, and whether all three jobs are required branch-protection checks. Also missing are the test files/markers, so we cannot determine whether bare `pytest` would skip, fail, or pass the PG/cluster tests without the relevant extras. But for command comparison, the divergence is already visible.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Inspect the full job definitions, triggers, service containers, and whether all three pytest invocations are required checks.
- [file] `CONTRIBUTING.md` — Update the setup and merge-gate instructions so they match the CI extras and specialized test jobs.
- [file] `pyproject.toml` — Verify the `test`, `test-pg`, and `cluster` optional dependencies and the `[tool.pytest.ini_options]` configuration.
- [general] `branch-protection-required-checks` — Confirm whether GitHub branch protection requires the PG and cluster jobs, not just the main test job.
- [general] `pg-cluster-test-skip-behavior` — Determine whether `pytest` without `test-pg`/`cluster` extras collects, skips, or fails those tests.

## Beliefs

- `workflow-main-test-command-matches-readme` — `.github/workflows/tests.yml:26`, `README.md:236`, and `CLAUDE.md:86` all invoke `uv run --extra test pytest tests/ -v`.
- `contributing-documents-bare-pytest` — `CONTRIBUTING.md:19` and `CONTRIBUTING.md:29` document bare `pytest` as the test command and full-suite gate.
- `ci-runs-pg-and-cluster-suites-omitted-from-contributing` — `.github/workflows/tests.yml:57` and `.github/workflows/tests.yml:73` run PostgreSQL and cluster-extra pytest invocations that `CONTRIBUTING.md` does not mention.
- `test-extra-includes-pyyaml` — `pyproject.toml:15` defines the `test` extra as `pytest`, `pytest-cov`, and `pyyaml`.
- `pytest-config-defaults-testpaths-to-tests` — `pyproject.toml:33-34` sets `[tool.pytest.ini_options]` with `testpaths = ["tests"]`, so bare `pytest` collects from `tests/`.
