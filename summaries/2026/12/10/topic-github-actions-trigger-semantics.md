---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Distinguish reusable-workflow invocation via `workflow_call` from event triggers like `workflow_run`, `workflow_dispatch`, and `repository_dispatch`.

Based on the observations, this repository has only one GitHub Actions workflow file:

- `.github/workflows/tests.yml`

All searches relevant to the distinction returned zero matches:

- `workflow_call` definitions: `0`
- `workflow_run` triggers: `0`
- `workflow_dispatch` triggers: `0`
- `repository_dispatch` triggers: `0`
- reusable-workflow callers matching `uses:.*\.github/workflows`: `0`
- workflow-docs mentions of any of those terms: `0`

So the codebase does **not** currently contain an example of any of these mechanisms. No line numbers or function symbols are available from the observations because no matches were found. To verify the actual trigger used by `.github/workflows/tests.yml`, the file contents would need to be inspected.

## Conceptual distinction

| Mechanism | Where it appears | How it is invoked | Purpose |
|---|---|---|---|
| `workflow_call` | In the **callee** workflow under `on:` | Another workflow invokes it from a job using `uses:` | Reusable workflow composition |
| `workflow_run` | In a workflow under `on:` | GitHub starts it when another workflow run completes | Workflow chaining/reaction |
| `workflow_dispatch` | In a workflow under `on:` | Manual start via UI, CLI, or API | Manually triggered workflow |
| `repository_dispatch` | In a workflow under `on:` | External system calls GitHub API with an event type | Webhook-like custom event trigger |

The key syntactic distinction is:

```yaml
# A reusable workflow definition
on:
  workflow_call:
    inputs: ...
    secrets: ...
```

is consumed by another workflow like this:

```yaml
jobs:
  call-tests:
    uses: ./.github/workflows/tests.yml
    with: ...
    secrets: inherit
```

Whereas these are event triggers:

```yaml
on:
  workflow_run:
    workflows: ["Build"]
    types: [completed]

on:
  workflow_dispatch:
    inputs: ...

on:
  repository_dispatch:
    types: [deploy-request]
```

So `workflow_call` is about **reuse**: one workflow invokes another workflow as a job. `workflow_run`, `workflow_dispatch`, and `repository_dispatch` are about **starting a workflow in response to an event or external request**.

In this repository, the searches show no evidence of either reusable workflow definitions, reusable workflow callers, or the listed event triggers. The only observed workflow file is `.github/workflows/tests.yml`, but its `on:` block is not included in the observations.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read its `on:` block to confirm which trigger or triggers the existing workflow actually uses.
- [general] `workflow-call-vs-event-trigger-syntax` — Compare `on: workflow_call` with `on: workflow_run`, `on: workflow_dispatch`, and `on: repository_dispatch`.
- [general] `reusable-workflow-caller-pattern` — Understand why reusable workflows are invoked from a job-level `uses:` while event-triggered workflows are configured under `on:`.
- [general] `workflow-run-artifact-handoff` — Explore how `workflow_run` workflows typically consume artifacts or query the API rather than receiving direct `inputs`/`secrets`.
- [repo] `.github/workflows` — Confirm whether any additional workflow files exist outside the observed single-file result.

## Beliefs

- `single-workflow-file` — `.github/workflows` contains exactly one workflow file, `.github/workflows/tests.yml`.
- `no-workflow-call-definitions-in-observed-search` — The `workflow_call` search returned zero matches in the observed scope, so no reusable workflow definition is evidenced.
- `no-event-trigger-patterns-in-observed-search` — Searches for `workflow_run`, `workflow_dispatch`, and `repository_dispatch` each returned zero matches.
- `no-reusable-workflow-callers-in-observed-search` — The `uses:.*\.github/workflows` caller search returned zero matches.
- `workflow-docs-search-is-empty` — The combined documentation search for `workflow_call|workflow_run|workflow_dispatch|repository_dispatch` returned zero matches.
