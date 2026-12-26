---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Check for reusable workflows, composite actions, environment secrets, and env-variable indirection that could hide secret usage.

# Checking for Hidden Secret Usage: Findings

## Why this check exists

A naive secret audit greps for `secrets.` and stops there. That misses four common indirection paths:

1. **Reusable workflows** (`on: workflow_call`) — a caller passes secrets into a callee, which references them as `inputs.*` or via `secrets: inherit` (note: `inherit` contains no dot, so a `secrets\.` regex misses it entirely).
2. **Composite actions** (`uses: ./...`) — steps run in the caller's context, and secrets can be forwarded through `env:` or `with:` blocks.
3. **Environment secrets** (`environment:` on a job) — the secret *store* lives in GitHub repo settings, not in code; `environment:` is the only in-repo trace of it.
4. **Env-variable indirection** — `env: TOKEN: ${{ secrets.X }}` declared at job level, consumed elsewhere as `${{ env.TOKEN }}`, or read from Python via `os.environ` / `os.getenv`. The `secrets.` literal appears once, far from the point of use.

## What the observations show

The CI surface is about as small as it can be. The `.github` directory contains exactly two entries: the `workflows/` directory and a single file, `.github/workflows/tests.yml`. There is no `.github/actions/` directory, so no local composite actions exist in the conventional location.

Every pattern scan across the repo came back empty:

| Scan | Pattern | Matches | What a match would have meant |
|---|---|---|---|
| Secret references | `secrets\.` | 0 | An explicit reference to any secret, including `secrets.GITHUB_TOKEN` |
| Reusable workflows | `workflow_call` | 0 | A workflow invocable via `uses: ./.github/workflows/...` |
| Local composite actions | `uses:\s*\./` | 0 | A step delegating to an action defined in this repo |
| Environment-scoped jobs | `environment:` | 0 | A job whose secret lookups resolve to a GitHub environment store |
| Context indirection | `\b(env\|vars\|inputs)\.` | 0 | Any `${{ env.* }}`, `${{ vars.* }}`, or `${{ inputs.* }}` expression |
| Python env access | `os\.(environ\|getenv)` | 0 | Code reading environment variables at runtime |
| Secret-named identifiers | `(TOKEN\|API_KEY\|SECRET\|PASSWORD)` | 0 | Any identifier suggesting credential handling in Python |

Since all match lists are empty, there are **no line numbers to cite** — the only addressable artifact is `.github/workflows/tests.yml` itself.

## Interpretation

Combining the results, each indirection path is closed off:

- **No `secrets.` anywhere** means no secret — repo, org, or environment-scoped — is explicitly referenced by any workflow step. `secrets: inherit` forwarding is also moot: it only applies to reusable workflow calls, and no `workflow_call` definitions or `uses: ./` invocations exist.
- **No `environment:`** means no job consults an environment-level secret store, so all secret lookups would have to be repo/org-scoped — and there are none of those either.
- **No `env.`/`vars.`/`inputs.` expressions** means there is no workflow-level indirection layer where a secret could be stashed and referenced indirectly.
- **No `os.environ`/`os.getenv` and no credential-shaped identifiers in Python** means the code under test doesn't read environment variables at all, closing the last-mile path from runner env to application code.

The one channel these scans cannot rule out is the **auto-injected `GITHUB_TOKEN`**. Every workflow job receives one implicitly — no `secrets.` reference required. Whether that matters depends on the `permissions:` block and which third-party actions `tests.yml` runs, and the observations don't cover either.

## What's missing from the observations

- **The contents of `tests.yml` were never shown.** We know what it *doesn't* contain (all seven patterns), but not what it *does*: triggers, `permissions:`, and any third-party `uses:` entries (e.g., `actions/checkout@v4` — the `uses:\s*\./` regex only catches local paths, not `org/action@ref`).
- **Regex blind spots**: bracket access (`${{ secrets['NAME'] }}`), the `github.token` context property, and `secrets: inherit` all evade the `secrets\.` pattern.
- **The repo root was not enumerated.** A root-level `action.yml` composite action could exist (though nothing invokes it via `uses: ./`, so it would be dead weight).
- **No scan for `env:` mapping blocks** (the `\b(env|vars|inputs)\.` pattern requires a dot; a bare `env:` key defining variables wouldn't match). Harmless here only because there are no `secrets.` references for such a block to wrap.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read it end-to-end to confirm triggers, `permissions:`, and third-party `uses:` actions; the scans prove absence of secret references, not what the workflow actually executes.
- [general] `implicit-github-token` — Every job gets a scoped `GITHUB_TOKEN` with no `secrets.` reference; verify the token's permissions and whether any third-party action in `tests.yml` can use it.
- [general] `bracket-and-context-secret-access` — Grep for `secrets[`, `github.token`, and `secrets: inherit` to close the regex blind spots the `secrets\.` pattern leaves open.
- [general] `env-mapping-blocks` — Search for bare `env:` keys (without the dot) in `tests.yml`; the indirection scan only catches `env.*` expressions, not variable *definitions*.
- [repo] `repo-root-action-manifest` — Enumerate the repository root for `action.yml`/`action.yaml`, which would define a composite action outside the `.github` tree.

## Beliefs

- `github-dir-contains-single-workflow` — The `.github` tree contains exactly one workflow file (`.github/workflows/tests.yml`) and no `actions/` directory, so no local composite actions are defined.
- `repo-defines-no-reusable-workflows` — No file contains `workflow_call`, so no workflow in this repo can be invoked via `uses: ./.github/workflows/*`.
- `workflows-reference-zero-secrets` — Zero occurrences of the `secrets.` prefix exist across workflows, so no secret (including `secrets.GITHUB_TOKEN`) is explicitly referenced.
- `no-job-declares-environment` — No job declares `environment:`, so no job consults a GitHub environment-scoped secret store or its protection rules.
- `python-has-no-env-reads` — No Python file calls `os.environ` or `os.getenv`, and no identifier matching TOKEN/API_KEY/SECRET/PASSWORD appears, so there is no code-level environment indirection for secrets.
