---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Understand how `branches`, `paths`, and their `*-ignore` variants combine when deciding whether a workflow runs.

## Explanation

The observations are insufficient to explain how `branches`, `paths`, and their `*-ignore` variants combine in this repository.

What the observations show:

- `.github/workflows` contains exactly one workflow file: `.github/workflows/tests.yml`.
- The workflow-scoped search `find_workflow_branch_path_filters` for `branches|branches-ignore|paths|paths-ignore` returned `matches: []` and `total_count: 0`.
- The workflow-scoped search `find_workflow_ignore_variants` for `branches-ignore|paths-ignore` returned `matches: []` and `total_count: 0`.
- The repo-wide search `find_repo_mentions_of_ignore_filters` for `branches-ignore|paths-ignore` also returned `matches: []` and `total_count: 0`.

So the only observed workflow file, `.github/workflows/tests.yml`, does not appear to declare any branch/path trigger filters. There is no observed trigger configuration where `branches`, `paths`, `branches-ignore`, or `paths-ignore` are combined. The effective trigger behavior is whatever the workflow’s `on:` block specifies without those filters.

What is missing:

- The actual YAML content of `.github/workflows/tests.yml`, especially the `on:` section and each event block.
- Line numbers for trigger configuration. The observation payload contains no line numbers.
- Any reusable workflow, composite action, or generated workflow file not covered by the observations.
- A repo-wide search for non-ignore `branches`/`paths` mentions; only ignore variants were searched repo-wide.

For context, GitHub Actions generally ANDs branch and path filters for the same event: both must be satisfied for the workflow to run. `branches` and `branches-ignore` are mutually exclusive for one event, as are `paths` and `paths-ignore`. However, this repository’s observed configuration does not demonstrate that behavior because no such filters were found.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read the full `on:` block to confirm event types and whether any trigger filters are actually present.
- [general] `github-actions-filter-precedence` — Verify how GitHub Actions ANDs branch and path filters and how ignore variants interact.
- [general] `event-scoped-workflow-filters` — Check filters per event (`push`, `pull_request`, etc.), since filters are evaluated separately per trigger.
- [repo] `.github/workflows` — Search all workflow files for trigger filters; the observed directory currently contains only `tests.yml`.
- [diff] `workflow-trigger-changes` — Review recent workflow trigger changes if filters may have been added or removed outside the current snapshot.

## Beliefs

- `single-workflow-file-observed` — The observed `.github/workflows` directory contains exactly one file, `.github/workflows/tests.yml`.
- `workflow-branch-path-filter-search-empty` — The workflow-scoped search for `branches`, `branches-ignore`, `paths`, and `paths-ignore` returned zero matches.
- `ignore-filter-search-empty` — Both workflow-scoped and repo-wide searches for `branches-ignore` and `paths-ignore` returned zero matches.
- `observed-workflow-has-no-branch-path-filters` — The only observed workflow file contains no branch/path filter declarations in the searched data.
- `filter-combination-not-evidenced` — The observations provide no workflow trigger lines showing how branch/path filters or their ignore variants combine.
