---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Check PyPI project settings for trusted publishers or automation tied to an external CI system.

## Summary

The repository evidence does **not** show a PyPI trusted-publisher or CI publishing setup. The only GitHub Actions workflow is `.github/workflows/tests.yml`, and a targeted grep of `.github/workflows` for `PyPI`, `pypi`, `trusted`, `publisher`, `twine`, `OIDC`, `id-token`, or `publish` returned **0 matches**.

The project metadata in `pyproject.toml` declares the PyPI package identity and build backend:

- `[project] name = "ftl-reasons"`
- `version = "0.59.0"`
- `requires = ["setuptools>=68.0"]`
- `build-backend = "setuptools.build_meta"`

However, `pyproject.toml` contains **no** trusted-publishing, OIDC, twine, or release automation configuration. The only PyPI-related evidence in the repo is historical: `CHANGELOG.md` lines 110 and 115 mention:

- `Published to PyPI as ftl-reasons`
- `PyPI packaging with readme and license`

Those changelog lines prove that the package has some PyPI publication history, but they do **not** show how publishing is performed.

The many `publish` references found by the broad grep are mostly unrelated to PyPI:

- `reasons/cli.py:1020` defines `cmd_publish`
- `reasons/cli.py:3670` defines a CLI `publish` parser
- `reasons/cli.py:4206` maps `"publish"` to `cmd_publish`
- `reasons/api.py:2410` defines `publish_hf`
- `reasons/pubsub.py:70` defines an in-process event `publish`

These are for HuggingFace exports and internal pub/sub events, not PyPI release automation.

## What This Means

From the codebase alone, there is **no evidence of PyPI trusted publishing configured through GitHub Actions OIDC**. The repository also does not show a `twine` upload step, an `id-token: write` permission, or a release workflow.

To actually check the PyPI project settings, you would need to inspect the PyPI project page for `ftl-reasons` directly, under its publishing settings, and look for:

- Pending or active trusted publishers
- Linked GitHub owner/repository/workflow/environment
- Whether releases are published from a CI provider
- Whether the project uses API tokens/manual uploads instead

The codebase observations are insufficient to determine whether PyPI itself has a trusted publisher configured. The missing information is the PyPI project’s authenticated publishing settings, the content of `.github/workflows/tests.yml`, repository owner/name, GitHub environments/secrets, and any external CI configuration outside this repository.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Confirm the only GitHub Actions workflow has no release or publishing steps beyond what the grep found.
- [file] `pyproject.toml` — Review build metadata and confirm there is no publishing tool configuration.
- [general] `PyPI trusted publishing settings` — Inspect `ftl-reasons` on PyPI for pending or active trusted publishers linked to GitHub or another CI provider.
- [general] `GitHub Actions OIDC release workflow` — Check whether another branch, repository, or external workflow uses `id-token: write` and PyPI OIDC publishing.
- [general] `release process` — Determine whether maintainers publish manually with `twine`/API tokens or through an external CI system.

## Beliefs

- `only-github-workflow-is-tests` — The repository contains exactly one GitHub Actions workflow at `.github/workflows/tests.yml`.
- `workflows-lack-pypi-publish-tokens` — A grep over `.github/workflows` for PyPI/publish/trusted/OIDC/twine/id-token returned no matches.
- `pyproject-declares-ftl-reasons-0-59-0` — `pyproject.toml` declares project `ftl-reasons` version `0.59.0` with a setuptools build backend.
- `changelog-records-pypi-publication` — `CHANGELOG.md` lines 110 and 115 record PyPI publication/packaging for `ftl-reasons`.
- `publish-code-references-are-huggingface` — `reasons/cli.py:cmd_publish` and `reasons/api.py:publish_hf` publish HuggingFace EEMs, not PyPI packages.
