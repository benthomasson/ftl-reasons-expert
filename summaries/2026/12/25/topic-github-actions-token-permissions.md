---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Learn how org/repo defaults and workflow-level `permissions:` blocks affect `GITHUB_TOKEN`.

# How org/repo defaults and workflow-level `permissions:` blocks affect `GITHUB_TOKEN`

## The headline: this repo relies *entirely* on defaults

The observations tell a very clear story, mostly through what's **absent**:

| Observation | Result | Implication |
|---|---|---|
| `list_workflow_files` | 1 entry: `.github/workflows/tests.yml` | One workflow = the entire CI token surface |
| `find_permissions_blocks_in_workflows` | 0 matches | No `permissions:` key anywhere in the workflow — workflow level *or* job level |
| `find_granted_scopes_in_workflows` | 0 matches | No explicit grants like `contents:`, `pages:`, `id-token:`, `read-all`, `write-all` |
| `find_github_token_references_everywhere` | 0 matches | Nothing reads `secrets.GITHUB_TOKEN` |
| `find_github_token_expressions_in_workflows` | 0 matches | No `${{ github.token }}` expressions |
| `find_permissions_mentions_in_docs` | 0 matches | Not documented in any repo docs |
| `list_claude_skills_for_ci_docs` | Only `.claude/skills/reasons/SKILL.md` | The single skill present contains no CI/token conventions (0 `permissions` mentions) |

Note on line numbers: because every search returned `total_count: 0`, **there are no line numbers to cite** — the key artifact here is an absence. The only concrete citable paths are `.github/workflows/tests.yml` and `.claude/skills/reasons/SKILL.md`.

## The resolution chain (why defaults matter here)

`GITHUB_TOKEN` scopes resolve through a precedence chain, most-specific-wins:

```
Org setting  (default scopes + "can repos override?" flag)
  └─> Repo setting  (Settings → Actions → General → Workflow permissions)
        └─> Workflow-level `permissions:` block   ← ABSENT in tests.yml
              └─> Job-level `permissions:` block  ← ABSENT in tests.yml
```

Since `find_permissions_blocks_in_workflows` found zero matches, resolution for `tests.yml` **stops at the repo/org setting**. The token is in one of two possible states, decided entirely outside the code:

1. **Permissive ("Read and write permissions")** — the token gets read/write on all available scopes (`contents`, `issues`, `pull-requests`, `packages`, `pages`, etc.). Common on repos created before GitHub changed the default in February 2023.
2. **Restricted ("Read repository contents and packages")** — the token gets only `contents: read` + `packages: read`. This is the default for orgs/repos created after Feb 2023.

Which one applies *cannot be determined from the codebase* — it lives in Settings, or via the API: `gh api repos/{owner}/{repo} --jq .default_workflow_permissions` (returns `"read"` or `"write"`).

## Zero references ≠ zero usage

A critical mental model: `GITHUB_TOKEN` is **auto-injected into every job** whether or not anything references it. `secrets.GITHUB_TOKEN` and `github.token` are just two access syntaxes for the same per-job, auto-expiring token. Actions consume it implicitly — `actions/checkout`'s `token:` input defaults to it. So `tests.yml` almost certainly *does* use the token (at minimum for checkout), despite `find_github_token_references_everywhere` returning 0 matches.

## What adding a `permissions:` block would change

This is the key mechanic to internalize:

- **Replace, not merge.** When a `permissions:` block exists, it *replaces* the inherited default — every scope not named drops to `none`. Adding `contents: read` to `tests.yml` would silently zero out `packages`, `pages`, `issues`, etc.
- **It can narrow or expand.** It can restrict a permissive repo down to read-only, or request `contents: write` on a restricted-default repo (fork PRs are the exception — those always get read-only).
- **Special scopes are explicit-only in practice.** `id-token: write` (OIDC federation to cloud providers) must be requested via a `permissions:` key — never rely on defaults for it.
- `permissions: {}` grants zero scopes; `read-all`/`write-all` are shortcuts.

## Why this matters for `tests.yml` right now

The current setup means the workflow's token privileges are governed by settings that (a) live outside the repo, (b) can change with no code review, and (c) differ between forks/clones/orgs — a "default drift" risk. Any third-party actions in `tests.yml` (unknown from these observations) inherit the token at whatever the default grants. GitHub's security-hardening guidance recommends pinning least-privilege scopes in the YAML, e.g.:

```yaml
permissions:
  contents: read
```

## What the observations cannot tell us

1. **The contents of `.github/workflows/tests.yml`** — its `on:` triggers, jobs, and action steps. We can't determine the *minimum* scopes it actually needs (checkout-only CI needs just `contents: read`; publishing artifacts would need more).
2. **The actual org/repo default** — must be checked in Settings or the API.
3. **Whether org policy forbids repo-level overrides** of the default.
4. **Whether `.github/actions/` composite actions exist** — only `.github/workflows` was listed; composite actions can also carry their own expectations about the token.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read the `on:` triggers, jobs, and steps to determine the minimum scopes the `GITHUB_TOKEN` actually needs (e.g., `actions/checkout` requires only `contents: read`).
- [general] `github-token-precedence-chain` — How org default → repo setting → workflow `permissions:` → job `permissions:` resolve, and why a block replaces rather than merges with inherited defaults.
- [general] `default-workflow-permissions-setting` — Verify this repo's actual default via Settings → Actions → General or `gh api repos/{owner}/{repo} --jq .default_workflow_permissions`, since the codebase cannot reveal it.
- [diff] `.github/workflows/tests.yml` — A proposed least-privilege change: add a workflow-level `permissions: contents: read` block to pin token scopes in code instead of settings.
- [file] `.claude/skills/reasons/SKILL.md` — The only entry under `.claude/skills`; confirm whether it documents any CI/token conventions (the docs search found zero `permissions` mentions).

## Beliefs

- `tests-yml-has-no-permissions-key` — `.github/workflows/tests.yml` contains no workflow-level or job-level `permissions:` block (pattern `permissions` matched 0 lines in `.github/workflows/`).
- `tests-yml-token-maps-to-defaults` — The `GITHUB_TOKEN` in `tests.yml` receives exactly the org/repo default scopes, because no in-file key overrides them.
- `repo-has-no-explicit-token-references` — Zero files reference `GITHUB_TOKEN` or `github.token`, so any token consumption happens implicitly through default action inputs (e.g., `actions/checkout`'s `token` parameter).
- `single-workflow-contains-all-token-surface` — `.github/workflows/tests.yml` is the repo's only workflow file, making it the entire `GITHUB_TOKEN` usage and attack surface.
- `permissions-key-replaces-default-scopes` — Adding any `permissions:` block to `tests.yml` would replace the inherited defaults, dropping every unnamed scope (e.g., `packages`, `pages`, `pull-requests`) to `none`.
