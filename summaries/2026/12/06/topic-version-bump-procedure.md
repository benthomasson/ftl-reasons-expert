---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: `CLAUDE.md` and `README.md` document commands and tests but not how versions are bumped or changelog entries added; worth capturing as a written process.

# Versioning & changelog process: the undocumented step

## What the docs currently cover

| File | Covers | Does **not** cover |
|---|---|---|
| `CLAUDE.md` | Concepts (`## Key Concepts`, ~L7–19), project layout (`## Project Structure`, ~L21–50), 27 CLI commands (`## Commands`, ~L52–81), test invocation (`## Running Tests`, ~L83–89), design rationale (`## Design Decisions`, ~L91–98) | No "Release", "Version" or "Changelog" heading anywhere in the 99 lines |
| `README.md` (200 lines) | Install (`pip install ftl-reasons`, `uv tool install ftl-reasons`, `uvx ftl-reasons`), a long `## Usage` walkthrough, a `## Commands` reference table, `## Tests`, `## References` (Doyle 1979) | Nothing on how `0.18.0` became `0.59.0`, who cuts a release, or how a CHANGELOG entry is written |
| `CONTRIBUTING.md` (45 lines) | venv setup, `pytest`, a 4-step "Submitting changes" list, bug reporting, CoC | The natural home for a "Releasing" section is absent — the PR checklist stops at "make sure the full test suite passes" |

So the pattern is consistent: **all three docs describe the development loop (write code → write tests → open PR) and stop exactly at the boundary where a PR becomes a published artifact.**

## Why this is worth capturing now — the drift is already visible

Three concrete signals from the observations:

1. **`pyproject.toml:7` declares `version = "0.59.0"`**, but the newest entry in `CHANGELOG.md:7` is `## [0.18.0] - 2026-04-25`. That's ~41 minor versions with no changelog heading. Either the CHANGELOG was deliberately frozen at 0.18.0, or entries are being added only sporadically.
2. **The changelog itself shows retro-fitting.** `CHANGELOG.md` jumps `0.10.0` → `0.12.0` (no `0.11.0` heading), and the `0.10.0` entry contains the parentheticals `(0.9.0)` and `(0.8.0)` — earlier versions folded into a later entry instead of being recorded at release time. That's the classic symptom of "we'll write the changelog before we tag" not being a written rule.
3. **Test counts disagree between docs**: `CLAUDE.md:89` says `211 tests covering all features.`; `README.md`'s `## Tests` section says `2,149 tests ...`. Both can't be current, which means at least one doc is edited by hand per release and the other isn't — again, no checklist.

Also note the mechanism matters: the version is a **static string in `pyproject.toml`** (setuptools backend, no `dynamic = ["version"]`, no `bump-my-version`/`towncrier`/`setuptools-scm` in `[project.optional-dependencies]`). And `.github/workflows/` contains exactly one file, `tests.yml` — there is no publish-on-tag workflow. So a release today is an entirely manual sequence that exists only in someone's head (or in shell history).

## What the written process should say

A short `## Releasing` section (in `CONTRIBUTING.md`, or a new `docs/RELEASING.md` linked from `CLAUDE.md` and `README.md`) that answers:

```bash
# 1. Land everything for the release on main; CI green (tests.yml)
# 2. Add the CHANGELOG entry FIRST, under a new heading:
## [0.60.0] - YYYY-MM-DD
### Added / Changed / Fixed
#    - Keep-a-Changelog 1.1.0 categories, per CHANGELOG.md:5
#    - reference issue/PR numbers the way existing entries do (#38, PR #42)

# 3. Bump the single source of truth
#    pyproject.toml:7  version = "0.60.0"
#    (and reasons/__init__.py __version__ if it exists — not verified, see below)

# 4. Update the test count blurb in CLAUDE.md:89 and README.md Tests section
# 5. Commit: "release: v0.60.0"
# 6. Tag and publish
git tag -a v0.60.0 -m "v0.60.0"
uv build && uv publish        # PyPI distribution name: ftl-reasons
git push origin main --tags
```

Decision points that need an owner's answer before this can be written: is the version bumped **once per release** or **per PR**? Is the CHANGELOG entry written by the PR author or the releaser? Does a release require a GitHub Release object as well as a PyPI upload?

## What the observations don't tell us

- Whether `reasons/__init__.py` exposes a `__version__` constant that must be bumped in lockstep with `pyproject.toml:7` (CLAUDE.md's structure tree at ~L24–34 lists `__init__.py` but the file wasn't read).
- Whether tags follow `v0.59.0` or `0.59.0`, and whether PyPI uploads are manual or via a token stored in the repo settings.
- Why `search_release_process_references` returned `total_count: 0` when both `version` and `[0.18.0]` should have matched — that search was likely scoped to a narrow path. Treat the "0 matches" as an artifact, not as evidence that no version strings exist in the repo.

## Topics to Explore

- [file] `CHANGELOG.md` — Read top-to-bottom; the `0.10.0 → 0.12.0` gap and folded `(0.8.0)`/`(0.9.0)` notes are the best evidence of what the missing process should prevent.
- [file] `CONTRIBUTING.md` — The "Submitting changes" list (~L22–27) is where a `## Releasing` section belongs; it currently ends at "open a pull request".
- [file] `.github/workflows/tests.yml` — Confirm there's no publish/tag-triggered job, which is what makes the release step fully manual.
- [file] `reasons/__init__.py` — Check whether a `__version__` string duplicates `pyproject.toml:7` and therefore needs a second bump per release.
- [general] `version-bump-granularity` — Decide and document whether versions increment per PR or per release; every other ambiguity in the process follows from this one.

## Beliefs

- `changelog-lags-pyproject-version` — `CHANGELOG.md`'s newest heading is `[0.18.0]` while `pyproject.toml` line 7 declares `version = "0.59.0"`.
- `version-is-static-in-pyproject` — The package version is a hardcoded string in `[project]`, not derived dynamically from git tags or SCM metadata.
- `changelog-follows-keep-a-changelog` — `CHANGELOG.md` line 5 declares adherence to Keep a Changelog 1.1.0 and uses `Added`/`Changed`/`Fixed` subsections.
- `publishing-requires-pyproject-bump` — Producing a new `ftl-reasons` release depends on editing `pyproject.toml:7`, since no release tooling is declared in `[project.optional-dependencies]`.
- `ci-contains-tests-workflow-only` — `.github/workflows/` contains exactly one file, `tests.yml`, so CI validates tests but does not publish artifacts.
