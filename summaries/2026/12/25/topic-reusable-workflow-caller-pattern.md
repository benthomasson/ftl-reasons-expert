---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Understand why reusable workflows are invoked from a job-level `uses:` while event-triggered workflows are configured under `on:`.

# Why Reusable Workflows Are Invoked from a Job-Level `uses:` While Event-Triggered Workflows Live Under `on:`

## The Short Answer

`on:` and `uses:` answer different questions, and their placement reflects that:

- **`on:`** answers *"what causes this workflow to start?"* It's a **subscription** — a declarative filter at the top of the workflow file. The platform (GitHub's event system) is the actor; the workflow is passive. It sits in the repo and waits.
- **`uses:`** (job-level) answers *"what should this job delegate its execution to?"* It's an **invocation** — an imperative call made *from inside another workflow's execution*. The caller's job is the actor.

Events flow **platform → workflow**; calls flow **workflow → workflow**. Subscriptions go where configuration goes (top level); calls go where execution goes (a job in the run DAG).

## The Premise Worth Correcting First

Reusable workflows *are* configured under `on:` — on their own side. The pattern spans **two files**:

```yaml
# CALLEE: .github/workflows/tests.yml
on:
  push:
  pull_request:
  workflow_call:          # <-- the callable entry point, still under `on:`
    inputs:
      python-version:
        type: string
        default: "3.12"
```

```yaml
# CALLER: some other workflow file
jobs:
  tests:
    uses: owner/repo/.github/workflows/tests.yml@main
    with:
      python-version: "3.11"
    secrets: inherit
```

`workflow_call` genuinely **is an event** in GitHub's model — it's just an event emitted by another workflow's job rather than by repo activity. `on:` is where you **subscribe**; `uses:` is where you **publish**. Same event, two ends of the pipe, in two different files.

## Why the Invocation Must Be Job-Level

1. **The run graph is made of jobs.** When job `tests` calls a reusable workflow, the callee's jobs attach to the run graph *under that job* (nested in the Actions UI). A top-level `uses:` would have no node to hang them on.
2. **Arguments need a call site.** `with:` and `secrets:` are the call's arguments — they bind at the job, the way arguments bind at a function call, not at a declaration.
3. **The keyword is deliberately reused.** `uses:` already meant "run this reusable unit from elsewhere" (`uses: actions/checkout@v4`). GitHub kept it for symmetry; **position disambiguates**: step-level `uses:` runs an action, job-level `uses:` with a `.github/workflows/*.yml@ref` path calls a workflow.
4. **Delegation replaces the body.** A calling job cannot define `runs-on` or `steps` — the callee's jobs *are* the body. `on:`, being a filter rather than executable content, could never express that.

Consequences of "a call, not a trigger": nesting depth is capped (four levels at time of writing), a file may call at most 20 unique reusable workflows, `GITHUB_TOKEN` permissions can only be *downgraded* from caller to callee, and secrets don't flow unless passed (`secrets:` or `secrets: inherit`).

The function analogy maps cleanly:

| Function concept | GitHub Actions equivalent |
|---|---|
| `def` + signature | `on: workflow_call` + `inputs:` / `secrets:` |
| Module path | `owner/repo/.github/workflows/x.yml@ref` |
| Call site | `jobs.<id>.uses:` |
| Keyword args | `with:` |
| Function body | Callee's `jobs:` |

And GitHub's *other* chaining mechanism proves the design point: `on: workflow_run` fires reactively when another workflow completes — no arguments, no nesting, separate sibling run. Publish/subscribe vs. call. **`workflow_call` + `uses:` exists precisely when you want the call semantics.**

## What the Observations Actually Establish

Here I have to flag a gap. The scans found:

- `list_github_workflows`: **exactly one** workflow file — `.github/workflows/tests.yml` (`total_entries: 1`).
- `find_on_blocks` (pattern `^\s*"?on"?:`) → **0 matches**. Note the pattern even anticipates YAML 1.1's famous `on`→`true` boolean coercion by allowing quotes — and still found nothing.
- `find_trigger_events` (`workflow_call|workflow_dispatch|pull_request|push:|schedule:|...`) → **0 matches**.
- `find_uses_invocations` (`uses:|with:|secrets:`) → **0 matches** — as scanned, the repo doesn't even use `actions/checkout`.
- `find_docs_mentioning_reusable_workflows` → **0 matches**, consistent with the full `read_claude_md` dump: all 99 lines were returned, and CLAUDE.md documents `uv run --extra test pytest tests/ -v` (its "Running Tests" section, ≈ line 86) yet never mentions CI, GitHub Actions, or workflows.

