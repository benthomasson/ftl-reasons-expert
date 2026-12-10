---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Check filters per event (`push`, `pull_request`, etc.), since filters are evaluated separately per trigger.

## Per-event filter evaluation

In GitHub Actions, filters are scoped to each individual event under the workflow’s `on:` block. They are **not** global across all triggers. For example:

```yaml
on:
  push:
    branches: [main]
    paths: ['src/**']
  pull_request:
    branches: [main]
    paths: ['src/**']
```

Here, the `push` filters apply only to `push` events, and the `pull_request` filters apply only to PR events. If `paths-ignore` is added under `push` but not under `pull_request`, PRs still trigger the workflow. That is why the check must be done separately per event. Also note that `pull_request` branch filters match the PR’s **target/base** branch, not the source branch.

## What the observations show

- There is exactly one GitHub Actions workflow file: `.github/workflows/tests.yml` (`list_github_workflows`).
- The search for event trigger lines, `find_event_triggers`, returned **0 matches**.
- The search for path/branch filters, `find_path_and_branch_filters`, returned **0 matches**.
- The search for workflow validation tests, `find_workflow_validation_tests`, returned **0 matches**.
- The only relevant documentation hit is `CHANGELOG.md:60`:  
  `- GitHub Actions CI workflow for running tests on push and PR (#8)`

So the only documented intent is that the CI workflow runs tests on both `push` and `pull_request`. The observations do **not** show any actual per-event filters, and they do not show the contents of the `on:` block in `.github/workflows/tests.yml`.

## Assessment

The observations are insufficient to fully verify the per-event filter behavior. What is missing is the actual content of `.github/workflows/tests.yml`, especially the `on:` section. The `find_event_triggers` search returning no matches suggests either:

1. the workflow does not contain trigger lines in the searched format,
2. the regex missed the actual YAML syntax used, or
3. the file contents were not available to that search.

The absence of `find_path_and_branch_filters` matches suggests there are currently no `paths`, `paths-ignore`, `branches`, `branches-ignore`, `tags`, or `tags-ignore` keys detected in the workflow. But that should be confirmed by reading `.github/workflows/tests.yml` directly. If the workflow currently triggers on both `push` and `pull_request` without filters, there is no per-event filter divergence yet. If filters are added later, they must be added deliberately under each event key.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read the actual `on:` block and confirm whether `push` and `pull_request` have separate filters.
- [general] `github-actions-on-syntax` — Understand how nested event keys and filters are evaluated independently.
- [general] `paths-vs-branches-filters` — Learn how `paths`, `paths-ignore`, `branches`, and `branches-ignore` differ and apply per trigger.
- [general] `github-actions-pull-request-branch-semantics` — Confirm that `pull_request.branches` filters on the target/base branch.
- [general] `workflow-validation-tests` — Since none were found, consider adding linting or tests that assert expected triggers and filters.

## Beliefs

- `single-ci-workflow` — The repository has exactly one GitHub Actions workflow file, `.github/workflows/tests.yml`.
- `ci-workflow-runs-on-push-and-pr` — `CHANGELOG.md:60` states the CI workflow runs tests on push and PR.
- `no-path-or-branch-filters-detected` — The `find_path_and_branch_filters` search returned zero matches.
- `no-event-trigger-lines-detected` — The `find_event_triggers` search returned zero matches.
- `no-workflow-validation-tests-detected` — The `find_workflow_validation_tests` search returned zero matches.
