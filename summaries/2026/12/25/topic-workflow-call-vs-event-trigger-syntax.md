---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Compare `on: workflow_call` with `on: workflow_run`, `on: workflow_dispatch`, and `on: repository_dispatch`.

# Comparing `workflow_call`, `workflow_run`, `workflow_dispatch`, and `repository_dispatch`

## What this codebase actually shows: none of them are used

Straight answer first: **none of the four trigger types appears anywhere in this repository.** The observations are unambiguous:

- `list_github_workflows`: `.github/workflows/` contains exactly **one** file — `tests.yml` (`total_entries: 1`).
- `find_workflow_call_usage` → **0 matches** — no reusable workflows are defined.
- `find_workflow_run_usage` → **0 matches** — nothing reacts to another workflow's completion.
- `find_workflow_dispatch_usage` → **0 matches** — no manual triggers.
- `find_repository_dispatch_usage` → **0 matches** — no external API triggers.
- `find_reusable_workflow_callers` (any `uses:` line pointing at a `.github/workflows/` path) → **0 matches** — this repo doesn't *consume* reusable workflows either.
- `find_programmatic_dispatch_triggers` (`gh workflow`, `dispatches`) → **0 matches** — no script, doc, or tool here triggers workflows programmatically, not even in prose.

So this repo (`Reasons`, the belief-tracking system described in `CLAUDE.md`) has one plain CI workflow — almost certainly triggered by `push`/`pull_request` and running the 211-test suite documented in `CLAUDE.md`'s "Running Tests" section (`uv run --extra test pytest tests/ -v`) — and no workflow-to-workflow machinery at all.

**What's missing:** the contents of `.github/workflows/tests.yml` were never read, so its actual `on:` block is unverified. Everything below is therefore the conceptual comparison the question asks for, plus how each trigger *would* apply to this repo.

## The mental model

All four are "workflow-level" events — they fire because of *automation or manual activity*, not Git activity (unlike `push`/`pull_request`/`tags`). The real difference is **who pulls the trigger and whether the run composes into another run**:

| | `workflow_call` | `workflow_run` | `workflow_dispatch` | `repository_dispatch` |
|---|---|---|---|---|
| **Analogy** | function call | completion hook | CLI command | webhook endpoint |
| **Initiated by** | another workflow's `uses:` | a same-repo workflow run starting/completing | a human (UI) or `gh workflow run` / REST | any external system via `POST /repos/{o}/{r}/dispatches` |
| **Sync or async** | synchronous — runs *inside* the caller's run; caller waits | async — separate run *after* the trigger | async | async |
| **Workflow file version executed** | pinned by the caller (`uses: …@v1`) | default branch | chosen `ref` (must contain the file) | default branch |
| **Inputs** | typed `inputs` + `secrets:`, returns `outputs` | none — inspect via `${{ github.event.workflow_run.* }}` | typed `inputs` (form fields) | free-form `client_payload`, routed by `event_type` |
| **Token needed to fire** | caller's run (nothing extra) | n/a | `actions: write` | `repo`-scoped PAT or GitHub App token |

## Trigger by trigger

### `on: workflow_call` — composition

Declares the workflow *reusable*; another workflow invokes it from a job:

```yaml
# in some caller workflow (illustrative, not from this repo)
jobs:
  tests:
    uses: your-org/reasons/.github/workflows/tests.yml@v1
    with:
      python-version: "3.12"
    secrets: inherit
```

- Called jobs execute **as part of the caller's run** — the caller blocks, and the jobs appear in the caller's run page.
- The `github` context inside the callee is the **caller's** context (caller's repo, ref, SHA).
- Supports typed inputs (`string`/`boolean`/`number`), explicit secret forwarding, and `outputs` returned to the caller.
- Can coexist with other triggers (`on: [push, workflow_call]`) so the same file works standalone *and* as a shared component — the classic "one test pipeline, many repos" pattern.
- Constraints: nesting is capped (currently four levels); a single workflow file can call up to 20 unique reusable workflows; `GITHUB_TOKEN` permissions can only be narrowed relative to the caller's.

**Purpose:** DRY composition. "Define the logic once, call it from anywhere."

### `on: workflow_run` — reaction

Fires when a workflow *in the same repo* is `requested` or `completed`:

```yaml
on:
  workflow_run:
    workflows: [tests]
    types: [completed]
```

- **Asynchronous and independent** — a brand-new run that starts *after* the triggering run exists. It is not part of that run.
- **Always executes the default branch's version of the workflow file, on the default branch ref** — even if the triggering run was for a PR branch.
- **No inputs.** It learns about the trigger from `${{ github.event.workflow_run.* }}` (`id`, `head_sha`, `conclusion`) and can download that run's artifacts.
- The canonical use case is **fork PRs**: `pull_request` runs from forks get a read-only token and no secrets. The pattern: the PR workflow uploads results as artifacts; a `workflow_run` listener on the default branch (where secrets *are* available) downloads and acts on them.
- Also used for "when CI goes green, do X" chaining without editing the upstream workflow.

**Purpose:** eventing on workflow lifecycle. "After that run finishes, react to it."

### `on: workflow_dispatch` — manual entry point

