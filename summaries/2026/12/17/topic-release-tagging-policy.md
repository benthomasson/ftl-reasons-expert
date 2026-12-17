---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Determine whether this repo tags every PyPI release, only some releases, or uses changelog headings independently of tags.

## Explanation

The observations do **not** contain enough information to definitively classify tagging behavior as “every PyPI release,” “only some releases,” or “changelog headings only,” because there is no `git tag` listing or PyPI release history in the data.

However, the available repo evidence points to **changelog headings being maintained independently of tags/releases**:

- The only GitHub Actions workflow is `.github/workflows/tests.yml`. There is no publish/release workflow in `.github/workflows`.
- A grep for release/publish/tagging terms such as `pypi`, `twine`, `publish`, `release`, `tag_name`, `tags:`, `gh-action-pypi-publish`, `workflow_dispatch`, and `push` returned **0 matches** in workflows.
- The package version is declared statically in `pyproject.toml:7` as `version = "0.59.0"`.
- The CLI `--version` implementation at `reasons/cli.py:3395` reads installed package metadata via `_pkg_version('ftl-reasons')`; it does not derive from a git tag.
- `CHANGELOG.md` uses Keep a Changelog-style headings. Its newest heading is `## [0.18.0] - 2026-04-25` at `CHANGELOG.md:7`, while the current package version is `0.59.0` in `pyproject.toml:7`. The changelog also contains gaps in the observed version sequence.

So the strongest supported conclusion is: **this repo appears to use changelog headings independently of tags/releases, and there is no evidence of an automated process that tags every PyPI release or verifies tag-to-release correspondence.** To know whether git tags actually exist for every PyPI release, we would need the missing git tag history and PyPI release history.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Confirm the only workflow is test-only and contains no publish/tag/release steps.
- [file] `pyproject.toml` — Inspect the static version declaration at line 7 and confirm there is no dynamic version configuration.
- [file] `CHANGELOG.md` — Compare the changelog headings against actual package versions and identify missing version entries.
- [function] `reasons/cli.py:_pkg_version` — See how `--version` resolves installed package metadata rather than repo tags.
- [general] `git-tags-vs-pypi-history` — Retrieve `git tag` output and PyPI release history to definitively determine every-vs-some release tagging.

## Beliefs

- `release-automation-is-absent` — The repo has only `.github/workflows/tests.yml`, and grep for publish/release/tag workflow terms returned zero matches.
- `version-is-static-in-pyproject` — `pyproject.toml` line 7 sets `version = "0.59.0"`, with no dynamic versioning configuration visible in the observations.
- `changelog-headings-do-not-match-package-version` — `CHANGELOG.md:7` tops out at `0.18.0`, while `pyproject.toml:7` declares `0.59.0`.
- `cli-version-reads-package-metadata` — `reasons/cli.py:3395` implements `--version` using `_pkg_version('ftl-reasons')`, not a git tag lookup.
- `tag-status-cannot-be-proven-from-observations` — No git tag listing or PyPI release history is present, so exact every-vs-some tagging behavior cannot be confirmed from the observations alone.
