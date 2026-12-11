---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Confirm GitHub defaults: fork `pull_request` workflows do not receive secrets and generally get a read-only token.

## Explanation

The observations **do not fully confirm GitHub’s platform defaults by themselves**, because those defaults are enforced by GitHub Actions settings/documentation, not by repository code. However, the checked-in repository configuration is **consistent with** the claim and contains no contrary configuration.

Key evidence:

- `.github/workflows/tests.yml` is the only workflow file (`list_github_workflows.total_entries = 1`).
- The workflow-trigger search for `pull_request_target|pull_request` returned **0 matches** (`find_pr_workflow_triggers.total_count = 0`). So this repository does not currently define a PR-triggered workflow.
- The search for `permissions:` returned **0 matches** (`find_workflow_permissions.total_count = 0`). No workflow explicitly declares token permissions.
- The search for `secrets.`, `secrets[`, `GITHUB_TOKEN`, or `github.token` returned **0 matches** (`find_workflow_secret_or_token_usage.total_count = 0`). No checked-in workflow currently consumes secrets or the GitHub token.
- `CONTRIBUTING.md` line 30 tells contributors to open a pull request against `main`, and line 33 asks for focused PRs. It documents the fork/PR contribution flow, but it does **not** document secret or token behavior.
- `CHANGELOG.md` lines 88 and 96 mention “read-only” only in the context of `what-if` simulation commands, not GitHub Actions token permissions.

So the practical conclusion for this repo is: **there is no checked-in `pull_request` workflow that would receive secrets or a token today.** If such a workflow is added later, GitHub’s documented default behavior for `pull_request` from forks applies: repository secrets are not passed to the workflow, and `GITHUB_TOKEN` is read-only for fork PRs. `pull_request_target` is a different, more privileged trigger and is not present here.

The missing information is the full contents of `.github/workflows/tests.yml` and the repository/org GitHub Actions settings, which are not included in the observations.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Inspect the actual `on:` triggers and job steps; the observations only report search results, not the full YAML.
- [general] `pull-request-vs-pull-request-target` — Compare secret exposure and token permissions between these two GitHub Actions triggers.
- [general] `github-actions-token-permissions` — Learn how org/repo defaults and workflow-level `permissions:` blocks affect `GITHUB_TOKEN`.
- [repo] `benthomasson/ftl-reasons` — Check GitHub Actions settings, environment secrets, and organization policies that are not visible in code.
- [file] `CONTRIBUTING.md` — Review the contribution process around lines 30 and 33; it documents PRs but not workflow security behavior.

## Beliefs

- `no-pull-request-workflow-trigger` — The repository’s checked-in workflows have no `pull_request` or `pull_request_target` trigger; the trigger search returned 0 matches.
- `no-workflow-permissions-declarations` — No checked-in workflow declares a `permissions:` block; the permissions search returned 0 matches.
- `no-workflow-secret-or-token-usage` — No checked-in workflow references `secrets.*`, `secrets[...]`, `GITHUB_TOKEN`, or `github.token`; the search returned 0 matches.
- `contributing-documents-fork-pr-process` — `CONTRIBUTING.md` line 30 instructs contributors to open a PR against `main` after forking, and line 33 asks for focused PRs.
- `changelog-read-only-mentions-are-unrelated` — `CHANGELOG.md` lines 88 and 96 mention read-only simulation commands, not GitHub Actions token permissions.
