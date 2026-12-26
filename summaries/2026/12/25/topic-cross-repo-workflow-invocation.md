---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Check GitHub settings for reusable workflows, repository dispatch, or manual workflow triggers not found by code search.

# Checking for Workflow Triggers That Code Search Can't See

## The short version

This repository has exactly **one** GitHub Actions workflow — `.github/workflows/tests.yml` — and every search for manual, dispatch-based, or reusable-workflow triggers came back empty. On the surface, that means "no hidden trigger surface." But there's a red flag in the data: the search for *standard* trigger syntax (`on:`, `push:`, `pull_request:`, `cron:`) **also** returned zero matches, despite a workflow file demonstrably existing. A valid workflow *must* have a trigger, so either the search never actually read `tests.yml`, or the file uses syntax the regexes can't match. Either way, the negative results are inconclusive — which is exactly why the follow-up lives in the GitHub UI and settings, not the code.

## What the sweep found

| Search | What it looked for | Result |
|---|---|---|
| `list_github_directory` | Inventory of `.github` | Only `workflows/tests.yml` — no `action.yml`, `CODEOWNERS`, or `dependabot.yml` |
| `find_dispatch_and_reusable_triggers` | `workflow_dispatch`, `repository_dispatch`, `workflow_call`, `workflow_run`, `client_payload`, `event_type` | 0 matches |
| `find_all_workflow_trigger_blocks` | `^on:`, `push:`, `pull_request:`, `schedule:`, `cron:` | **0 matches — suspicious** |
| `find_local_reusable_workflow_calls` | `uses: ./` (local reusable workflows/actions) | 0 matches |
| `find_secrets_and_environments` | `secrets.*`, `environment:` | 0 matches |
| `find_code_that_triggers_workflows` | `gh workflow`, `/dispatches`, `create_workflow_dispatch` | 0 matches |
| `find_workflow_docs` | Any doc mentioning "workflow", "Actions", "dispatch" | 0 matches |

Note that **no line numbers can be cited from any of these searches** — every one returned an empty match set. The only citable artifact is the path `.github/workflows/tests.yml` from the directory listing.

## Why the zero-match on triggers is a red flag

Take a minimal, valid workflow:

```yaml
name: tests
on: [push, pull_request]
```

This defeats every pattern in `find_all_workflow_trigger_blocks`:

- `^on:` fails if `^` anchors to the start of the file (line 1 is `name: tests`) or the tool lacks multiline mode.
- `push:` and `pull_request:` fail because inline list syntax uses commas, not `key:` syntax.

Alternatively, many code-search tools skip dot-directories (`.github/`) or don't index `.yml` files at all. Both hypotheses produce **identical observations**, but they have opposite implications: if the file *was* readable and simply uses inline triggers, then the zero matches for `workflow_dispatch`/`repository_dispatch`/`workflow_call` are trustworthy negatives. If the file was never indexed, *every* zero in the table is meaningless. You cannot distinguish "no manual triggers" from "search never looked" without reading the file.

There's also a genuine gap in the search suite itself: nothing covered **external reusable workflow calls** (`uses: org/repo/.github/workflows/deploy.yml@ref`). Only local references (`uses: ./`) were searched, so a job calling a reusable workflow from another repository would be invisible to all seven searches.

## What could still exist outside the codebase

This is what "check GitHub settings" means concretely:

1. **Actions tab → `tests` workflow**: A "Run workflow" button appears only when `workflow_dispatch` is defined. The run-history event column (`push`, `schedule`, `workflow_dispatch`, `repository_dispatch`) is ground truth no code search can replicate.
2. **Settings → Actions → General**: The allow-list of reusable workflows/actions, default `GITHUB_TOKEN` permissions, and fork-PR behavior — policies that live entirely outside the repo.
3. **External dispatch senders**: A `repository_dispatch` event is a `POST /repos/{owner}/{repo}/dispatches` from an *external* system using a PAT. It leaves zero trace in the receiving repo's code; only run history or audit logs reveal it. Consistent with the empty `find_code_that_triggers_workflows` result, any dispatching must come from outside.
4. **Settings → Environments / Secrets / Branch protection**: The workflow uses no `secrets.*` or `environment:` per search, but UI-defined environments, secrets, and required status checks referencing this workflow's check name still couple it to repo settings invisibly.

## What the observations can't tell us

- **The literal content of `.github/workflows/tests.yml` was never read.** This is the single biggest gap — one direct read would resolve nearly every open question above.
- **No workflow run history** was collected, so we can't see which events have actually fired.
- **No organization-level settings** were inspected; org-owned reusable workflows are invisible from repo code.

The most defensible conclusion: `tests.yml` is almost certainly a plain, automatically-triggered test workflow with no manual/dispatch/reusable surface — but that conclusion currently rests on searches that failed to find even `on:` in a file we know exists.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The only workflow in the repo; its `on:` block was never captured by any search pattern, so a direct read is the fastest way to establish the real trigger surface.
- [general] `github-ui-run-history` — The Actions tab lists the triggering event for every run (push, schedule, workflow_dispatch, repository_dispatch), providing ground truth that code search cannot.
- [general] `settings-actions-policies` — Settings → Actions → General controls which reusable workflows may be called and default GITHUB_TOKEN permissions; these policies exist only outside the codebase.
- [general] `external-reusable-workflow-calls` — No search covered `uses: org/repo/.github/workflows/…@ref`, the standard syntax for calling reusable workflows from other repositories; run this pattern against `tests.yml`.
- [general] `external-dispatch-senders` — `repository_dispatch` events are POSTed by external systems with a PAT and leave zero trace in the receiving repo's code; only run history or audit logs reveal them.

## Beliefs

- `repo-contains-single-workflow-file` — `.github/workflows/tests.yml` is the only workflow in the repository; the `.github` directory contains no other files (no `action.yml`, `CODEOWNERS`, or `dependabot.yml`).
- `search-finds-no-manual-or-dispatch-triggers` — No indexed code contains `workflow_dispatch`, `repository_dispatch`, `workflow_call`, or `workflow_run`, so no manual, externally-dispatchable, reusable, or chained trigger exists in indexed content.
- `zero-trigger-matches-are-not-proof-of-absence` — The trigger-block search returned zero matches despite a workflow file existing, so either `tests.yml` uses inline `on: [push, pull_request]` syntax or the search never indexed the file; the negative results are therefore inconclusive.
- `no-internal-dispatch-caller` — No repository code invokes `gh workflow`, the `/dispatches` endpoint, or `create_workflow_dispatch`, so any dispatch-based triggering must originate outside this repository.
- `tests-yml-uses-no-secrets-or-environments` — Per code search, the workflow references no `secrets.*` values and declares no `environment:`, meaning its jobs run without explicit secret or environment bindings (subject to the same indexing caveat).
