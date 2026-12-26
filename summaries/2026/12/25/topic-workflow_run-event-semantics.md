---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Understand how GitHub Actions uses `workflow_run` with `workflows`, `types`, and `branches` filters.

# `workflow_run` and its filters — what this repo does (and doesn't) use

## What the observations show

**This repository does not use `workflow_run` at all.** The greps came back empty across the board:

- `workflow_run` in `.yml` files: **0 matches**
- `workflow_run` in `.yaml` files: **0 matches**
- `workflow_run` in docs: **0 matches**
- `types:` (the activity-type filter used with `workflow_run`, `push`, `pull_request`): **0 matches**

There is exactly one workflow file, `.github/workflows/tests.yml` (`total_entries: 1`), and it contains two `branches` filters:

- Line 5: `branches: [main]`
- Line 7: `branches: [main]`

Two `branches` filters two lines apart is the classic two-trigger layout:

```yaml
on:
  push:
    branches: [main]        # ← line 5
  pull_request:
    branches: [main]        # ← line 7
```

That's an inference — the greps didn't capture the `on:` keys or the file's `name:` field — but it's the standard shape, and it frames the comparison below.

## How `workflow_run` works (general mechanism)

`workflow_run` chains workflows *event-style*: workflow B fires as a reaction to workflow A reaching some state. (Contrast with `workflow_call`, where a workflow is invoked directly like a function.)

```yaml
# e.g. a hypothetical .github/workflows/deploy.yml
on:
  workflow_run:
    workflows: [Tests]     # which workflow(s) to watch
    types: [completed]     # which run-state transitions to react to
    branches: [main]       # which head branches of the watched run qualify
```

**`workflows:`** — Names of the watched workflows. This matches the watched workflow's `name:` field (or its file path if it omits `name:`), not necessarily the filename. A mismatch here fails **silently** — the #1 `workflow_run` gotcha. Accepts a list to watch several workflows at once.

**`types:`** — Activity types of the watched run: `completed` (the default when omitted), `requested`, and `in_progress`. Note that `completed` fires for *both* success and failure, so listeners almost always gate with:

```yaml
if: github.event.workflow_run.conclusion == 'success'
```

**`branches:` / `branches-ignore:`** — Glob patterns matched against the **head branch of the watched run**, not the branch the listener lives on. Subtle trap: if the watched workflow was itself triggered by `pull_request`, the "head branch" is the PR's *source* branch, so `branches: [main]` on a listener would ignore PR runs from `feature/*` entirely.

Two structural rules that surprise people:

1. The listening workflow file must exist on the **default branch** — a `workflow_run` listener sitting only on a feature branch never fires.
2. The listener executes the default-branch version of itself even when reacting to a feature-branch run. To operate on the watched run's code, you must explicitly check out `github.event.workflow_run.head_sha`.

The event payload (`github.event.workflow_run`) carries `id`, `head_branch`, `head_sha`, `conclusion`, `artifacts_url`, etc. That's what enables the common pattern: download artifacts from the triggering run (`actions/download-artifact` with `run-id: ${{ github.event.workflow_run.id }}` and a token with `actions: read`) while running with default-branch privileges — the safe alternative to `pull_request_target` for handling untrusted fork PRs.

## Same syntax, different semantics: lines 5 and 7 vs. `workflow_run`

The `branches: [main]` in `tests.yml` uses identical syntax to the `workflow_run` filter, but it means something different per trigger:

| Trigger | `branches: [main]` means… |
|---|---|
| `push` (likely line 5) | The push landed on `main` |
| `pull_request` (likely line 7) | The PR's **base** branch is `main` |
| `workflow_run` | The watched run's **head** branch is `main` |

So if this repo later added the `deploy.yml` sketched above, its `branches: [main]` would mean "the Tests run executed against main" — it would fire after pushes to main but *not* after PR runs, whose head branch is the PR source branch.

## What the observations can't tell us

- **The `on:` keys in `tests.yml`** — we can't confirm the triggers at lines 4 and 6 are `push` and `pull_request`; only the `branches: [main]` lines were captured.
- **The workflow's `name:`** — critical, because any future `workflows:` filter must match it exactly. We don't know whether `tests.yml` declares a name or falls back to its file path.
- **Whether `tests.yml` uploads artifacts** a downstream `workflow_run` listener could consume.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read in full: confirm the `on:` keys around lines 4/6 and, above all, the `name:` field — that's the exact string any `workflows:` filter would have to reference.
- [general] `branches-filter-semantics-per-trigger` — How the same `branches:` key means "pushed ref" under `push`, "PR base branch" under `pull_request`, and "watched run's head branch" under `workflow_run`.
- [general] `workflow-run-event-payload` — The fields on `github.event.workflow_run` (`head_sha`, `head_branch`, `conclusion`, `id`, `artifacts_url`) and how listeners use them to act on the triggering run.
- [general] `default-branch-requirement` — Why `workflow_run` listeners only fire from the default branch, and the security trade-offs of running with default-branch context against fork-sourced runs.
- [general] `cross-workflow-artifact-access` — Consuming another run's artifacts via `actions/download-artifact` with `run-id: ${{ github.event.workflow_run.id }}` and a token with `actions: read`.

## Beliefs

- `repo-contains-single-workflow-file` — `.github/workflows/` contains exactly one file, `tests.yml`; the repo has no deploy/release workflow that could act as a `workflow_run` listener.
- `repo-lacks-workflow-run-trigger` — No file in the repo uses the `workflow_run` trigger or a `types:` filter (grep found zero matches in `.yml`, `.yaml`, and docs), so no workflow reacts to another workflow's completion.
- `tests-yml-filters-branches-to-main` — Both `branches:` filters in `.github/workflows/tests.yml` (lines 5 and 7) restrict their respective triggers to the `main` branch only.
- `workflow-run-branches-matches-watched-run-head-branch` — Under `workflow_run`, the `branches`/`branches-ignore` filter matches the head branch of the watched workflow's run, not the branch of the workflow doing the watching.
- `workflow-run-listener-requires-default-branch-file` — A workflow with a `workflow_run` trigger only fires when its own workflow file exists on the repository's default branch.
