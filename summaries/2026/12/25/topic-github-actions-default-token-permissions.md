---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Determine the repository or organization default `GITHUB_TOKEN` permissions, because the workflow currently has no explicit `permissions:` declaration.

# Determining the Effective `GITHUB_TOKEN` Permissions for `tests.yml`

## The short answer

The repo has exactly one workflow — `.github/workflows/tests.yml` (the `.github` directory listing shows just two entries: `workflows/` and `tests.yml`). The grep for `permissions` across YAML returned **0 matches**, meaning there is no `permissions:` key at either the workflow level or the job level.

GitHub resolves `GITHUB_TOKEN` scopes by precedence:

1. `permissions:` at the **job** level (most specific wins)
2. `permissions:` at the **workflow** level
3. The **repository default**, set in *Settings → Actions → General → "Workflow permissions"* — which itself may be set, and locked, by **organization policy**

With no declaration anywhere, this workflow falls all the way through to tier 3. That setting lives on GitHub's servers, not in the repo — which is exactly why the task says *determine* rather than *read*. **The effective permissions cannot be established from the codebase at all.**

## What the observations actually establish — and a critical caveat

The supporting greps are all zero-match:

- `grep_github_token_usage_in_workflows` (`GITHUB_TOKEN|github-token|secrets\.`) → 0 matches: no explicit token reference.
- `grep_workflow_steps_that_write_to_github` (`git push|git commit|gh release|upload-artifact|download-artifact|deploy-pages|pypi|twine`) → 0 matches: no obvious write consumers.
- `grep_docs_for_token_permission_guidance` → 0 matches, and `CLAUDE.md` (99 lines) covers TMS concepts, CLI commands, and the test entrypoint — nothing on CI permissions. No project convention pins the default.

**However, the file was never actually read.** The `dump_full_workflow_file_contents` query with pattern `.*` returned **0 matches** — `.*` matches every line of any non-empty file, so a zero-match result means the content read *failed* (missing path parameter, glob misinterpretation, etc.), not that the file is empty. That makes all the zero-match content greps unverifiable: they can't distinguish "no match" from "nothing was searched." The only fully trustworthy observation is the directory listing. **What's missing: the actual contents of `.github/workflows/tests.yml`**, including any line-level references.

## A subtlety the greps hide

"Zero references to `GITHUB_TOKEN`" does *not* mean "the token is unused." `actions/checkout`'s `token` input defaults to the job's `GITHUB_TOKEN`, so merely checking out the repo consumes it and requires at least `contents: read`. That gives you one *empirical* determination: since the workflow runs, the effective default includes `contents: read`.

Also note `upload-artifact` (one of the grep patterns) doesn't consume `GITHUB_TOKEN` scopes — artifact upload uses the runtime token. The operations that genuinely need write scopes are pushes/commits, releases, deployments, and PR comments/statuses — none of which appear here, consistent with a test-only workflow.

## How to determine the default for real

The authoritative sources are all outside the repo:

```bash
# repository-level
gh api repos/{owner}/{repo}/actions/permissions
# → { "default_workflow_permissions": "read" | "write", "can_approve_pull_request_reviews": ... }

# organization-level (policy may override/lock the repo setting)
gh api orgs/{org}/actions/permissions
```

Or in the UI: *Settings → Actions → General → Workflow permissions* (the two options are "Read repository contents and packages" vs. "Read and write"). Don't assume — GitHub's default for *new* repos is read-only, but older orgs can still default to read/write.

## Recommendation

From `CLAUDE.md`'s "Running Tests" section, the test entrypoint is `uv run --extra test pytest tests/ -v` (211 tests under `tests/`), so `tests.yml` presumably wraps exactly that. A pure test workflow needs only `contents: read` — for checkout. Regardless of what the default turns out to be, pin it:

```yaml
# .github/workflows/tests.yml
permissions:
  contents: read
```

Why bother when the default is probably already read-only:

1. **Immunity from settings drift** — an org admin flipping the default to read/write would silently upgrade this workflow's token.
2. **Blast-radius reduction** — the project installs dependencies via `uv` at CI time; a compromised dependency could otherwise exfiltrate a read/write token and push commits or tags.
3. **Documentation of intent** — a future maintainer adding a release job must consciously widen the scopes. (Note the repo default is a *default, not a ceiling* — a later `permissions: contents: write` block would still work on a read-default repo.)

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The file's contents were never successfully captured (the `.*` dump returned 0 matches); read it directly to confirm the runner, steps, and whether `actions/checkout` is the only token consumer.
- [general] `actions-permissions-api` — Query `gh api repos/{owner}/{repo}/actions/permissions` and the org-level equivalent to read `default_workflow_permissions`, the authoritative answer to the default-token-permissions question.
- [general] `token-permission-precedence` — How job-level `permissions:` beats workflow-level beats the repo/org default, and why the setting is a default rather than a cap on what a workflow may request.
- [diff] `.github/workflows/tests.yml` — Proposed change: add a top-level `permissions: contents: read` block to pin least privilege independent of the ambient default.
- [file] `CLAUDE.md` — The 99-line conventions doc defines the test entrypoint (`uv run --extra test pytest tests/ -v`) that tests.yml mirrors; it's the source of truth for the minimal permission set the CI requires.

## Beliefs

- `tests-yml-has-no-permissions-declaration` — `.github/workflows/tests.yml` contains no `permissions:` key at workflow or job level, so its `GITHUB_TOKEN` scopes fall through to the repository/organization default setting.
- `single-workflow-in-repository` — `.github/workflows/tests.yml` is the only GitHub Actions workflow in the repository; the `.github` directory lists exactly two entries (`workflows/` and `tests.yml`).
- `missing-permissions-block-causes-default-scope` — Without a `permissions:` declaration, the job's `GITHUB_TOKEN` receives exactly the repo default workflow permissions, which organization policy may set or lock.
- `checkout-is-implicit-token-consumer` — `actions/checkout` uses the `GITHUB_TOKEN` by default via its `token` input, so a successful workflow run implies the effective default includes `contents: read` even though no `GITHUB_TOKEN` string appears in the YAML.
- `workflow-content-observation-failed` — The `.*` pattern dump of the workflow returned 0 matches, which is impossible for a non-empty file, so `tests.yml`'s contents remain unobserved and the zero-match content greps are not proof of absence.
