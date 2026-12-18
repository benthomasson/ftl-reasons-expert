---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: What a minimal Twine/PyPI workflow needs: tag trigger, `python -m build`, `twine check`, `twine upload`, and attestation steps.

# What a Minimal Twine/PyPI Workflow Needs

## What the observations show

Right now the repo **does not contain a publish workflow**. Two observations confirm this:

- `.github/workflows` contains exactly one file: `.github/workflows/tests.yml` (see `list_workflow_files`).
- The search for `twine|python -m build|id-token|attestations|pypi|upload` returned **0 matches** across the repo (`find_publish_or_attestation_logic.total_count == 0`).
- The search for `on:|tags:|push:|workflow_dispatch|release` also returned **0 matches** (`find_workflow_triggers.total_count == 0`) — likely the scan scope didn't include the workflow YAML, but either way, no tag-based release trigger is currently documented anywhere.

The only signal that publishing has happened is historical, in `CHANGELOG.md`:
- Line 110: `- Published to PyPI as ftl-reasons`
- Line 115: `- PyPI packaging with readme and license`

So the "workflow" you're being asked about is one that **doesn't yet exist** — the explanation below is what it *must* contain.

## Metadata that already supports publishing

`pyproject.toml` provides everything `python -m build` needs:

- **Build backend** (start of file, line 1–3): `requires = ["setuptools>=68.0"]`, `build-backend = "setuptools.build_meta"`. This is fully compatible with `python -m build` producing an sdist and a wheel.
- **Static project identity** — `name = "ftl-reasons"`, `version = "0.59.0"`, `requires-python = ">=3.10"`, `license = "MIT"`, `readme = "README.md"`.
- **Entry points** — `reasons` and `reasons-mcp` scripts declared under `[project.scripts]`.
- **Optional dependency groups** (`test`, `pg`, `cluster`, `mcp`, `api`, `llm`) — nothing here blocks publishing.

Two consequences for the workflow:

1. Because `version` is **static** (not `dynamic = ["version"]`), the git tag you push (e.g. `v0.59.0`) must **match** `[project].version`; otherwise the workflow will build 0.59.0 and the tag will be a lie. `twine` will happily upload the wrong version.
2. Because there's already a publish history, the new workflow must be **idempotent-compatible** with PyPI — re-uploading `0.59.0` will be rejected unless `--skip-existing` or a version bump occurs.

## What a minimal workflow file must contain

Assume you create `.github/workflows/publish.yml`. The minimal steps are:

### 1. Tag trigger

```yaml
on:
  push:
    tags:
      - "v*"
```

A `release: types: [published]` trigger is an equivalent alternative; `workflow_dispatch` is often added for dry runs. No `on:` trigger currently exists in any workflow file (the `find_workflow_triggers` search returned zero), so this is a net-new addition.

### 2. Permissions block

For trusted publishing / attestations, the job needs OIDC:

```yaml
permissions:
  contents: read
  id-token: write          # PyPI Trusted Publishing + PEP 740 attestations
  attestations: write      # only if using actions/attest-build-provenance explicitly
```

The `find_publish_or_attestation_logic` search explicitly looked for `id-token` and found **zero** matches, so this block is currently absent everywhere.

### 3. `python -m build`

```yaml
- uses: actions/setup-python@v5
  with:
    python-version: "3.11"
- run: python -m build
```

This reads the `[build-system]` table in `pyproject.toml` (setuptools ≥ 68, backend `setuptools.build_meta`) and emits `dist/ftl_reasons-0.59.0.tar.gz` and `dist/ftl_reasons-0.59.0-py3-none-any.whl`. Because `packages = ["reasons", "reasons_lib"]` is set under `[tool.setuptools]`, both packages are included automatically.

### 4. `twine check`

```yaml
- run: twine check dist/*
```

Validates that `README.md` (declared as `readme = "README.md"`) renders as valid long-description and that core metadata is well-formed. This is the step that catches "Metadata is invalid" 400s from PyPI before the upload attempt.

### 5. `twine upload` (or the official PyPI action)

Two idiomatic options:

**Option A — Trusted Publishing (recommended):**

