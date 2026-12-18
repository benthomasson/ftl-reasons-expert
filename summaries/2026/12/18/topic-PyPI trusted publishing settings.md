---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Inspect `ftl-reasons` on PyPI for pending or active trusted publishers linked to GitHub or another CI provider.

Based on the supplied observations, **you cannot determine whether `ftl-reasons` has pending or active PyPI trusted publishers linked to GitHub or another CI provider**. Trusted-publisher registration is PyPI-side state, not repository state. The codebase only gives indirect clues.

### What the repository shows

- `pyproject.toml` declares the package name/version in its `[project]` table: `name = "ftl-reasons"` and `version = "0.59.0"`. That identifies the PyPI project name, but not publisher configuration.
- The only GitHub workflow present is `.github/workflows/tests.yml`; `list_github_workflows` returns no other workflow files.
- `search_publishing_config` returned `total_count: 0` for PyPI/trusted-publisher/`id-token`/`gh-action-pypi-publish`/publish/attestation terms.
- `search_workflow_publish_steps` also returned `total_count: 0` for PyPI/trusted/publisher/`id-token`/publish/environment terms in workflows.
- `search_ci_provider_config` returned `total_count: 0` for GitHub Actions/GitLab/CircleCI/Azure Pipelines/OIDC/OpenID references.
- `.git/config:7` shows the local remote as `git@github.com:benthomasson/ftl-reasons.git`. That is repository clone metadata, not PyPI trusted-publisher configuration.
- `pyproject.toml` has no `[project.urls]` section, and `search_repository_urls` returned `total_count: 0`.

### What this means

The current repository contains **no visible PyPI publish workflow and no obvious trusted-publishing configuration**. That does **not** prove PyPI has no active or pending trusted publisher. PyPI can have a trusted publisher entry for `benthomasson/ftl-reasons` even if the current branch no longer contains the publishing workflow, or if the workflow was renamed/removed, or if publishing was configured separately on PyPI.

Also, pending publishers are generally only visible in PyPI’s authenticated management UI / API context. Public package metadata can confirm releases and files, but it does not reliably expose the trusted-publisher configuration list.

### What is missing

To answer the actual PyPI question, you need:

- Access to PyPI **Manage project → Publishing** for `ftl-reasons` to list active/pending trusted publishers, including GitHub owner/repo, workflow filename, and environment.
- Release-file provenance/attestations, if any, to infer whether a given release came from GitHub Actions OIDC or another CI provider.
- The contents/history of `.github/workflows/tests.yml` and any removed/renamed publishing workflow at release time.
- Confirmation of PyPI project ownership/maintainer access, since pending trusted publishers are not public repository artifacts.

So the repo evidence says: **“no current in-repo publish workflow or trusted-publisher keywords found.”** PyPI-side trusted-publisher state remains unverified.

## Topics to Explore

- [general] `pypi-manage-publishing` — Check PyPI’s Manage project → Publishing page for active/pending trusted publishers, repo owner/name, workflow, and environment.
- [file] `.github/workflows/tests.yml` — Verify whether the only workflow has OIDC/publish permissions or environment gates that could support trusted publishing.
- [general] `pypi-release-attestations` — Inspect release provenance/attestations to infer whether `ftl-reasons` releases were published from GitHub Actions or another CI provider.
- [repo] `benthomasson/ftl-reasons` — Confirm the GitHub repository identity that any PyPI trusted publisher would be linked to.
- [file] `pyproject.toml` — Confirm package metadata; note that it declares no `[project.urls]`, so PyPI repository links may be absent.

## Beliefs

- `ftl-reasons-package-name-is-declared` — `pyproject.toml` declares the package as `ftl-reasons` with version `0.59.0` in the `[project]` table.
- `only-tests-workflow-is-present` — The repository contains only `.github/workflows/tests.yml` under `.github/workflows`.
- `publishing-keywords-are-absent` — Searches for PyPI/trusted-publisher/publish keywords in publishing config and workflow steps both return `total_count: 0`.
- `git-remote-points-to-github-benthomasson` — `.git/config:7` identifies the remote as `github.com:benthomasson/ftl-reasons.git`.
- `project-urls-are-absent` — `pyproject.toml` contains no `[project.urls]` section, and the repository-url search returns zero matches.