Two readings are possible:

1. **The scans never ingested `tests.yml`.** There is no `read_tests_yml` observation analogous to `read_claude_md`, and a CI file named `tests.yml` in a project with 211 documented tests would almost certainly contain `on: push/pull_request` and step-level `uses:` for checkout/uv. Zero matches across *all four* patterns strongly suggests a tooling gap or an empty/stub file.
2. **The file really is a stub** — possible, but then the project has no CI at all, which the observations can't confirm.

One structural conclusion is solid regardless: **with exactly one workflow file, this repo could only ever demonstrate the *callee* half of the pattern.** The caller — the job-level `uses:` — would live in a second workflow file (in this repo or another; reusable workflows are frequently called cross-repo/org, and such callers would never appear in this repo's scans at all).

## What's Missing

1. **The actual content of `.github/workflows/tests.yml`** — line-by-line. Without it we cannot say whether it's event-triggered, callable, both, or empty.
2. **Any caller, in-repo or cross-repo** — a reusable workflow is only "reusable" relative to its callers.
3. **Org/repo Actions permissions settings** — which govern whether this repo's workflow may be called from elsewhere.

Based on CLAUDE.md's conventions (uv, `--extra test`), the *expected* shape of `tests.yml` would be an **event-triggered** workflow — `on:` at the top, `uses:` at *step* level (actions, not workflows) — i.e., the pattern the observation searches were designed to find, and found nothing of.

---

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Its content was never directly read (no `read_tests_yml` observation) yet every regex search over it returned zero matches; reading it resolves whether the file is an empty stub, an event-triggered CI workflow, or declares `workflow_call`.
- [general] `workflow-call-interface` — How `inputs:` and `secrets:` declared under `workflow_call` form a typed function signature (string/number/boolean) that callers satisfy with `with:` and `secrets:` — the callee/caller contract.
- [general] `uses-position-duality` — The same keyword means "run an action" at step level and "call a workflow" at job level; what a calling job may and may not define, and how GitHub disambiguates.
- [general] `workflow-run-vs-workflow-call` — GitHub's event-based chaining (`workflow_run`) versus call-based reuse (`workflow_call` + `uses:`), and when loose reactive coupling beats explicit calls.
- [general] `yaml-on-boolean-coercion` — Why YAML 1.1 parsers coerce bare `on` to boolean `true` (the reason the search pattern allowed `"?on"?`), and why `"on"` quoted is safer for some tooling.

## Beliefs

- `repo-contains-single-workflow-file` — `.github/workflows` contains exactly one file, `tests.yml`, so this repo can at most play the callee role in the reusable-workflow pattern; any job-level `uses:` caller would require a second workflow file that does not exist here.
- `scan-detected-no-triggers-or-invocations` — All four pattern searches (`find_on_blocks`, `find_trigger_events`, `find_uses_invocations`, `find_docs_mentioning_reusable_workflows`) returned zero matches, so no event trigger, action use, or workflow call was detected anywhere in the scanned content.
- `claude-md-documents-tests-without-ci` — CLAUDE.md's "Running Tests" section (≈ line 86 of 99) specifies `uv run --extra test pytest tests/ -v`, but its 99 lines never mention CI, GitHub Actions, or workflow configuration.
- `workflow-call-enables-uses-invocation` — A workflow can be invoked via job-level `uses:` only if its own top-level `on:` includes `workflow_call` (optionally declaring `inputs` and `secrets`); a caller's `uses:` without a matching `workflow_call` in the callee fails.
- `job-level-uses-excludes-steps-and-runs-on` — A job that calls a reusable workflow with `uses:` must not define `steps` or `runs-on`; arguments are passed via `with:` and `secrets:`, and the callee's jobs become that job's body.