```yaml
- uses: pypa/gh-action-pypi-publish@release/v1
```

Uses the OIDC `id-token: write` token to authenticate against PyPI without a stored API token. It also **generates PEP 740 attestations automatically** when the PyPI project is configured as a Trusted Publisher.

**Option B — Classic `twine upload`:**

```yaml
- run: twine upload --skip-existing dist/*
  env:
    TWINE_USERNAME: __token__
    TWINE_PASSWORD: ${{ secrets.PYPI_API_TOKEN }}
```

Option B works but does **not** produce attestations unless you separately add `twine upload --attestations dist/*` with Sigstore bundles pre-generated. For a *minimal* workflow, Option A subsumes the attestation step.

### 6. Attestation step

If not using Option A, add GitHub build provenance explicitly:

```yaml
- uses: actions/attest-build-provenance@v2
  with:
    subject-path: dist/*
```

This produces a Sigstore bundle signed by GitHub's OIDC identity, which can be uploaded to PyPI via `twine upload --attestations dist/*` (twine ≥ 6.1) or verified with `gh attestation verify`. Again, none of this exists today — the `attestations|id-token` search returned zero matches.

## Minimal end-to-end checklist

| Step | Required for minimal workflow | Present in repo? |
|---|---|---|
| Tag trigger (`v*` or `release`) | ✅ | ❌ (no triggers found) |
| `id-token: write` permission | ✅ for trusted publishing/attestation | ❌ (0 matches) |
| `python -m build` | ✅ | ❌ |
| `twine check dist/*` | ✅ | ❌ |
| Upload (twine or `pypa/gh-action-pypi-publish`) | ✅ | ❌ |
| PEP 740 attestation | ✅ (auto via Option A) | ❌ |
| Static version matches tag | ⚠️ Required | `pyproject.toml` sets `0.59.0` |

## What the observations *don't* tell us

- The actual contents and triggers of `.github/workflows/tests.yml` are missing — only the filename is known, and `find_workflow_triggers` returned zero matches (either the scan didn't read YAML, or the file genuinely has no `on:` block, which is impossible for a valid workflow — so we should treat this as a scan gap, not a factual "no trigger exists").
- Whether the PyPI project `ftl-reasons` is already configured for Trusted Publishing (only historical changelog entries indicate prior uploads).
- Whether a `PYPI_API_TOKEN` secret exists in the repo.
- Whether `CHANGELOG.md` is driven from tags or updated manually.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The only existing workflow; confirms current CI trigger and Python setup conventions to mirror in the publish job.
- [file] `pyproject.toml` — Static version `0.59.0`, `setuptools.build_meta` backend, and `packages = ["reasons", "reasons_lib"]` all directly constrain what `python -m build` will produce.
- [file] `CHANGELOG.md` — Lines 110 and 115 are the only evidence of prior PyPI publishing as `ftl-reasons`; use to audit whether `0.59.0` is already live.
- [general] `trusted-publishing-setup` — Configure the `ftl-reasons` PyPI project with a GitHub Trusted Publisher so `id-token: write` works without an API token.
- [general] `pep-740-attestations` — How `pypa/gh-action-pypi-publish` auto-generates Sigstore attestations vs. the explicit `actions/attest-build-provenance` path.

## Beliefs

- `publish-workflow-is-missing` — `.github/workflows` contains only `tests.yml`; no workflow file matches `twine`, `python -m build`, `pypi`, `upload`, `id-token`, or `attestations`.
- `build-uses-setuptools-backend` — `pyproject.toml` declares `requires = ["setuptools>=68.0"]` and `build-backend = "setuptools.build_meta"`, making it directly consumable by `python -m build`.
- `version-is-static-not-dynamic` — `pyproject.toml` hard-codes `version = "0.59.0"` under `[project]`, so any release tag must match that string.
- `pypi-package-name-is-ftl-reasons` — `CHANGELOG.md:110` records that the package was previously published to PyPI as `ftl-reasons`.
- `attestation-permissions-absent` — No file in the repo currently references `id-token` or `attestations`, so OIDC-based trusted publishing is not yet wired up.
