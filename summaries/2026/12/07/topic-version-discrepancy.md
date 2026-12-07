---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: `pyproject.toml` says 0.58.0 while `CHANGELOG.md` stops at 0.18.0; recent release notes may hold a removal notice

# `pyproject.toml` vs `CHANGELOG.md` version mismatch

## First: the premise needs a correction

The task states `pyproject.toml` says **0.58.0**. The actual file says **0.59.0**:

- `pyproject.toml`, line 7 → `version = "0.59.0"`

A repo-wide search for the literal string `0.58.0` (`find_version_mentions_058`) returned **zero matches** in any file. So there is no 0.58.0 anywhere in the tree — the version to explain is **0.59.0**, and the gap to the changelog is even wider than the prompt implies.

## What the observations actually establish

### The release version
`pyproject.toml` (35 lines total) declares:
- `name = "ftl-reasons"` (line 6)
- `version = "0.59.0"` (line 7)
- `requires-python = ">=3.10"` (line 10)
- console scripts `reasons` → `reasons.cli:main` and `reasons-mcp` → `reasons.mcp_server:main` (lines 28–29)

### The changelog
`CHANGELOG.md` (140 lines) is a Keep-a-Changelog-style file (`CHANGELOG.md:5` cites keepachangelog.com/en/1.1.0/). Its newest heading is:

- `CHANGELOG.md:7` → `## [0.18.0] - 2026-04-25`

That is the only place in the codebase where `0.18.0` appears (`find_version_mentions_018.total_count == 1`).

### The size of the gap
Walking the headings, the changelog covers: `0.18.0`, `0.17.0`, `0.16.0`, `0.15.0`, `0.14.0`, `0.13.0`, `0.12.0`, `0.10.0`, `0.7.0`, `0.6.0`, `0.5.0`, `0.4.0`, `0.3.0`, `0.2.0`, `0.1.0`.

Two things follow:

1. **~40 releases are undocumented** between the last changelog entry (0.18.0) and the shipped version (0.59.0).
2. **The changelog is already internally inconsistent**, even below 0.18.0: there is no `## [0.11.0]`, `## [0.9.0]`, or `## [0.8.0]` heading — those versions are only mentioned in passing inside the 0.10.0 entry ("`--exhaust` flag on `derive`: repeat until saturation (0.9.0)", "Topic filter, budget, and random sampling on `derive` (0.8.0)"). So the file was never a complete record.

## On the "removal notice" hypothesis

The premise asks whether recent release notes carry a removal notice. **The observations cannot support that, and lean against it:**

- `find_removal_or_deprecation_notes` (pattern `remov|deprecat|drop|breaking`) returned **3 matches, none of them in `CHANGELOG.md`**:
  - `.claude/skills/reasons/SKILL.md:109` — about `reasons assert` not clearing an SL justification's `_retracted` flag
  - `.claude/skills/reasons/SKILL.md:162` — about `compact` priority ordering, "nogoods never dropped"
  - `CODE_OF_CONDUCT.md:46` — boilerplate about leaders removing content
- `find_release_notes_references` (pattern `release notes|releases|changelog`) returned exactly **one** match: the Keep-a-Changelog format link at `CHANGELOG.md:5`. There is no `RELEASE_NOTES.md`, no `docs/releases/`, no `.github/releases/` surfaced.

So the "removal notice" is **not present in any observed file**. The most likely explanation is that the notices for 0.19.0–0.59.0 live outside the repository — GitHub Releases, PyPI release descriptions, or an automated changelog (e.g. release-please / semantic-release) — and that `CHANGELOG.md` is a hand-maintained file that was abandoned after 0.18.0 while the version in `pyproject.toml` kept being bumped manually.

## What would settle it (missing observations)

The observation set is insufficient for the removal question specifically. It lacks:

