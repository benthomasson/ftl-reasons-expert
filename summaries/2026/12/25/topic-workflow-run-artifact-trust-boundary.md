---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Explore how artifacts or checkouts from a triggering workflow can become an untrusted input to a privileged `workflow_run` job.

# Untrusted Artifacts → Privileged `workflow_run` Jobs

## Short answer for this repo

The pattern your question describes **does not exist in this codebase today**, and the observations prove that rather precisely:

- `list_workflow_files` shows exactly one workflow: `.github/workflows/tests.yml` (`total_entries: 1`).
- Every risky-pattern scan came back empty: `find_workflow_run_triggers` (0 matches), `find_checkout_steps` (0), `find_artifact_steps` (0), `find_triggering_workflow_data_usage` (0), `find_workflow_permissions_blocks` (0), and `find_security_docs_about_workflows` (0).

So there is no privileged `workflow_run` consumer, nothing uploads or downloads artifacts, and — if the scans covered `tests.yml` — the test workflow doesn't even check out code. There is no trust boundary crossing to audit *here* yet. What follows is the general mechanism (why the question matters), how this repo would realistically grow the vulnerability, and what the observations can't tell us.

## The general mechanism

GitHub Actions triggers have asymmetric trust:

| Trigger | Workflow file runs from | Token | Code being executed |
|---|---|---|---|
| `pull_request` (from fork) | merge commit of PR | read-only, no secrets | **untrusted**, but sandboxed |
| `push` to default branch | the pushed ref | default permissions | trusted |
| `workflow_run` | **default branch** | default permissions **+ secrets** | trusted *definition*, privileged *context* |
| `pull_request_target` | **default branch** | write token + secrets | trusted *definition*, privileged *context* |

The trap: a `workflow_run` job is privileged because its *definition* lives on the default branch — but its *event context* describes a completed run, which may have been a fork PR running attacker code. Two channels carry attacker-controlled data across that boundary:

1. **`github.event.workflow_run.head_sha` / `head_branch` / `pull_request_number`** — values chosen by the fork author.
2. **Artifacts uploaded by the triggering workflow** — fully attacker-controlled bytes.

### Variant A — checkout of the triggering SHA

```yaml
on:
  workflow_run:
    workflows: [tests]
    types: [completed]
jobs:
  privileged:
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.workflow_run.head_sha }}   # attacker's commit
      - run: uv run --extra test pytest tests/ -v           # executes fork code, secrets in env
```

The privileged runner executes the fork's tests *and* honors its `pyproject.toml` dependency pins. Note that plain `checkout` in a `workflow_run` (no `ref:`) checks out the trusted default-branch commit — the vulnerability only appears when the ref is wired to the triggering run's head.

### Variant B — artifact-as-code

```yaml
# tests.yml (runs on fork PRs — untrusted)
- run: ./generate-report.sh > report.txt        # attacker-controlled script
- uses: actions/upload-artifact@v4
  with: { name: report, path: report.txt }

# privileged workflow_run job (trusted)
- uses: dawidd6/action-download-artifact@v2
  with:
    run_id: ${{ github.event.workflow_run.id }}  # fetch from the *triggering* run
- run: bash report.txt                           # data → code = game over
```

The subtle point: `actions/download-artifact@v4` can only see artifacts in the same run tree, so fetching from the triggering run requires `run_id`-based actions — that's exactly where the untrusted handoff happens. And even "data-only" processing becomes execution if artifact content is interpolated into `run:` shell, used as a step input, or echoed into a PR comment.

**Standard defenses** (all absent here, per the scans): an explicit `permissions: {}`/minimal block; a gate like `github.event.workflow_run.head_repository.full_name == github.repository` before touching anything; never checking out `head_sha` in a privileged job; `persist-credentials: false` on checkout; treating artifact contents strictly as data.

## How this repo would grow the vulnerability

Given the current shape, the realistic introduction path is:

1. Someone wants fork PRs to publish results, so `tests.yml` gains `upload-artifact` (e.g., a JUnit XML or `reasons export` JSON).
2. Someone wants a trusted job to comment on the PR, so a `workflow_run` workflow is added with `pull-requests: write` — now privileged.
3. That job fetches the artifact by `run_id` and either checks out `head_sha` to "re-run" something, or interpolates artifact content into a script.

The repo-specific sinks are visible in CLAUDE.md's `## Commands` section (lines ~55–78):

- `uv run --extra test pytest tests/ -v` (CLAUDE.md, `## Running Tests`, ~line 84) — against a fork checkout, both the test files and the dependency declarations executed by `uv run` are attacker-controlled. That's Variant A in this repo's terms.
- `uv run reasons import-json network.json` and `import-beliefs beliefs.md` — these are *data* ingestion (JSON round-trip per `tests/test_import_json.py`, markdown parsing per `reasons/import_beliefs.py`), which is the safer posture; risk only materializes if imported values reach a shell/exec sink or if the artifact **path** is used unsanitized.

## What the observations can't tell us (missing)

- **The contents of `.github/workflows/tests.yml`** — we know what's *absent* (no checkout, artifacts, permissions, `workflow_run`) but not what's *present*: its `on:` triggers, jobs, or secrets. A test workflow with no `actions/checkout` is unusual enough to warrant eyeballing the file directly.
- **Repo/org settings** — default `GITHUB_TOKEN` permissions and whether fork PR workflows run at all. With zero `permissions:` blocks, these defaults alone determine future privilege levels.
- **Source of the ingestion code** — `reasons/api.py`, `reasons/import_beliefs.py`, `reasons/cli.py` weren't read; we can't confirm whether JSON/markdown import is pure parsing (`json.load`) or touches `eval`/`pickle`/`os.system` sinks.
- **Cross-repo consumers** — a `workflow_run` boundary could exist in a *different* repo watching this one's runs; nothing here would show it.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The only workflow in the repo; its triggers, steps, and token usage define the current trust boundary, and its actual contents weren't observed.
- [file] `reasons/api.py` — The functional API behind `import-json`/`export`; read it to confirm whether imported JSON stays pure data or reaches exec/format sinks (the Variant B question).
- [file] `pyproject.toml` — Declares the `test` extra and dependencies that `uv run --extra test` resolves and executes; this is the fork-controlled surface if CI ever checks out a `head_sha`.
- [general] `pwn-request-attack-paths` — Canonical write-ups on `workflow_run`/`pull_request_target` exploitation (artifact poisoning, head-SHA checkout, artifact name confusion) and their mitigations.
- [general] `default-github-token-permissions` — Org/repo-level default token scopes, which currently stand in for the missing workflow-level `permissions:` blocks.

## Beliefs

- `repo-contains-single-workflow-file` — `.github/workflows/` contains exactly one entry, `tests.yml`, per `list_workflow_files`.
- `repo-lacks-workflow-run-trigger` — The `workflow_run` pattern scan returned zero matches, so no privileged post-run consumer exists and the untrusted-artifact-to-privileged-job pattern has no live instance in this repo.
- `repo-lacks-artifact-and-checkout-steps` — Zero matches for `actions/checkout` and `upload-artifact|download-artifact` mean no workflow currently moves code or artifacts across a trust boundary.
- `workflows-inherit-default-token-permissions` — No `permissions:` blocks exist anywhere, so any workflow's `GITHUB_TOKEN` scopes come from repo/org defaults rather than workflow-level least privilege.
- `import-json-command-parses-external-json` — `uv run reasons import-json network.json` ingests a caller-supplied JSON file into the belief network, making it the repo's primary sink where untrusted artifact data would land in any future `workflow_run` flow.
