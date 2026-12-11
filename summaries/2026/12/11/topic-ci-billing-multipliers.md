---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: GitHub's documented per-OS minute rates (Linux 1×, Windows 2×, macOS 10×) and free-tier behavior for public vs private repos.

## Explanation

The observations do **not** contain GitHub’s billing documentation or enough workflow detail to verify per-OS minute multipliers from this repository.

What we can see:

- The repository has exactly one workflow file: `.github/workflows/tests.yml` (`list_workflows.total_entries = 1`).
- A search for runner labels such as `runs-on`, `macos-`, `windows-`, and `ubuntu-` found **zero matches** (`find_runner_labels_in_workflows.total_count = 0`), so the gathered evidence does not show which OS the workflow runs on.
- A search for cost-relevant workflow config such as `matrix`, `timeout-minutes`, `actions/cache`, and `actions/setup` also found **zero matches** (`find_workflow_cost_relevant_config.total_count = 0`).
- The only Actions/billing-related documentation hit is `CHANGELOG.md:60`, which says only: “GitHub Actions CI workflow for running tests on push and PR (#8).”
- The first 200 lines of `README.md` describe a Truth Maintenance System, not GitHub Actions billing.

So from the codebase alone, we **cannot** determine:

- whether `.github/workflows/tests.yml` runs on Linux, Windows, or macOS,
- whether this repository is public or private,
- which GitHub plan/quota applies,
- whether the workflow consumes included minutes,
- whether any GitHub-hosted runner multiplier is relevant.

GitHub’s documented model, externally to this repository, is:

| Runner OS | Standard GitHub-hosted minute multiplier |
|---|---:|
| Linux | 1× |
| Windows | 2× |
| macOS | 10× |

For **public repositories**, standard GitHub-hosted runner usage is generally free and does not consume private-repo included minutes. For **private repositories**, Actions usage is metered against the account/plan’s included minutes and storage; overage is billed if a payment method is available, otherwise usage can be blocked. GitHub Free includes 2,000 private-repo Actions minutes/month, Pro/Team include 3,000, and Enterprise Cloud includes 50,000, with storage quotas varying by plan. These multipliers apply to standard runners; larger runners and self-hosted runners have different billing rules.

**Missing to verify this repo specifically:** the contents of `.github/workflows/tests.yml`, repository visibility, account plan, and GitHub billing documentation.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Shows the actual `runs-on` labels and whether the CI uses Linux, Windows, macOS, or a matrix.
- [general] `github-actions-billing-docs` — Official source for minute multipliers, included quotas, rounding, and overage behavior.
- [general] `repo-visibility-and-plan` — Determines whether public-repo free usage or private-repo included minutes apply.
- [general] `runner-multipliers` — Clarifies standard runners vs larger runners vs self-hosted runners.
- [file] `CHANGELOG.md` — Line 60 is the only observed mention of the GitHub Actions CI workflow.

## Beliefs

- `workflow-file-present` — The repository contains exactly one workflow file at `.github/workflows/tests.yml`.
- `runner-labels-not-found` — The gathered workflow search found zero matches for `runs-on`, `macos-`, `windows-`, or `ubuntu-`, so runner OS labels are not exposed in the observations.
- `cost-config-not-found` — The gathered workflow search found zero matches for `matrix`, `timeout-minutes`, `continue-on-error`, `actions/cache`, or `actions/setup`.
- `changelog-mentions-actions-without-billing` — `CHANGELOG.md:60` mentions a GitHub Actions CI workflow but does not document billing rates or free-tier behavior.
- `readme-intro-does-not-document-actions-billing` — The first 200 lines of `README.md` describe the Truth Maintenance System and do not mention GitHub Actions billing or runner multipliers.
