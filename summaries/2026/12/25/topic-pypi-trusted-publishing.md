---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Check whether the PyPI project `ftl-reasons` is configured for OIDC trusted publishing from a specific GitHub environment, since that would explain uploads with no twine in the repo

# Is `ftl-reasons` Configured for OIDC Trusted Publishing?

**Short answer: No — not from this repository.** The repo-side prerequisites for PyPI trusted publishing (a publish workflow with `id-token: write` permission, a GitHub `environment:` pin, and a publisher step like `pypa/gh-action-pypi-publish`) are all absent. Whatever uploads `ftl-reasons` to PyPI, it does not happen from this repo snapshot — via OIDC *or* via tokens.

## What the hypothesis would require in-repo

PyPI trusted publishing binds four things **on the PyPI side**: GitHub owner, repository, workflow filename, and (recommended) an environment name. For that binding to ever fire, the repository must contain a workflow that:

1. Declares `permissions: id-token: write` so GitHub can mint the OIDC token PyPI exchanges,
2. Declares `environment: <name>` matching the environment registered on PyPI (the "specific GitHub environment" in the question),
3. Runs a token-consuming publisher — canonically the `pypa/gh-action-pypi-publish` action.

## What the observations actually show

| Requirement | Expected repo signal | Result |
|---|---|---|
| Publishing workflow exists | e.g. `.github/workflows/release.yml` | Only `.github/workflows/tests.yml` exists (1 entry in the workflows dir) |
| Publisher step | `pypi-publish` | **0 matches** repo-wide |
| OIDC permission | `id-token` / `permissions:` | **0 matches** for `id-token`, `OIDC`, `trusted.?publish` |
| Environment pin | `environment:` in a job | **0 matches** in any workflow |
| Fallback: token-based CI | `PYPI_API_TOKEN`, `twine` | **0 matches** for both |

The lone workflow, `tests.yml`, declares neither `permissions:` nor `environment:` — meaning it runs with the default read-only `GITHUB_TOKEN` permissions and couldn't mint an OIDC token even if it wanted to. Every grep came back empty, so both major CI publishing paths (OIDC **and** API-token) are ruled out. Note its contents were never actually read — only inferred from the empty searches.

`pyproject.toml` corroborates the "nothing publish-related here" picture:

- **Lines 1–3**: plain setuptools backend (`setuptools.build_meta`) — no hatchling/flit/pdm whose CLI bundles a `publish` command, and no `setuptools_scm` for automated versioning.
- **Lines 6–7**: `name = "ftl-reasons"`, `version = "0.59.0"` — the version is a static literal, so every release requires hand-editing this line; an automated publish pipeline would typically live alongside.
- **Lines 14–24**: all extras are runtime concerns (`test`, `pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`) — no `dev`/`release` extra containing `build` or `twine`.
- **Lines 26–28**: console scripts `reasons` and `reasons-mcp` — package identity only.

## So how do uploads happen?

Two important corrections to the premise:

1. **"No twine in the repo" is the *normal* state**, not a mystery. Twine is typically run from a maintainer's laptop or a CI step; neither leaves traces in version control. Manual `python -m build && twine upload` (or `uv publish` / `hatch publish`) with credentials in `~/.pypirc` explains everything and matches the manually-bumped version at `pyproject.toml:7`.
2. **Even if a trusted publisher is registered on PyPI pointing at this repo**, an upload would fail: PyPI validates the OIDC claim against the registered workflow path and its contents, and `tests.yml` has no `id-token: write` and no publish step. So recent successful uploads did not originate from this repo via OIDC.

Remaining possibilities: publishing from a **different repository** (trusted publishers are scoped per owner/repo/workflow), from a **deleted workflow** (only explains *past* uploads), or from a **maintainer's machine**. The authoritative answer lives on pypi.org under the project's "Publishing" settings — which is precisely what this checkout cannot show.

## What's missing from the observations

- Contents of `.github/workflows/tests.yml` — inferred from negative greps, never read.
- PyPI-side publisher settings for `ftl-reasons` (maintainer-only view).
- Git history: a deleted `release.yml` would be invisible in a checkout but present in `git log --all`.
- Remote-only state: GitHub Settings → Environments and the Actions run history.
- Whether the checked-out ref is the default branch.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The repo's only workflow; its contents were inferred from empty greps, never read — confirm it's a pure test runner and check its triggers.
- [general] `pypi-trusted-publisher-settings` — The authoritative answer lives at pypi.org/project/ftl-reasons → "Publishing" (maintainer-only view), where any (owner, repo, workflow, environment) binding would be registered.
- [diff] `.github/workflows/` — History search (`git log --all --diff-filter=D -- .github/workflows/`) would reveal a release workflow deleted after past uploads; compare git tags against PyPI release timestamps.
- [general] `github-environments-and-run-history` — The remote repo's Settings → Environments and Actions run log are invisible in a checkout; an existing `pypi`/`release` environment or prior publish runs would locate the real publisher.
- [general] `release-versioning-process` — With `version = "0.59.0"` hardcoded at `pyproject.toml:7` and no SCM plugin, every release needs a manual edit; finding who bumps it and how will identify the actual upload path.

## Beliefs

- `oidc-publishing-unavailable-in-repo` — No file in the repository grants `id-token: write`, declares an `environment:`, or invokes `pypa/gh-action-pypi-publish`, so this repo cannot perform PyPI trusted publishing in its current state.
- `tests-yml-is-sole-workflow` — `.github/workflows/tests.yml` is the only GitHub Actions workflow in the repository and contains no `permissions:` block, so it runs with default `GITHUB_TOKEN` permissions only.
- `repo-contains-no-publish-credential-references` — The codebase has zero occurrences of `twine`, `OIDC`, `trusted publishing`, `PYPI_API_TOKEN`, or `pypi-publish`, ruling out both token-based and OIDC-based publishing from this repo.
- `ftl-reasons-version-is-statically-declared` — The `ftl-reasons` version 0.59.0 is a hardcoded literal at `pyproject.toml:7` with no dynamic versioning plugin, so each release requires a manual edit to that line.
- `trusted-publisher-bindings-are-repo-external` — PyPI trusted-publisher registrations are stored in pypi.org project settings, not the repository, so repo contents alone can neither confirm nor deny that a publisher for `ftl-reasons` exists.
