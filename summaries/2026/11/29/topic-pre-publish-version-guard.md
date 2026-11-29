---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Consider adding a local/CI script that parses `pyproject.toml` and asserts `## [<version>]` is the first changelog version heading before publishing.

## What the consideration is asking for

The proposal is: add a check (runnable **locally** and in **CI**) that reads the package version out of `pyproject.toml` and verifies that the **topmost** version heading in `CHANGELOG.md` matches that version. If not, fail loudly before a release is published.

The goal is to make "the changelog top entry is the version being shipped" a *mechanically enforced invariant* rather than a convention that people forget.

## Why this matters in this repo

The observations show that the invariant is **already violated today**, which is exactly why an automatic check would help:

- `pyproject.toml:6` declares `version = "0.58.0"`.
- `CHANGELOG.md:6` (the first `## [...]` heading in the file) is `## [0.18.0] - 2026-04-25`.
- The changelog's descending sequence is `0.18.0, 0.17.0, 0.16.0, 0.15.0, 0.14.0, 0.13.0, 0.12.0, 0.10.0, 0.7.0, …` — note the skip from 0.12.0 to 0.10.0 (0.11.0 is missing in the visible slice).

So `0.58.0 ≠ 0.18.0`. A script that parses both and asserts equality would fail *right now*, surfacing the drift while it's still cheap to fix.

Two more related signals:

- `.github/workflows` contains **only** `tests.yml`. A search for `publish|release|twine|upload|pypi|build` in workflow logic returned **0 matches**, so there is no existing release pipeline to attach this check to — meaning the "before publishing" hook must be created too (either a new `release.yml` or a pre-publish step in `tests.yml`).
- A search for `CHANGELOG|changelog` across the repo returned **0 matches** — nothing currently parses or validates the changelog. So this is greenfield.

`CLAUDE.md` documents lots of design decisions but has no "release process" section; `README.md` only tells users how to `pip install ftl-reasons`. Nothing currently codifies "update the changelog and bump the version together."

## What the script needs to do

Roughly three steps, and the file layout is already friendly to each:

1. **Read `project.version` from `pyproject.toml`.** The relevant key is at line 6 under `[project]` (lines 4–11). Because `requires-python = ">=3.10"` (line 10), you cannot blindly import `tomllib` (stdlib 3.11+) in every environment — either guard with `try: import tomllib except ImportError: import tomli`, or add `tomli` to the `[project.optional-dependencies] test = [...]` list (currently `["pytest", "pytest-cov", "pyyaml"]`, line 13).

2. **Find the first version heading in `CHANGELOG.md`.** The format used in this file is `## [<version>] - <date>` (e.g. `CHANGELOG.md:6` `## [0.18.0] - 2026-04-25`, and the format note at lines 4–5 points at Keep a Changelog 1.1.0). A regex such as `^\s*##\s+\[([^\]]+)\]` scanned top-down, taking the first match, will return `0.18.0` today. Skip a leading `[Unreleased]` section if you decide to allow one.

3. **Compare and exit nonzero on mismatch** with a message that names both versions and the offending line numbers. Prefer `packaging.version.Version(...)` normalization so `0.58.0` and `0.58.0rc1` don't compare weirdly, and so future suffix bumps (`0.59.0.dev0`) don't silently pass.

## Where to wire it in

- **Local:** a small script, e.g. `scripts/check_changelog_version.py`, with `if __name__ == "__main__": sys.exit(main())`. Call it from a `Makefile` target, a `pre-commit` hook, or directly: `python scripts/check_changelog_version.py`.
- **CI:** add a step to `.github/workflows/tests.yml` (the only existing workflow) so the check runs on every push/PR, not just at release time. That way drift is caught early rather than at the moment of `twine upload`.
- **Pre-publish (when a release workflow is added):** the same step, ordered *before* `python -m build` and `twine upload`. Because no publish workflow exists yet (0 matches for `publish|release|twine|upload`), this new step should be designed as a standalone command that both `tests.yml` and any future `release.yml` can invoke.

## Edge cases worth handling

- **`## [Unreleased]`** — Keep a Changelog permits an unreleased section that would be the *first* heading before a release. Decide explicitly whether the check ignores it (recommended during dev) or requires it to be resolved at release time.
- **Pre-release / dev markers** — `0.58.0rc1`, `0.58.0.dev0`. Normalize with `packaging.version` and compare, rather than string equality.
- **Leading whitespace / BOM** — the file already starts with a blank line (`CHANGELOG.md:1` is empty), so the parser must scan past blank lines and prose (lines 2–4) until it hits a `## [` heading.
- **Dated headings** — strip the ` - YYYY-MM-DD` suffix before comparing versions.
- **The existing 0.18.0 vs 0.58.0 gap** — running the check against the current tree *will* fail. Fix the changelog (or backfill) so the script can be adopted cleanly; otherwise the very first CI run will be red.

## Verification

- Unit test the parser against small fixtures: matching versions, mismatched versions, missing heading, `[Unreleased]` present, pre-release suffix.
- Add an integration assertion that `scripts/check_changelog_version.py` exits 0 on the repo's current (corrected) `pyproject.toml` + `CHANGELOG.md`.
- Wire that same command into `tests.yml` so the invariant is enforced continuously.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The only existing CI workflow; the changelog check should be added here (or mirrored into a new release workflow).
- [file] `pyproject.toml` — Where `project.version` (line 6) lives and where `tomli` would be added under `[project.optional-dependencies].test` (line 13) for Python 3.10 support.
- [file] `CHANGELOG.md` — The target of parsing; first heading is currently `## [0.18.0]` (line 6) which does not match `0.58.0`.
- [general] `release-automation` — No `publish|release|twine|upload|build` workflow exists; a full release pipeline is a prerequisite for "before publishing" enforcement.
- [general] `version-bump-procedure` — `CLAUDE.md` and `README.md` document commands and tests but not how versions are bumped or changelog entries added; worth capturing as a written process.

## Beliefs

- `pyproject-version-is-0-58-0` — `pyproject.toml:6` declares `version = "0.58.0"` under `[project]`.
- `changelog-first-heading-is-0-18-0` — The first `## [...]` heading in `CHANGELOG.md` (line 6) is `## [0.18.0] - 2026-04-25`, which does not match `pyproject.toml`.
- `no-changelog-checker-exists` — A repo-wide search for `CHANGELOG|changelog` returned 0 matches; nothing currently parses or validates the changelog file.
- `no-release-workflow-exists` — `.github/workflows` contains only `tests.yml`, and a search for `publish|release|twine|upload|pypi|build` in workflow logic found 0 matches.
- `python-3-10-support-requires-tomli` — `requires-python = ">=3.10"` (`pyproject.toml:10`) means the stdlib `tomllib` (3.11+) is not universally available; a `tomli` fallback is needed to parse `pyproject.toml` on 3.10.
- `changelog-uses-keep-a-changelog-format` — `CHANGELOG.md:4–5` declares the file follows Keep a Changelog 1.1.0, so the parser must also account for a possible `## [Unreleased]` heading.
