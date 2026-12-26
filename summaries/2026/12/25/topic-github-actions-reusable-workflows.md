---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: How `on: workflow_call:` with `inputs`/`outputs`/`secrets: inherit` works and which refs are callable

# How `on: workflow_call` with `inputs`/`outputs`/`secrets: inherit` Works — and What This Repo Actually Does

## The punchline first: this repo uses none of it

The observations are unambiguous:

| Search | Result |
|---|---|
| Files in `.github/workflows/` | Exactly one: `.github/workflows/tests.yml` |
| `workflow_call` anywhere | 0 matches |
| `uses: .../.github/workflows/` (reusable-workflow calls) | 0 matches |
| `secrets: inherit` | 0 matches |
| `inputs:` / `outputs:` | 0 matches each |

So: **`.github/workflows/tests.yml` is not a reusable workflow, nothing in the repo calls one, and no inputs/outputs/secrets are plumbed anywhere.** The answer to "which refs are callable" for this repo is *none* — if any workflow anywhere wrote `uses: <this-repo>/.github/workflows/tests.yml@<any-ref>`, GitHub would reject it at parse time because the file at that ref lacks an `on: workflow_call` trigger.

The observations also can't tell us what `tests.yml` *does* run on — only that it exists. The zero grep hits prove it has no `workflow_call` trigger and no `inputs:`/`outputs:` blocks (which also rules out `workflow_dispatch` inputs), but its actual triggers (`push`? `pull_request`?) weren't captured. The intent is inferable from `CLAUDE.md`'s "Running Tests" section: the canonical invocation is `uv run --extra test pytest tests/ -v` (211 tests), so CI almost certainly just runs pytest.

With that established, here are the mechanics you asked about, so you can evaluate whether to introduce them here.

## 1. What makes a workflow callable

A workflow file becomes a *reusable workflow* when it declares `workflow_call`:

```yaml
# .github/workflows/reusable-tests.yml
on:
  workflow_call:
    inputs:
      python-version:
        description: "Interpreter to test against"
        type: string            # string (default) | boolean | number | choice
        required: false
        default: "3.12"
    outputs:
      test-count:
        description: "Tests executed"
        value: ${{ jobs.tests.outputs.count }}   # maps a job output up to the interface
    secrets:
      codecov-token:
        required: false
```

Key facts:

- `workflow_call` can coexist with other triggers (`push`, `pull_request`, `workflow_dispatch`) in the same file. The common pattern is declaring **both** `workflow_dispatch` and `workflow_call` so the file is manually runnable *and* callable. Each event declares its own `inputs:` block — they do not merge.
- A file with **only** `workflow_call` can never start on its own; there is no UI/API trigger for it directly.

## 2. Inputs — a typed contract

- Caller supplies them via job-level `with:`; the called workflow reads `${{ inputs.python-version }}`.
- `required: true` with no default means the caller *must* supply the input or the run fails validation before any job starts.
- Unlike old-style all-string dispatch inputs, `workflow_call` inputs are genuinely typed — a `boolean` input works directly in `if:` conditions.
- When the same file runs via `push`/`pull_request` (no caller), the `inputs` context is empty — guard accordingly.
- Inputs do not auto-flow through nested calls; each caller maps its own `inputs.*` into the next `with:`.

## 3. Outputs — a three-hop mapping

This is the part people trip over. The chain:

1. **Step writes**: `echo "count=211" >> "$GITHUB_OUTPUT"` (with `id: pytest`)
2. **Job exports**: `outputs: count: ${{ steps.pytest.outputs.count }}`
3. **Workflow interface**: `on.workflow_call.outputs.count.value: ${{ jobs.tests.outputs.count }}`
4. **Caller reads from the *calling job***, not the called workflow: `${{ needs.call-tests.outputs.count }}`

Outputs are strings, and only `workflow_call` has them (`workflow_dispatch` does not).

## 4. Secrets — explicit contract vs. `secrets: inherit`

**Explicit passing** honors the declared contract:

```yaml
jobs:
  call-tests:
    uses: ./.github/workflows/reusable-tests.yml
    with:
      python-version: "3.11"
    secrets:
      codecov-token: ${{ secrets.CODECOV_TOKEN }}
```

**`secrets: inherit`** replaces the mapping and forwards *every* secret visible to the caller. Operationally:

- All-or-nothing per job: you cannot mix `inherit` with named secrets in the same call.
- It **bypasses the declaration contract** — the called workflow can reference secrets it never declared. Adding a secret to the caller silently widens the callee's access; review the callee's diffs with that lens.
- `GITHUB_TOKEN` is always implicitly available and never needs forwarding; the called workflow cannot grant itself more `permissions` than the caller's token has.
- On `pull_request` events from **forks**, secrets are never available, so `inherit` forwards nothing.
- Never `inherit` into a workflow whose ref you don't control; for third-party reusable workflows, pin a full commit SHA and pass secrets explicitly and minimally.
- The called workflow runs in the **caller's context** (runners, billing, environments, `vars`), which is why secrets resolve against the caller.

## 5. Which refs are callable

| Call target | Syntax | Ref rules |
|---|---|---|
| Same repo | `uses: ./.github/workflows/x.yml` | Ref optional; resolved at **the caller's commit**. If you write a ref, it must equal the caller's ref or the run fails validation — you cannot call a different branch's copy of a local workflow. |
| Another repo | `uses: owner/repo/.github/workflows/x.yml@ref` | Ref **mandatory**: branch, tag, or full SHA. Nothing defaults to the target's default branch. |

Additional rules worth internalizing:

- The `@ref` is part of the file *location*, not a checkout hint — GitHub fetches the called file and evaluates its `workflow_call` trigger at exactly that ref. A ref is only callable if the file **at that ref** has the trigger: add it on `main` and an older tag `@v1` still can't be called.
- Cross-repo visibility: public repos' reusable workflows are callable by anyone; private repos' only within the same organization, subject to Actions settings, and the caller's token needs sufficient permission (in practice `permissions: actions: read`).
- Fork PRs cannot make cross-repo calls at all (read-only fork `GITHUB_TOKEN`).

## 6. Constraints before adopting it here

- A calling job (`uses:`) may only define `name`, `with`, `secrets`, `needs`, `if`, `permissions`, `strategy`, `concurrency`. It cannot define `steps`, `runs-on`, `container`, or `services`.
- Nesting is capped (currently documented: 4 levels deep, 20 unique reusable workflows per run); matrix strategies multiply usage but compose cleanly: `with: python-version: ${{ matrix.python }}`.

**Where it would pay off here:** with exactly one workflow, a same-repo caller doesn't exist. The realistic win is cross-repo — `CLAUDE.md` mentions tool-name ablation studies, implying a family of similar CLI tools. Adding `workflow_call` to `tests.yml` (keeping `push`/`pull_request` triggers) would let sibling repos run your pytest suite via a pinned `@ref`, passing inputs like `python-version` and reading back `test-count`.

## What's missing from the observations

1. **The contents of `.github/workflows/tests.yml`** — triggers, runner, steps. The greps tell us what's *absent*, not what's *present*.
2. **Cross-repo callers** — not greppable from this repo; `uses:` references to this repo would live in other repos (and would fail today anyway).
3. **No line numbers** were captured for any file, so I can only reference files, not lines.
4. **Git history** — whether `workflow_call` was ever present and removed.
5. **Org/repo Actions settings** (allowed actions, reusable-workflow access) — these gate cross-repo callability and live outside the repo.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The repo's entire CI surface; its triggers, runner, and steps were never captured — read it before any refactor toward reusable workflows.
- [general] `same-repo-ref-matching` — Verify empirically how local `uses:` refs resolve (caller's commit, ref-must-match errors) by calling a local reusable workflow from a feature branch.
- [general] `secrets-inherit-security` — Map the trust boundary: what `inherit` forwards, what fork PRs receive, and why third-party calls should be SHA-pinned.
- [file] `CLAUDE.md` — Documents the canonical test invocation (`uv run --extra test pytest tests/ -v`, 211 tests) that a reusable test workflow would parameterize.
- [diff] `.github/workflows/tests.yml` — `git log -p` on the CI file to see whether reusable-workflow patterns were ever tried and reverted.

## Beliefs

- `calling-tests-yml-requires-workflow-call-trigger` — Any `jobs.<id>.uses` reference to `.github/workflows/tests.yml` fails, because the file contains no `workflow_call` trigger (repo-wide grep: 0 matches).
- `repo-defines-no-reusable-workflow-callers` — No file in the repo contains `uses: .github/workflows/…`, `secrets: inherit`, `inputs:`, or `outputs:`, so the repo neither calls reusable workflows nor exposes a callable interface.
- `workflows-dir-contains-tests-yml-only` — `.github/workflows/` holds exactly one entry (`tests.yml`), making that single file the repo's entire CI surface.
- `test-invocation-requires-uv-extra-test` — `CLAUDE.md` specifies `uv run --extra test pytest tests/ -v` as the canonical test command and states the suite covers 211 tests.
