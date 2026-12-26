---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Distinguish reusable-workflow invocation (`workflow_call` / `uses`) from completion-triggered execution (`workflow_run`).

# Reusable Workflows vs. Completion-Triggered Workflows — What This Repo Actually Uses

## The conceptual distinction

GitHub Actions offers two mechanisms for one workflow to interact with another, and they're near-opposites in coupling:

| | `workflow_call` (reusable workflow) | `workflow_run` (completion-triggered) |
|---|---|---|
| **Model** | *Pull* — the caller explicitly invokes the callee | *Push* — the watcher listens for another workflow to finish |
| **Declaration** | Callee: `on: workflow_call` (+ `inputs:`, `secrets:`) | Watcher: `on: workflow_run: workflows: [name], types: [completed]` |
| **Invocation site** | **Job level**: `jobs.<id>.uses: owner/repo/.github/workflows/x.yml@ref` | No invocation — GitHub fires it automatically after the watched run completes |
| **Data flow** | Caller → callee via `with:` inputs and `secrets:` | Watcher reads `github.event.workflow_run.*` from the completed run |
| **Run topology** | Nested *inside* the caller's run (appears as a child job) | A separate, independent run in the Actions tab |
| **Awareness** | Both sides know about each other | The watched workflow knows nothing about its watchers |
| **Typical use** | Shared build/test templates reused across repos/jobs | Post-CI deployment, notification fan-out, cleanup after CI passes |

The mental model: `workflow_call` is a **function call**; `workflow_run` is an **event listener**.

## What this repository actually does: neither

The observations are unambiguous here:

- `find_workflow_call_triggers` → **0 matches** for `workflow_call`
- `find_workflow_run_triggers` → **0 matches** for `workflow_run`
- `find_workflow_run_watched_workflows` → **0 matches** for `workflows:` (the key that would name the watched workflows)
- `find_yaml_extension_triggers_fallback` → **0 matches** for `workflow_` at all — this catch-all would have caught either trigger anywhere in `.github/workflows/`

The repo contains exactly one workflow file, `.github/workflows/tests.yml`, and per `CHANGELOG.md:60` ("GitHub Actions CI workflow for running tests on push and PR (#8)") it is a plain, self-contained CI workflow. It's a **leaf node**: nothing calls it, and it watches nothing.

## The `uses:` red herring

This is the part of the observations most likely to cause confusion. `find_uses_invocations` returned **six hits** for `uses:` — but every one is a **step-level action invocation**, not a reusable-workflow call:

| Line | Text | Kind |
|---|---|---|
| `tests.yml:17` | `- uses: actions/checkout@v4` | Action |
| `tests.yml:20` | `uses: astral-sh/setup-uv@v5` | Action |
| `tests.yml:46` | `- uses: actions/checkout@v4` | Action |
| `tests.yml:49` | `uses: astral-sh/setup-uv@v5` | Action |
| `tests.yml:63` | `- uses: actions/checkout@v4` | Action |
| `tests.yml:66` | `uses: astral-sh/setup-uv@v5` | Action |

The `uses:` key is **overloaded** in GitHub Actions syntax:

- **Step level** (an item inside `steps:`) → references an *action*: `owner/action@ref`. Note the `- ` list-item prefix on lines 17, 46, 63 — these live inside `steps:` blocks.
- **Job level** (`jobs.<id>.uses:`) → references a *reusable workflow*: the value must be a path to a workflow file (contains `.github/workflows/`), and the job will have no `runs-on` or `steps` of its own.

A quick discriminator you can apply to this codebase: every `uses:` here targets an action repository (`actions/…`, `astral-sh/…`) with a tag ref (`@v4`, `@v5`) — the classic action shape. A reusable-workflow call would look like `uses: some-org/some-repo/.github/workflows/tests.yml@main`.

There's also a structural corollary: a job-level `uses:` can only call a workflow that declares `on: workflow_call`. Since **zero** workflows in this repo declare it, `tests.yml` is not reusable — no other workflow, in this repo or another, can invoke it as a callable unit.

## What the structure suggests

The three checkout → setup-uv pairs (17→20, 46→49, 63→66), spaced ~26 lines apart, suggest **three jobs** each bootstrapping a uv-based Python environment before running tests. Notably, all three jobs repeat the identical prologue — exactly the duplication that `workflow_call` exists to eliminate. If this repo ever grows, extracting that prologue into a reusable workflow would be the natural refactor.

## What the observations are insufficient to show

- **The `on:` block of `tests.yml` was never captured.** We infer `push` + `pull_request` triggers from `CHANGELOG.md:60` and the absence of any `workflow_` match, but direct confirmation requires reading the top of the file.
- **Job names/IDs and the test steps** between the setup actions are unknown — we only see the prologues.
- **Local composite actions** (a `.github/actions/` directory) weren't checked — though since all six `uses:` targets are external repos, no local action is invoked even if one exists.

---

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read top-to-bottom to confirm the `on:` block (expected: `push` + `pull_request`), identify the three job IDs, and see what each job actually tests after setup-uv runs.
- [general] `action-vs-workflow-uses` — Master the overloading of `uses:` — step level (`owner/action@ref`) vs. job level (path containing `.github/workflows/`) — since a naive grep for `uses:` cannot distinguish the two, as this repo demonstrates.
- [general] `reusable-workflow-migration` — How to extract the repeated checkout/setup-uv prologue (lines 17–20, 46–49, 63–66) into a `workflow_call` workflow with inputs like `python-version` and test arguments.
- [general] `workflow-run-semantics` — GitHub's rules for `workflow_run`: watchers must live on the default branch, run the default branch's workflow file version, and read the watched run's artifacts/SHA via `github.event.workflow_run.*`.
- [file] `CHANGELOG.md` — Line 60 references PR #8 that introduced the CI workflow; tracing it explains why push + PR was chosen over any cross-workflow triggering.

## Beliefs

- `tests-yml-has-no-cross-workflow-trigger` — `.github/workflows/tests.yml` declares neither `workflow_call` nor `workflow_run`; a catch-all grep for `workflow_` across `.github/workflows/` returns zero matches.
- `all-uses-are-step-level-actions` — Every `uses:` in `.github/workflows/tests.yml` (lines 17, 20, 46, 49, 63, 66) is a step-level invocation of `actions/checkout@v4` or `astral-sh/setup-uv@v5`; none is a reusable-workflow call.
- `missing-workflow-call-prevents-reusable-invocation` — Because no workflow in this repo declares `on: workflow_call`, `tests.yml` cannot be invoked by any other workflow via job-level `uses:`.
- `tests-workflow-triggers-on-push-and-pr` — The repo's sole workflow is a CI test workflow that runs on `push` and `pull_request` events, per CHANGELOG.md line 60 (PR #8).
- `ci-uses-uv-toolchain` — All three job prologues in tests.yml run `astral-sh/setup-uv@v5` (lines 20, 49, 66), so CI executes the test suite under the uv package manager rather than pip/setup-python.