- **Git tags** — `git tag --list 'v*'` or similar would show whether 0.19–0.59 were ever released and where.
- **Git history of `CHANGELOG.md`** — whether entries were deleted (a removal notice that *was* there and got dropped) or simply never added.
- **The actual release-notes host** — GitHub Releases API/`gh release list`, or PyPI's `description` field for `ftl-reasons`, which is what `pip install ftl-reasons` surfaces to users.
- **Any version bump automation** — a `bumpversion`/`release-please` config, `.github/workflows/release.yml`, or a Makefile target; none appear in `pyproject.toml`'s build-system or optional-dependencies sections.

## Practical implication for a colleague

If you are deciding "did command/API X get removed between 0.18 and 0.59?", you cannot answer it from this repo. The two artifacts disagree by 41 minor versions, the changelog is demonstrably non-exhaustive (0.8/0.9/0.11 are missing), and no removal/deprecation language appears in the tracked changelog at all. Treat `pyproject.toml:7` as the source of truth for *what version this is*, and treat `CHANGELOG.md:7` as stale as of 0.18.0.

One cross-check worth noting: `README.md` still describes the 0.18-era surface — no `access_tags`, no `--visible-to`, no `trace-access-tags`, no `sync-agent`, no `add-justification`, no `deduplicate` from the 0.17.0/0.13.0/0.12.0 entries, and no `derive`/`import-agent` commands from 0.7.0 either. It advertises "2,149 tests", which is inconsistent with a project that has since grown to 0.59.0. So README, CHANGELOG, and `pyproject.toml` are three artifacts at three different points in time.

## Topics to Explore

- [file] `CHANGELOG.md` — Line 7 establishes 0.18.0 as the newest recorded release; check whether the git history shows later entries were deleted or never written, which distinguishes "abandoned changelog" from "removed changelog"
- [general] `git-tags-vs-changelog` — `git tag --list` compared against the headings in `CHANGELOG.md` will show exactly which versions between 0.19.0 and 0.59.0 were actually released, and whether release notes exist per tag
- [general] `github-releases-and-pypi-description` — The 0.19–0.59 release notes almost certainly live on GitHub Releases or in the PyPI description for `ftl-reasons`; that is where any removal/deprecation notice for this version range would be
- [file] `pyproject.toml` — Lines 14–26 declare optional extras (`pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`) that appear to be post-0.18 additions; diffing extras against the changelog hints at which releases went undocumented
- [general] `release-automation` — There is no release-please/bumpversion/semantic-release config visible in `pyproject.toml`; determining whether version bumps and changelog entries are manual or automated explains the drift

## Beliefs

- `pyproject-version-is-0-59-0` — `pyproject.toml` line 7 declares `version = "0.59.0"`; the string `0.58.0` appears nowhere in the repository.
- `changelog-latest-entry-is-0-18-0` — The topmost heading in `CHANGELOG.md` is line 7, `## [0.18.0] - 2026-04-25`, and it is the only occurrence of `0.18.0` in the codebase.
- `changelog-contains-no-removal-notice` — A `remov|deprecat|drop|breaking` search returns zero matches inside `CHANGELOG.md`; the only hits are `.claude/skills/reasons/SKILL.md:109`, `.claude/skills/reasons/SKILL.md:162`, and `CODE_OF_CONDUCT.md:46`.
- `changelog-has-missing-release-headings` — Versions 0.11.0, 0.9.0, and 0.8.0 have no `## [x]` heading; 0.8.0 and 0.9.0 are referenced only inside the 0.10.0 bullet list, so the file is incomplete before the 0.18→0.59 gap begins.
- `changelog-is-a-keep-a-changelog-format-file` — `CHANGELOG.md:5` cites `keepachangelog.com/en/1.1.0/`, making it the only changelog/release-notes artifact detected anywhere in the tree.
- `reasons-cli-maps-to-reasons-cli-main` — `pyproject.toml` lines 28–29 map the `reasons` and `reasons-mcp` console scripts to `reasons.cli:main` and `reasons.mcp_server:main` respectively.
