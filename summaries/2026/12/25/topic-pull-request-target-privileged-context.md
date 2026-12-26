---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Understand how base-repository secrets and tokens differ between `pull_request` and `pull_request_target`.

# Base-Repo Secrets & Tokens: `pull_request` vs. `pull_request_target`

## The core mechanism

The difference in secret/token availability is a *consequence* of a more fundamental difference: **which copy of the workflow file GitHub executes, and in whose context the run happens.**

**`pull_request`** runs the workflow from the **PR's merge ref** (`refs/pull/N/merge`). For a PR from a fork, that workflow file is attacker-controllable — the fork author can edit `.github/workflows/tests.yml` in their branch and change what runs. GitHub therefore treats the entire run as untrusted:

- **Base-repository secrets are withheld.** Every `${{ secrets.* }}` expression silently resolves to an empty string — it does not error.
- **The auto-injected `GITHUB_TOKEN` is read-only**, and this override applies regardless of repository defaults or any `permissions:` block.

**`pull_request_target`** runs the workflow from the **base repository's default branch** — the trusted copy, which a fork author cannot modify. The run executes in the base repo's context: `github.ref` points at the default branch and `github.sha` at its HEAD, *not* at the PR. Because the workflow definition is trusted:

- **Base-repository secrets are available** and resolve normally.
- **The `GITHUB_TOKEN` is read/write**, bounded only by a `permissions:` block or repo/org default settings.

## Side by side (fork PRs)

| Property | `pull_request` | `pull_request_target` |
|---|---|---|
| Workflow file executed | PR merge ref (fork-controlled) | Base default branch (trusted) |
| `github.ref` / `github.sha` | `refs/pull/N/merge` / merge commit | Base default branch / its HEAD |
| Base-repo secrets | **Withheld** (empty-string resolution) | **Available** |
| `GITHUB_TOKEN` | **Read-only** (forced) | **Read/write** (modulo `permissions:`) |
| What is trusted | Nothing — least privilege | The workflow definition only |

Two corollaries worth internalizing:

1. **The footgun:** under `pull_request_target`, if a job explicitly checks out the PR head (`ref: ${{ github.event.pull_request.head.sha }}`) and then runs build scripts from that checkout, untrusted fork code executes *with* base secrets and a write token. This is the classic "pwn request" vulnerability pattern.
2. **The distinction only bites on fork PRs.** For same-repo branch PRs, `pull_request` already grants secrets and a normal token, since the author has push access anyway.

## What the observations show about *this* repo

- `.github/workflows/tests.yml` **line 6** declares `pull_request:` — the least-privileged trigger. Every PR-triggered run here executes the merge-ref copy of the workflow and, for fork PRs, receives no base secrets and a read-only token.
- **0 matches** for `pull_request_target` — nothing in `.github/workflows` opts into base-secret exposure for fork PRs; no run ever executes the default-branch copy of the workflow for a PR.
- **0 matches** for `secrets.` — the workflow consumes no base-repo secrets, so the availability difference between the two triggers is *unobservable* through this repo's CI as configured: there is nothing to withhold.
- **0 matches** for `GITHUB_TOKEN` — a token is still implicitly injected into every job (GitHub always provides one), but no step uses it.
- **0 matches** for `permissions` — no `permissions:` block exists, so token scope falls back to repo/org defaults. Under a fork PR with `pull_request`, the forced read-only override wins; under `pull_request_target`, the defaults would apply in full.
- **0 doc matches** for `pull_request_target` — there is no internal documentation of this trade-off to consult.

## What the observations cannot tell us

These are pattern searches over declarations and absences — they establish *that* this repo sits entirely on the safe side of the distinction, but they cannot demonstrate the `pull_request_target` half from within the codebase. Missing:

1. **The body of `tests.yml`.** We only see line 6. We don't know whether its jobs check out code, execute package-manager scripts (which run the repo's own build tooling), or read `github.event.pull_request.*` context — all of which determine the real blast radius if line 6 were ever flipped to `pull_request_target:`.
2. **The secrets inventory.** Whether any repo/org secrets are configured at all — secret availability is moot if none exist.
3. **Default token permissions.** Whether Settings → Actions → Workflow permissions is restricted (read-only) or permissive (read/write) — this is not visible from workflow files.
4. **Fork expectations.** Whether this repo even anticipates fork contributions, which is when the distinction becomes live.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The only workflow in the repo; its job bodies, checkout steps, and any `github.event.pull_request.*` usage determine what fork code could execute and what a trigger change would expose.
- [general] `fork-pr-secret-withholding-rules` — GitHub's exact gating logic: which events receive base-repo secrets, how same-repo PRs differ from fork PRs, and why `${{ secrets.* }}` silently resolves to empty strings instead of failing.
- [general] `pwn-request-patterns` — The known-vulnerable combination of `pull_request_target` + explicit head checkout + running build scripts from the PR's code, and how it leaks secrets to fork authors.
- [general] `github-token-default-permissions` — How Settings → Actions → Workflow permissions and job-level `permissions:` blocks bound the token, and why their absence here defers scope to repo defaults.
- [diff] `.github/workflows/tests.yml:6` — The concrete edit `pull_request:` → `pull_request_target:`; trace how the executed workflow copy, `github.ref`/`github.sha`, secret resolution, and token scope would each change.

## Beliefs

- `tests-yml-triggers-on-pull-request` — `.github/workflows/tests.yml` declares `pull_request:` at line 6, so PR runs execute the workflow version from the PR's merge ref, not the base's default branch.
- `repo-contains-zero-pull-request-target-usage` — No workflow or documentation in the repo references `pull_request_target`, so no CI path can expose base-repo secrets or a read/write token to a fork-PR run.
- `workflows-consume-no-secrets-or-token` — `.github/workflows/tests.yml` contains zero references to `secrets.*` or `GITHUB_TOKEN`, making the trigger-dependent difference in secret/token availability unobservable in this repo's CI as configured.
- `tests-yml-lacks-permissions-block` — `.github/workflows/tests.yml` defines no `permissions:` block, so its `GITHUB_TOKEN` scope inherits repository/organization defaults.
- `fork-pull-request-prevents-base-secret-access` — For PRs opened from forks, the `pull_request` trigger causes GitHub to withhold all base-repo secrets and issue a read-only `GITHUB_TOKEN`, while `pull_request_target` enables both.
