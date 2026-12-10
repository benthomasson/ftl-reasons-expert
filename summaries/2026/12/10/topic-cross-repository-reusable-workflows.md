---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Check callers in other repositories that might reference `owner/repo/.github/workflows/tests.yml@ref`, though this would still require `workflow_call` in the callee.

# Checking for External Callers of `tests.yml`

## What the codebase actually shows

The repository contains exactly one workflow file — `.github/workflows/tests.yml` (per `list_workflows`, `total_entries: 1`). Reading it (`read_tests_workflow`, 83 lines, 82 returned) shows the trigger block at the top:

```yaml
on:                          # line 1
  push:                      # line 2
    branches: [main]         # line 3
  pull_request:              # line 4
    branches: [main]         # line 5
```

There is **no `workflow_call:` and no `workflow_dispatch:`** anywhere in the file. The rest of the file (lines 7–83) defines three jobs: `test` (Python matrix 3.10–3.13), `test-pg` (Postgres service), and `test-cluster`.

## Can other repos reference it?

The syntax you quoted — `uses: owner/repo/.github/workflows/tests.yml@ref` — is *reusable workflow* syntax. GitHub requires the **callee** to opt in with an `on: workflow_call:` trigger. Because `tests.yml` only declares `push` and `pull_request`, GitHub will **refuse to run** any external `uses:` reference pointing at this file, even if one exists. So:

1. **No external caller can currently resolve successfully** — the callee is not declared callable.
2. **No in-repo caller exists** either — `find_workflow_events_and_uses` returned 0 matches for `workflow_call|workflow_dispatch|tests\.yml|uses:` and `find_workflow_refs_in_python` found no `workflow_call` or reusable-workflow references.

The only `owner/repo` hits are in `tests/test_pin_sources.py` (lines 95, 98, 106, 112, 115, 181), e.g.:

```python
url = "https://github.com/owner/repo/blob/main/path/to/file.py"
```

These are synthetic URL fixtures for a `pin_sources` function that rewrites branch refs to commit SHAs — they have nothing to do with workflow callers.

## Important caveat about the observations

`find_all_uses_in_workflows` returned `total_count: 0` for the pattern `uses:`, yet `.github/workflows/tests.yml` clearly contains `uses: actions/checkout@v4` (≈ line 21) and `uses: astral-sh/setup-uv@v5` (≈ line 24). This strongly suggests the search was scoped in a way that excluded hidden directories (`.github/`) or otherwise failed to scan the workflow. That means the "no matches" results should **not** be treated as proof that no workflow ever uses an external action/workflow — only the direct file read of `tests.yml` is trustworthy here.

## What this observation cannot answer

Enumerating **callers in other repositories** is fundamentally impossible from a single checkout. You'd need one of:

- GitHub **global code search** (`uses: <owner>/<repo>/.github/workflows/tests.yml` — requires auth and code-search index access).
- An **org-wide audit** (e.g., `gh api` over every repo's `.github/workflows/*.yml`, or GitHub's dependency graph / CodeQL queries).
- The **reusable-workflow usage report** that GitHub exposes per-repo (shown under "Actions → Reusable workflows" in the UI / via the GraphQL API).

Without one of those data sources, the safest statement from this codebase is: *"This repo does not call its own `tests.yml` via `workflow_call`, and `tests.yml` itself is not declared callable, so any external caller would currently break."*

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Confirm the exact trigger block (lines 1–5) and job matrix (lines 7–83) before proposing a `workflow_call` addition
- [general] `github-actions-reusable-workflows` — How `on: workflow_call:` with `inputs`/`outputs`/`secrets: inherit` works and which refs are callable
- [general] `github-code-search-cross-repo` — How to authentically enumerate external `uses:` references (global search, org audit, dependency graph)
- [file] `tests/test_pin_sources.py` — Establish why `owner/repo` appears at lines 95–181 and rule it out as a workflow reference
- [diff] `add-workflow-call-trigger` — Draft the minimal diff that adds `workflow_call:` to `tests.yml` without breaking push/PR behavior

## Beliefs

- `tests-workflow-lacks-workflow-call` — `.github/workflows/tests.yml` declares only `push` and `pull_request` triggers (lines 1–5); no `workflow_call` or `workflow_dispatch` exists in the file.
- `callable-workflow-requires-workflow-call` — A cross-repo `uses: owner/repo/.github/workflows/tests.yml@ref` reference requires the callee to declare `on: workflow_call:` before GitHub will run it.
- `no-in-repo-tests-workflow-callers` — No file in this repository references `tests.yml` or `workflow_call`, per `find_workflow_events_and_uses` and `find_workflow_refs_in_python`.
- `owner-repo-matches-are-url-fixtures` — The six `owner/repo` hits in `tests/test_pin_sources.py` (lines 95, 98, 106, 112, 115, 181) are synthetic URL strings for the source-pinning helper, not workflow references.
- `workflow-uses-grep-is-unreliable-here` — `find_all_uses_in_workflows` reports 0 `uses:` matches despite `actions/checkout@v4` and `astral-sh/setup-uv@v5` appearing in `tests.yml`, so the search scope likely excluded `.github/`.
