---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Consider `workflow_dispatch`, `repository_dispatch`, or API-triggered runs, which can produce indirect triggers not found by a `workflow_run` search.

# Indirect Workflow Triggers: What the Consideration Means, and What It Finds Here

## What the consideration is about

The statement is audit guidance about **trigger provenance** in GitHub Actions. When mapping "what causes this repo's CI to run," the natural static approach is to grep workflow files for `workflow_run` — the trigger that fires when *another* workflow completes, letting you reconstruct event chains (`push` → build → `workflow_run` → deploy). That search has a structural blind spot: three trigger classes produce runs whose cause is never a repository event visible in code:

1. **`workflow_dispatch`** — the manual "Run workflow" button in the Actions UI, `gh workflow run`, or `POST /repos/{owner}/{repo}/actions/workflows/{id}/dispatches`. Provenance is "a human or script decided," not "code changed."
2. **`repository_dispatch`** — any external system POSTs to `POST /repos/{owner}/{repo}/dispatches` with an `event_type`. The caller lives entirely outside the repository.
3. **API-triggered runs generally** — `gh api`, `curl`, bots, other repos' workflows, external schedulers. These runs appear in the Actions history with `event: workflow_dispatch` or `repository_dispatch`, but no repo-local search connects them to their caller.

Hence "indirect triggers not found by a `workflow_run` search": the runs exist, but their edges in the trigger graph are invisible to static analysis of the repo.

One asymmetry makes grep still useful: **GitHub only enables dispatch endpoints for workflows that declare the trigger under `on:`**. A workflow without `workflow_dispatch` has its UI button disabled and dispatch API calls return `422`. So a zero-match grep *is* authoritative about whether indirect triggers **can** fire — but silent about who might fire them.

## What the observations show for this repo

| Search | Scope | Matches | What it rules out |
|---|---|---|---|
| `workflow_dispatch\|repository_dispatch\|workflow_run\|schedule\|cron` | `.github/workflows/` | 0 | No dispatch, scheduled, or chained triggers are declared |
| `gh workflow\|gh api\|/dispatches\|curl ` | `.github/workflows/` | 0 | No workflow acts as a *dispatcher* of other workflows |
| `workflow_dispatch\|repository_dispatch\|workflow_run\|gh workflow\|gh api` | Python sources | 0 | No application code invokes the Actions API |
| `workflow_dispatch\|repository_dispatch\|workflow_run\|\.github/workflows` | Docs | 0 | No documented manual/external triggers |

The entire Actions surface is one file: `.github/workflows/tests.yml` (`total_entries: 1`). Consequences:

- Dispatch against `tests.yml` is currently **impossible** — no declaration means a disabled UI button and a `422` from the dispatch endpoint.
- No `workflow_run` chains can exist; there's no second workflow to chain.
- No in-repo code can produce API-triggered runs. This is why there are **no functions to cite**: `grep_python_refs_to_workflow_triggers` returned zero matches, confirming the `reasons/` package (`network.py`, `api.py`, `storage.py`, `cli.py`, etc., per CLAUDE.md:23–33) is pure truth-maintenance logic with zero CI coupling.
- CLAUDE.md's 99 lines document 26 CLI commands (≈ lines 51–80) and the test invocation `uv run --extra test pytest tests/ -v` (≈ line 85), but never mention CI triggers — consistent with plain `push`/`pull_request` being the only, undocumented trigger.

**Conclusion: the consideration is vacuously satisfied.** No indirect triggers are *declared* anywhere in the repo. The trigger graph is a single node with direct code-event triggers only.

There's a fitting resonance with the codebase's own subject matter: this repo implements Doyle-style truth maintenance with retraction cascades and restoration (CLAUDE.md:12–13). The audit caveat is itself a TMS problem — "this CI run was caused by a code event" is a non-monotonic belief, valid *unless* the run's `event` field says otherwise. A good audit checks the out-list, not just the justification.

