---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Determine whether maintainers publish manually with `twine`/API tokens or through an external CI system.

Based on the checked-in files, the defensible conclusion is: **the repository does not visibly define a PyPI publishing process.** There is no evidence of either `twine`/`PYPI_API_TOKEN`-based publishing or a checked-in external CI release workflow. If maintainers publish `ftl-reasons` to PyPI, it happens outside the automation visible in this codebase.

### What the observations show

- The only checked-in GitHub Actions workflow file is `.github/workflows/tests.yml`. There is no separate release/publish workflow under `.github/workflows`.
- The publishing-term search found no `twine`, `PYPI_API_TOKEN`, `pypi-publish`, or `pypi` references. The matches for `publish` are unrelated to PyPI:
  - `.git/hooks/pre-rebase.sample` matches are sample Git hook text.
  - `reasons/hf.py:1` describes HuggingFace publishing.
  - `reasons/pubsub.py:1,70` implements in-process publish/subscribe events.
  - `reasons/api.py:2410` defines `publish_hf(...)`, and `reasons/cli.py:1020` defines `cmd_publish(...)`; both concern publishing EEMs to HuggingFace, not Python package uploads.
  - `tests/test_hf_default_org.py:151-184` tests HuggingFace publishing behavior.
- `pyproject.toml:1-3` declares `setuptools.build_meta` as the build backend, and `pyproject.toml:6` declares `version = "0.59.0"`, but there is no `twine`, PyPI token, upload, or publish configuration.
- `CONTRIBUTING.md` documents setup, tests, PR submission, and bug reporting, but contains no release or PyPI publishing instructions.
- `README.md:20` says `pip install ftl-reasons`, which suggests users are expected to install from a package index, likely PyPI, but it does not reveal how releases are uploaded.
- The release-workflow term search returned no matches for `release|upload|build|dist|token|secret`, further supporting that no release automation is checked in.

### Conclusion

The observations are **insufficient to distinguish manual `twine`/API-token publishing from an external CI system**. They do establish that:

1. No PyPI publishing automation is visible in the repository.
2. The only observed GitHub Actions workflow is `tests.yml`.
3. The `publish`-related code in the repository is for HuggingFace/EEM publishing, not PyPI package publishing.

So the most accurate statement is: **publishing is not driven by a visible checked-in CI workflow; it is either manual or handled by an external system not represented in these observations.**

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Confirm whether this workflow contains any release or deploy steps despite its test-oriented name.
- [file] `pyproject.toml` — Inspect packaging metadata and build configuration for release tooling, versioning, or publish-related configuration.
- [general] `release-process-documentation` — Look for missing release docs, changelogs, tag conventions, or maintainer notes that describe how PyPI releases are made.
- [general] `ci-secrets-and-environments` — Check GitHub Actions environments, repository secrets, or external CI settings outside the checked-in repository.
- [general] `pypi-release-history` — Inspect PyPI upload metadata/timestamps to infer whether releases are manual or CI-generated.

## Beliefs

- `github-actions-has-no-pypi-publish-terms` — The only observed GitHub Actions workflow is `.github/workflows/tests.yml`, and no PyPI/twine/publish matches were returned from workflow files.
- `publish-search-results-are-huggingface-not-pypi` — The `publish` and token references in `reasons/api.py:2410`, `reasons/cli.py:1020`, and `tests/test_hf_default_org.py` concern HuggingFace EEM publishing, not Python package uploads.
- `pyproject-declares-setuptools-build-not-publishing` — `pyproject.toml` declares `setuptools.build_meta` and `version = "0.59.0"` but contains no `twine`, PyPI token, or upload configuration.
- `contributing-omits-release-process` — `CONTRIBUTING.md` documents setup, tests, PRs, and bug reports but contains no release or PyPI publishing instructions.
- `publishing-method-undetermined` — The observed files do not prove whether `ftl-reasons` is uploaded manually with `twine`/API tokens or by an unreferenced external CI system.
