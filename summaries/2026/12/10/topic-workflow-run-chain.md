---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Search for `workflow_run` if the real concern is whether another workflow indirectly triggers this one after completion.

`workflow_run` is the GitHub Actions event that means “run this workflow after another workflow completes.” So if the real concern is whether another workflow indirectly triggers `.github/workflows/tests.yml` after completion, the correct search is for `workflow_run` in the triggered workflow’s `on:` block—not merely for the other workflow’s name.

The supplied observations show:

- `list_github_workflows` found exactly one workflow file: `.github/workflows/tests.yml` (`total_entries: 1`).
- `find_workflow_run_in_workflows` searched `.github/workflows` for `workflow_run` and found `total_count: 0`.
- `find_workflow_run_in_yml` and `find_workflow_run_in_yaml` found no `workflow_run` matches in YAML files.
- `find_workflow_run_in_docs` found no documentation mentions.
- `find_workflow_run_trigger_key` specifically searched for the trigger key `workflow_run:` and found `total_count: 0`.

Based on those observations, there is no evidence that `.github/workflows/tests.yml` is configured with a `workflow_run` trigger. Since `workflow_run` is the mechanism for “run this workflow after another workflow completes,” the absence of `workflow_run:` means the repo as observed does not declare that kind of cross-workflow completion trigger.

Caveats: the observations do not include line numbers or the full contents of `.github/workflows/tests.yml`, so exact line-level confirmation is missing. They also do not search for other indirect mechanisms such as `workflow_call`, `workflow_dispatch`, or `repository_dispatch`; those are distinct from `workflow_run` and would not necessarily mean “after completion.”

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read its `on:` block to confirm the actual triggers and verify whether `workflow_run:` is truly absent.
- [general] `workflow_run-event-semantics` — Understand how GitHub Actions uses `workflow_run` with `workflows`, `types`, and `branches` filters.
- [general] `workflow-call-vs-workflow-run` — Distinguish reusable-workflow invocation (`workflow_call` / `uses`) from completion-triggered execution (`workflow_run`).
- [general] `external-dispatch-triggers` — Consider `workflow_dispatch`, `repository_dispatch`, or API-triggered runs, which can produce indirect triggers not found by a `workflow_run` search.
- [general] `search-scope-gaps` — Check whether hidden, generated, or nested YAML files exist outside the searched `.github/workflows` and docs scopes.

## Beliefs

- `workflow-run-searches-return-zero-matches` — All provided `workflow_run` searches across workflows, YAML, docs, and the `workflow_run:` trigger key returned `total_count: 0`.
- `only-tests-yml-workflow-is-present` — `.github/workflows` contains exactly one file, `.github/workflows/tests.yml`.
- `tests-yml-has-no-observed-workflow-run-trigger` — The observed repository configuration does not declare a `workflow_run:` trigger in any scanned location.
- `workflow-run-trigger-key-search-was-specific` — `find_workflow_run_trigger_key` specifically searched for `workflow_run:` and found no matches.
- `line-level-evidence-is-missing` — The observations do not include line numbers or full file contents for `.github/workflows/tests.yml`.
