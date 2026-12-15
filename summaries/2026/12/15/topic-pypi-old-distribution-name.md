---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Determine whether pre-0.3 releases were published as `rms`, `ftl-rms`, or another project name.

## Summary

The pre-0.3 project name was **`rms`**, not `ftl-rms`.

The strongest evidence is in `CHANGELOG.md`:

- `CHANGELOG.md:106` starts the `0.3.0` entry.
- `CHANGELOG.md:109` says:  
  `Renamed from rms to reasons (CLI, library, package) ...`
- `CHANGELOG.md:110` says:  
  `Published to PyPI as ftl-reasons`
- `CHANGELOG.md:112-115` shows that `0.2.0` added “PyPI packaging with readme and license”, meaning PyPI publishing predates `0.3.0`.

So the changelog documents `rms` as the historical CLI/library/package name before the `0.3.0` rename, and `ftl-reasons` as the PyPI distribution name used from `0.3.0` onward.

The current code is consistent with the post-rename state:

- `pyproject.toml:6` declares `name = "ftl-reasons"`.
- `pyproject.toml:31` declares packages `["reasons", "reasons_lib"]`.
- `README.md` install instructions use `pip install ftl-reasons`.

There is **no evidence for `ftl-rms`**: `search_for_ftl_rms_mentions` reports `total_count: 0`. The only `\brms\b` references are the historical rename note and related notes in `CHANGELOG.md:109` and `CLAUDE.md:98`.

Caveat: this repository snapshot does not include old `pyproject.toml` files, PyPI metadata, git tags, or a release workflow. `inspect_publishing_workflows` shows only `.github/workflows/tests.yml`. So the exact literal PyPI distributor slug for `0.1.0`/`0.2.0` cannot be independently proven from this snapshot alone. However, based on the changelog, the documented pre-0.3 name is `rms`, and `ftl-rms` is unsupported.

## Topics to Explore

- [file] `CHANGELOG.md` — Read lines 106-140 to see the full `0.1.0` through `0.3.0` history and rename context.
- [general] `pypi-distribution-history` — Query PyPI JSON/API for `ftl-reasons`, `rms`, and `ftl-rms` to verify actual published distribution names and versions.
- [diff] `0.3.0-rename` — Inspect the git tag/commit for `0.3.0` to see the exact package, CLI, and library rename changes.
- [repo] `historical-release-workflows` — Check git history for deleted or old publishing workflows that may record the PyPI project name.
- [file] `pyproject.toml` — Compare current distribution metadata at lines 6 and 31 with any historical versions of the file.

## Beliefs

- `pre-0-3-project-name-is-rms` — `CHANGELOG.md:109` records a `0.3.0` rename from `rms` to `reasons` for the CLI, library, and package.
- `0-3-0-publishes-to-pypi-as-ftl-reasons` — `CHANGELOG.md:110` states that `0.3.0` was published to PyPI as `ftl-reasons`.
- `pypi-packaging-predates-0-3-0` — `CHANGELOG.md:115` says PyPI packaging with readme and license was added in `0.2.0`.
- `ftl-rms-is-not-referenced` — Repository search reports zero matches for `ftl-rms`.
- `current-distribution-name-is-ftl-reasons` — `pyproject.toml:6` declares the current project name as `ftl-reasons`.