## Why zero matches is not fully conclusive

1. **`tests.yml` was never read.** The greps prove what it *doesn't* contain, not what it *does*. Its actual `on:` block, jobs, and steps are unobserved; "it runs the 211-test suite on push" is inference from the filename, not evidence.
2. **The grep pattern set itself is incomplete.** None of the four patterns include `workflow_call` (reusable workflows — callable even cross-repo), `pull_request_target`, `check_run`, or `deployment`. A reusable workflow invoked remotely from another repository is precisely an "indirect trigger not found by a `workflow_run` search," and it would slip past every grep performed here. Reading the file settles this in one step.
3. **Scope holes.** `.claude/skills/reasons/SKILL.md` was listed but never read; shell scripts, Makefile/justfile, pre-commit config, and `.github/` contents outside `workflows/` were not searched.
4. **The fundamentally un-greppable layer.** GitHub-side state — Actions run history (the `event` column is ground truth for dispatch activity), branch-protection required checks, external cron systems, other repos POSTing here — leaves no artifact in this repository. That is exactly why the caveat says to *consider* these triggers: absence of declarations ≠ absence of callers or historical dispatch runs. The strongest defensible claim from these observations is "no indirect triggers are declared in-repo," not "no indirect runs have ever occurred."

## Bottom line

For this codebase, the concern is theoretical: one workflow, zero dispatch declarations, zero in-repo API callers, zero documentation of either. If the team later adds `workflow_dispatch` to `tests.yml` for on-demand runs, or `repository_dispatch` for external automation (e.g., scheduled belief imports), the trigger graph acquires invisible edges — and the correct audit tool stops being grep and becomes the Actions run history filtered by event type.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read the actual `on:` block, jobs, and steps; the greps prove only the *absence* of dispatch-family triggers, not the presence of `push`/`pull_request` or what the workflow executes — and the pattern set never checked `workflow_call`.
- [general] `actions-run-history` — The `event` column of the GitHub Actions run list (`workflow_dispatch` / `repository_dispatch` / `push`) is the only ground truth for indirect runs; no repository grep can substitute for it.
- [file] `.claude/skills/reasons/SKILL.md` — The sole file under `.claude/skills/`, listed but never read; verify it documents no automation, hooks, or CI entry points.
- [general] `dispatch-api-endpoints` — The two REST surfaces (`POST /repos/{o}/{r}/actions/workflows/{id}/dispatches` and `POST /repos/{o}/{r}/dispatches`), why undeclared workflows reject them with 422, and what payloads they accept.
- [general] `reusable-workflow-call` — `on: workflow_call` allows this repo's workflow to be invoked from *other* repositories via `owner/repo/.github/workflows/...@ref` — an indirect trigger invisible to every grep performed here.

## Beliefs

- `repo-contains-single-workflow-file` — `.github/workflows/` holds exactly one file, `tests.yml`, so the entire GitHub Actions trigger graph of this repo has one node.
- `tests-yml-lacks-dispatch-triggers` — Grep of `.github/workflows/` for `workflow_dispatch|repository_dispatch|workflow_run|schedule|cron` returns zero matches, so no dispatch, scheduled, or chained triggers are declared anywhere in the repository.
- `missing-dispatch-declaration-prevents-manual-runs` — Because GitHub enables dispatch only for workflows declaring the trigger under `on:`, a UI "Run workflow" click or `POST .../dispatches` call against `tests.yml` today would be rejected (disabled button / HTTP 422).
- `no-in-repo-code-invokes-actions-api` — Zero matches for `gh workflow|gh api|/dispatches|curl` across Python sources and workflows means no in-repo code can create API-triggered runs.
- `external-dispatch-invisible-to-repo-grep` — Callers of the dispatch endpoints can live entirely outside the repository, so repository greps can never confirm or deny dispatch activity; only the Actions run history's `event` field can.
