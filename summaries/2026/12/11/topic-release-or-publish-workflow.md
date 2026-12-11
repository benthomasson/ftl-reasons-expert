---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: No other workflow files exist here, but external release automation could still upload artifacts.

## What the observations confirm

The repo contains exactly one workflow file. The `.github/workflows/` listing returns `total_entries: 1`, and the only entry is `tests.yml`. That is the entire in-repo automation surface visible to us.

That single workflow is a **test runner**, not a release pipeline. Grepping `tests.yml` (and the directory) for `publish|upload|release|twine|PyPI|artifact` returns `total_count: 0`. The CHANGELOG corroborates this: the only workflow-related entry visible is line 60 of `CHANGELOG.md` ("GitHub Actions CI workflow for running tests on push and PR (#8)"), which describes CI-on-push, not publishing.

`pyproject.toml` declares the packaging identity but not the release mechanism:

- Line 1–3: `[build-system]` with `setuptools>=68.0` and `build-backend = "setuptools.build_meta"` — enough to *build* a wheel/sdist.
- Line 6: `name = "ftl-reasons"` — the distribution name a publisher would upload.
- Line 7: `version = "0.59.0"` — the version a publisher would tag.

The `grep_release_publish` hits (`pyproject.toml:1`, `pyproject.toml:3`) are just the build-backend strings matching the word "build" — not evidence of any publish step.

## Why external automation is still plausible

The claim "external release automation could still upload artifacts" is an inference, built from three facts:

1. **Releases have demonstrably happened.** `CHANGELOG.md:110` says "- Published to PyPI as `ftl-reasons`", and line 115 says "- PyPI packaging with readme and license". So a package named `ftl-reasons` exists on PyPI.
2. **No in-repo code does it.** The only workflow (`tests.yml`) has zero publish/upload/twine/PyPI references, and `CONTRIBUTING.md` describes only local workflows (`git clone`, `pytest`, PR against `main`) with no release instructions.
3. **The package metadata is release-ready.** `pyproject.toml` sets name/version/build-backend, so any external system (manual `twine upload` from a laptop, PyPI Trusted Publishing/OIDC from a different GitHub org, an external CI, a GitHub Release action, or a webhook) has everything it needs to produce and upload artifacts.

In other words: the absence of a `publish.yml` in this repo *rules out one specific mechanism* (in-repo GitHub Actions publishing) but rules in nothing else. The `CHANGELOG` proves an upload path exists; the workflow listing proves it lives somewhere else.

## What the observations can't settle

- **The contents of `tests.yml`.** We know it contains no publish keywords, but we can't see whether it calls reusable workflows or external actions that could indirectly publish.
- **GitHub repository settings.** PyPI Trusted Publishing, GitHub Environments, and repository secrets are not visible from file listings — a release could be triggered by a Release event, tag push, or `workflow_dispatch` from outside.
- **The release tooling person.** Whether releases are manual (`twine`, `flit`, `hatch publish`) or delegated to another repo/CI is unobservable here.
- **A version discrepancy worth checking.** `pyproject.toml:7` says `version = "0.59.0"` but the newest CHANGELOG entry visible (`CHANGELOG.md:6`) is `## [0.18.0] - 2026-04-25`. Either the changelog fell ~41 minor versions behind, or releases are being cut without a documented trail — which would itself be evidence of an external (undocumented) release process.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Confirm the only workflow is purely test-oriented and calls no reusable/composite actions that could publish on the side
- [general] `pypi-trusted-publishing` — Check whether the PyPI project `ftl-reasons` is configured for OIDC trusted publishing from a specific GitHub environment, since that would explain uploads with no twine in the repo
- [general] `github-release-workflow` — Look at repository Releases/tags and GitHub Environments to see if tag-push or `release: published` events trigger an external uploader
- [file] `CHANGELOG.md` — Inspect lines 60–140 to see whether later versions (0.19 through 0.59) document any release tooling or are simply missing entries
- [general] `version-bump-process` — Trace how `pyproject.toml:7` went from 0.18.0 (last documented) to 0.59.0 and whether that bump is manual, scripted, or performed by external automation

## Beliefs

- `only-one-github-workflow-exists` — The repository contains exactly one file under `.github/workflows/`, namely `tests.yml`.
- `tests-workflow-omits-release-steps` — A grep of the workflows directory for `publish|upload|release|twine|PyPI|artifact` returns zero matches, so `tests.yml` contains no release logic.
- `pyproject-provides-build-config` — `pyproject.toml` lines 1–3 declare `[build-system]` with `setuptools.build_meta`, enabling sdist/wheel builds without specifying a publisher.
- `changelog-records-pypi-publish` — `CHANGELOG.md` lines 110 and 115 record prior publication of the package as `ftl-reasons` to PyPI, so a release path exists outside this repo.
- `pyproject-version-ahead-of-changelog` — `pyproject.toml:7` reports version `0.59.0` while the top visible `CHANGELOG.md` entry (line 6) is `0.18.0`, indicating undocumented or externally-driven version bumps.
