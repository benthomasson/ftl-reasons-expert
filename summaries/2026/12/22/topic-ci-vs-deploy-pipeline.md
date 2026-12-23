---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Determine whether this repo has any deployment/publish pipeline at all; the observed workflow searches found no deploy, publish, container, or image matches.

# Does This Repo Have a Deploy/Publish Pipeline?

**Short answer: No.** Everything in the evidence points to test-only CI (at best) and fully manual releases. The only "publishing" anywhere in the codebase is a *runtime application feature* — pushing belief networks to HuggingFace — which shares data artifacts, not the software itself. One evidence-quality caveat below is worth taking seriously before you treat this as settled.

## The Evidence, Point by Point

### 1. One workflow file, named for tests

`.github/workflows/` contains exactly one entry: `tests.yml`. No `deploy.yml`, no `release.yml`, no `publish.yml`, no container or image workflows. For a package already at version `0.59.0`, that alone is telling.

### 2. The structural scan anomaly — the weakest link in the evidence

The `workflow_steps_and_actions` search for `uses:|runs-on:|jobs:|name:` returned **zero matches**. Every syntactically valid GitHub Actions workflow *must* contain `jobs:` and `runs-on:` (or `uses:` for composite actions). Zero hits means one of two things:

- `tests.yml` is empty or a placeholder, **or**
- the search never actually read the file (a scoping or tooling issue — note that *both* regex sweeps returned exactly zero while the directory listing succeeded, which is suspicious).

So strictly speaking, we haven't confirmed that even **tests** run in CI. What we've confirmed is that no *second* workflow exists. Read `tests.yml` directly before asserting "CI runs tests but nothing deploys."

### 3. The keyword sweep is empty, but not airtight

The broad search for `deploy|docker|container|registry|twine|pypi|kubectl|helm|release|upload` found nothing. If that sweep was repo-wide, it rules out the usual suspects: no Docker builds, no k8s/Helm deploys, no `twine upload` to PyPI, no release jobs.

One caveat: these keywords would **not** catch a minimal `Dockerfile` (`FROM python:3.12-slim` matches none of them) or a k8s manifest's `image:` field. Combined with the single-workflow listing, though, the conclusion holds: nothing here builds containers or deploys services.

### 4. The package is buildable, but nothing ships it

`pyproject.toml` is a complete, standard setuptools config:

- Build backend `setuptools.build_meta` (lines 1–3)
- `name = "ftl-reasons"`, `version = "0.59.0"` (lines 6–7)
- Console scripts `reasons` and `reasons-mcp` (lines 26–28)
- Declared packages `reasons`, `reasons_lib` (line 31)

So `python -m build` + `twine upload` would work fine — it's just never automated. And `version = "0.59.0"` sitting as a static literal at line 7, with no bump/tag automation anywhere, means versions are managed by hand.

### 5. CONTRIBUTING.md documents no release process

All 45 lines cover setup, running tests, PR etiquette, bug reporting, and code of conduct. There is no tagging, versioning, or publishing section. Projects with release pipelines almost always document them for maintainers; this one doesn't.

### 6. The one "publish" in the codebase is an app feature, not a pipeline

`reasons/hf.py` opens with `"""Download and publish belief networks on HuggingFace."""` (line 1). This is almost certainly the source of any "publish" intuition about this repo — but it's **runtime functionality**: users push `network.json` artifacts to HF repos under the default org `EEM-Hub` (line 11, overridable via `REASONS_HF_ORG`). Two notable details:

- It does **not** use the `huggingface_hub` SDK — searches for `HfApi|push_to_hub|upload_file|create_repo|huggingface_hub` returned zero matches. It hand-rolls HTTP with `urllib.request` (see `download_network` around line 60, which builds a `Request` with Bearer auth).
- We've only seen lines 1–80 of 167. The actual upload/publish function presumably lives in the unread remainder, so its exact mechanism is unverified.

### 7. Everything else is noise for this question

`.claude/skills/reasons/SKILL.md` is an agent skill definition — not a pipeline artifact.

## Bottom Line

No deploy/publish pipeline exists as far as the evidence reaches. The repo's "shipping" story is: (a) an *unverified* test workflow, (b) a pip-installable package that would have to be released entirely by hand, and (c) a runtime HuggingFace-publishing feature that distributes data artifacts, not code.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read it directly to resolve the zero-match anomaly: does CI actually run the test suite, or is this file an empty placeholder?
- [file] `reasons/hf.py` — Lines 81–167 are unread and presumably contain the publish/upload implementation — the repo's only "publishing" behavior.
- [function] `reasons/hf.py:resolve_repo_id` — Determines where published artifacts land (default org `EEM-Hub`, overridable via `REASONS_HF_ORG`); central to the data-sharing model.
- [general] `release-process` — Check git tag history, CHANGELOG, and PyPI presence to confirm version 0.59.0 was reached via manual edits and the package has no automated distribution channel.
- [general] `root-file-inventory` — List the repo root to rule out Dockerfile/docker-compose/Makefile targets the keyword sweep could miss (a minimal Dockerfile matches none of the searched terms).

## Beliefs

- `repo-lacks-deploy-pipeline` — `.github/workflows/` contains only `tests.yml`, and searches for deploy/docker/registry/twine/pypi/kubectl/helm/release/upload keywords return zero matches.
- `tests-workflow-unverified` — No `jobs:`, `runs-on:`, `uses:`, or `name:` token was found in the workflows directory, so the existence of any running CI job — including tests — is unconfirmed.
- `hf-publishing-is-runtime-data-sharing` — The only publish functionality in the repo is `reasons/hf.py` pushing belief-network JSON artifacts to HuggingFace at runtime, not a software release mechanism.
- `hf-module-avoids-huggingface-hub-sdk` — `reasons/hf.py` implements HuggingFace access with raw `urllib.request` and contains no `huggingface_hub`, `HfApi`, `push_to_hub`, `upload_file`, or `create_repo` usage.
- `version-bump-requires-manual-edit` — Version 0.59.0 is a static literal at `pyproject.toml` line 7 with no automation to bump or tag it, and CONTRIBUTING.md documents no release procedure.
