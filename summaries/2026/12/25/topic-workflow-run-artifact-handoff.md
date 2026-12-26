---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Explore how `workflow_run` workflows typically consume artifacts or query the API rather than receiving direct `inputs`/`secrets`.

# `workflow_run` Data Consumption in This Codebase

## Short Answer: The Pattern Doesn't Exist Here

The observations are insufficient to explore this pattern **in this repository** — not because the searches were incomplete, but because the repo contains none of the machinery involved. Every relevant search came back empty:

| Search | Pattern | Matches |
|---|---|---|
| `workflow_run` usage | `workflow_run` | **0** |
| Artifact actions | `download-artifact\|upload-artifact` | **0** |
| API query patterns | `gh api\|github-script\|github.rest\|api.github.com` | **0** |
| Inputs/secrets usage | `secrets\.\|inputs\.` | **0** |
| Token & permissions | `permissions:\|GITHUB_TOKEN\|token:` | **0** |

The `.github/workflows` directory holds exactly one file, `tests.yml`, and CLAUDE.md (read in full — all 99 lines) documents a self-contained Python library: the "reasons" belief-tracking system based on Doyle's 1979 TMS, with SQLite persistence and 211 tests. Its only CI-relevant content is the "Running Tests" section (`uv run --extra test pytest tests/ -v`). There is **no upstream/downstream workflow pair** here, so there is nothing consuming artifacts or querying the API on a `workflow_run` trigger.

## What the Zero Matches Still Tell Us

The absence of *all five* patterns tightly constrains what `tests.yml` can be. Combined with CLAUDE.md's project structure, the strong inference is:

- `tests.yml` is a minimal push/PR-triggered pytest job mirroring the documented command.
- It needs no credentials — consistent with a project whose persistence layer is a local SQLite file (`reasons/storage.py`, tested by `tests/test_storage.py`'s "SQLite round-trips") and whose tests touch no networked services.
- It declares no `permissions:` block, so its `GITHUB_TOKEN` runs under the repository's default permission scopes.

## The General Pattern You Asked About

Since the codebase can't illustrate it, here's the context. **`inputs` only exist for `workflow_dispatch` and `workflow_call` triggers.** A `workflow_run`-triggered workflow receives no inputs from the upstream run; its only built-in data channel is the event payload at `$GITHUB_EVENT_PATH` (`github.event.workflow_run.*`), which carries metadata — run ID, head SHA, `conclusion` — but no arbitrary values. **Secrets are repo/org/environment-scoped and never flow run-to-run**; a `workflow_run` workflow has its *own* secret access (it runs on the default branch), which is a different thing entirely. That forces two canonical data-transfer mechanisms:

1. **Artifacts** — upstream `actions/upload-artifact`, downstream `actions/download-artifact`. The classic gotcha: `download-artifact` defaults to the *current* run's artifacts, which are empty in a `workflow_run` workflow, so you must pass `run-id: ${{ github.event.workflow_run.id }}` (plus `github-token`) or use `dawidd6/action-download-artifact`.
2. **API queries** — `gh api /repos/{owner}/{repo}/actions/runs/{id}`, or `actions/github-script` with `github.rest.actions.*` to enumerate the upstream run's artifacts or PR association.

```yaml
on:
  workflow_run:
    workflows: [tests]
    types: [completed]
jobs:
  report:
    if: github.event.workflow_run.conclusion == 'success'
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: test-results
          run-id: ${{ github.event.workflow_run.id }}  # without this: nothing to download
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

**Why this pattern exists:** fork PRs get no secrets and a read-only token, so teams run unprivileged CI on the PR, then a `workflow_run` workflow on the default branch — with full secret access — consumes the PR's artifacts for privileged work (publishing, comments, deploys). Corollary: upstream artifact content is untrusted input. None of this appears in this repo — `tests.yml` doesn't even reference `secrets.GITHUB_TOKEN`.

## What's Missing

1. **The content of `.github/workflows/tests.yml`** — it was never read; only its existence was confirmed. Its `on:` trigger, runner, and steps are unverified (though the five zero-match searches bound it tightly).
2. **A second workflow** — there's no candidate upstream run for a `workflow_run` consumer to react to.
3. **A publish/deploy/release workflow** — the typical home of `workflow_run` chaining — which this repo lacks entirely.
4. **CI notes in CLAUDE.md** — its 99 lines cover the TMS domain model, structure, CLI commands, and design decisions, but contain no CI/CD documentation to fill the gap.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The repo's only workflow; its content was never captured, so reading it would confirm (or break) the "minimal credential-free pytest job" inference and definitively close the question.
- [general] `workflow-run-vs-workflow-call` — GitHub's two chaining mechanisms: `workflow_call` declares `inputs`/`secrets` explicitly while `workflow_run` receives only an event payload — the root cause of the artifact/API workaround pattern.
- [general] `cross-run-artifact-download` — The `run-id: ${{ github.event.workflow_run.id }}` requirement and the `dawidd6/action-download-artifact` alternative; the most common failure point when consuming upstream artifacts.
- [general] `fork-pr-security-model` — Why `workflow_run` exists at all: fork PRs get no secrets, so privileged post-CI steps run on the default branch and must treat upstream artifacts as untrusted.
- [general] `default-github-token-permissions` — What scopes `tests.yml` inherits given no `permissions:` block exists anywhere; check whether this repo's default is read-only or read-write.

## Beliefs

- `workflows-dir-contains-one-workflow` — `.github/workflows` contains exactly one entry: the file `tests.yml`.
- `repo-lacks-workflow-run-trigger` — Zero matches for the `workflow_run` pattern in the codebase search; no workflow in this repo triggers on another workflow's completion.
- `repo-lacks-artifact-and-api-consumption` — Zero matches for `upload-artifact`/`download-artifact` and for `gh api`/`github-script`/`github.rest`/`api.github.com`; no workflow transfers data between runs via artifacts or the REST API.
- `tests-workflow-references-no-secrets-or-inputs` — Zero matches for `secrets\.` and `inputs\.`; the CI test job consumes no credentials and no parameterized inputs.
- `tests-workflow-inherits-default-token-permissions` — Zero matches for `permissions:`/`GITHUB_TOKEN`/`token:`; the workflow's token uses repository-default permission scopes rather than a declared least-privilege block.