Opt-in manual runs with a form:

```yaml
on:
  workflow_dispatch:
    inputs:
      suite:
        description: "Test path to run"
        default: "tests/"
```

- Started via the Actions tab "Run workflow" button, or programmatically: `gh workflow run tests.yml --ref main -f suite=tests/`, or `POST /repos/{o}/{r}/actions/workflows/{id}/dispatches` (needs `actions: write`).
- The only trigger of the four where the operator picks the **ref** to run against (the ref must contain the workflow file; the UI defaults to the default branch).
- Inputs surface as `${{ inputs.* }}` (stringified in `github.event.inputs`).
- Typical uses: release pipelines, maintenance tasks, "run the full suite now" buttons.

**Purpose:** human-initiated, parameterized runs.

### `on: repository_dispatch` — external webhook

Exposes the repo as an HTTP-triggerable target:

```yaml
on:
  repository_dispatch:
    types: [reasons-schema-changed]
```

```bash
curl -X POST -H "Authorization: Bearer $GH_PAT" \
  https://api.github.com/repos/org/reasons/dispatches \
  -d '{"event_type":"reasons-schema-changed","client_payload":{"version":"2"}}'
```

- The **caller** defines the routing key (`event_type`, matched against `types:`); arbitrary JSON rides in `${{ github.event.client_payload.* }}`.
- Always runs the **default branch's** workflow file, on the default branch ref.
- Requires a `repo`-scoped PAT or GitHub App token — a higher trust bar than `workflow_dispatch`'s `actions: write`.
- Typical uses: cross-repo orchestration ("upstream published → rebuild downstream"), external CI systems, ChatOps.

**Purpose:** machine-initiated, cross-system triggers.

## The two confusions worth nailing down

**`workflow_call` vs `workflow_run` — composition vs reaction.** `workflow_call` is invoked *at authoring time* as part of a caller's run (one run, caller waits, typed inputs/outputs, caller-pinned version). `workflow_run` is a *runtime* listener (two runs, no inputs, always default-branch code, inspects the triggering run after the fact). Share logic → `workflow_call`. React to a run you may not control → `workflow_run`.

**`workflow_dispatch` vs `repository_dispatch` — both create a fresh run on demand**, but `workflow_dispatch` is GitHub-native and *workflow-scoped* (you name the workflow file, choose a ref, pass typed inputs — human-friendly), while `repository_dispatch` is *repo-scoped* (external HTTP, caller-chosen event type, free-form JSON, default branch only). `workflow_dispatch` = a button in the UI; `repository_dispatch` = an API route another system POSTs to.

## Where each would fit in this repo (hypothetically)

- **`workflow_call`** is the most natural fit. `reasons` is an importable library (per `CLAUDE.md`, `import reasons`). Adding `workflow_call` alongside the existing triggers in `tests.yml` would let downstream consumers run the identical 211-test suite from their own CI by pinning `uses: your-org/reasons/.github/workflows/tests.yml@v1`.
- **`workflow_run`** would make sense to act on completed runs — e.g., publish test reports for fork PRs (the secrets workaround) or notify after the suite goes green.
- **`workflow_dispatch`** would give maintainers an on-demand "run the full suite (or `check-integrity` smoke tests) against a chosen branch" button.
- **`repository_dispatch`** only makes sense if an external system (e.g., a schema-publishing repo) needed to kick off validation runs here — nothing in the codebase suggests such a consumer exists, and `find_programmatic_dispatch_triggers` confirms no such integration is even documented.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read the `on:` block to confirm which events actually trigger this repo's only workflow (presumably `push`/`pull_request`, but unverified by the observations).
- [general] `reusable-workflow-io-contract` — How `inputs`, `secrets: inherit`, and `outputs` cross the `workflow_call` boundary, plus the nesting and per-file caller limits.
- [general] `fork-pr-artifact-pattern` — The default-branch `workflow_run` listener that makes fork PR results processable with secret access.
- [general] `dispatch-authn-and-refs` — Token scopes (`actions: write` vs `repo`-scoped PAT) and ref-selection rules that distinguish the two dispatch REST endpoints.
- [general] `cross-repo-orchestration` — Choosing between publishing a reusable workflow (`workflow_call`) and firing `repository_dispatch` when coordinating CI across repositories.

## Beliefs

- `repo-contains-single-workflow` — The `.github/workflows/` directory contains exactly one file: `tests.yml`, so the entire trigger comparison is hypothetical for this codebase.
- `repo-defines-no-reusable-workflows` — `workflow_call` appears in zero files, so no workflow in this repo can be invoked via `uses:` from any caller, in this repo or any other.
- `repo-defines-no-dispatch-triggers` — Neither `workflow_dispatch` nor `repository_dispatch` appears anywhere, so no workflow here is startable manually, via `gh workflow run`, or via an external `POST /dispatches` call.
- `repo-defines-no-workflow-run-listeners` — `workflow_run` appears in zero files, so nothing in the repo reacts to the completion of another workflow.
- `repo-calls-no-reusable-workflows` — No `uses:` reference to any `.github/workflows/` path exists, so this repo's CI does not consume reusable workflows from any repository.
