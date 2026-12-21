---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: The 0.19–0.59 release notes almost certainly live on GitHub Releases or in the PyPI description for `ftl-reasons`; that is where any removal/deprecation notice for this version range would be

## The claim holds — with one refinement about what PyPI actually gives you

**Bottom line:** the repository contains *zero* release notes for 0.19.0–0.59.0 and no mechanism that could have produced them. If those notes exist anywhere, it's GitHub Releases (prose) and PyPI (the authoritative version timeline). And there's a real chance no prose notes exist at all — in which case `git log` and PyPI upload timestamps are the fallback.

### 1. The gap is exact and verifiable

- `pyproject.toml:7` declares `version = "0.59.0"` — and it's the single source of version truth (nothing dynamic elsewhere).
- `CHANGELOG.md:7` is the newest entry — `## [0.18.0] - 2026-04-25` — in a 140-line file that runs down to `## [0.1.0]` at line 126.

Everything from 0.19.0 through 0.59.0 — 41 version numbers — has no changelog entry. And the changelog is the *only* release-notes artifact in the repo:

- A grep for `[Rr]elease` returned **0 matches** — no `RELEASE.md`, no release-process documentation.
- `.github/workflows/` contains exactly one file, `tests.yml`. No publish workflow, no release automation.

Releases are therefore **manual acts** (git tag + GitHub Release, manual `twine upload` to PyPI), and manual releases put their notes *outside* the repo — on the tag's GitHub Release page or in the PyPI upload. Nothing writes them back into `CHANGELOG.md`.

### 2. The changelog can't be treated as authoritative even where it does exist

Even during its maintained era, `CHANGELOG.md` has holes:

- The `## [0.10.0]` entry (line 72) folds 0.9.0 and 0.8.0 in as parentheticals (lines 76–77: "`--exhaust` flag … (0.9.0)", "Topic filter, budget, and random sampling … (0.8.0)").
- 0.11.0 is skipped entirely between `## [0.12.0]` (line 67) and `## [0.10.0]` (line 72).

So "absent from CHANGELOG.md" does **not** mean "never released" — and by extension does not mean "nothing was deprecated." Line 3's promise ("All notable changes … will be documented in this file") simply stopped being kept after 2026-04-25.

### 3. Both external surfaces demonstrably exist

- **GitHub:** `.git/config:7` — `url = git@github.com:benthomasson/ftl-reasons.git`. GitHub Releases is the default home for tag-attached prose notes.
- **PyPI:** `CHANGELOG.md:110` (0.3.0 entry) — "Published to PyPI as `ftl-reasons`," matching `name = "ftl-reasons"` at `pyproject.toml:6`.

**The refinement:** "the PyPI description" is not per-version. PyPI renders `readme = "README.md"` (`pyproject.toml:9`) as a single project-level description. What PyPI gives you per-version is the **release history** — which versions were uploaded, and when. That makes PyPI the ground truth for *which* of the 41 version numbers actually shipped (recall the 0.11.0-style gaps), while GitHub Releases is where any prose — including a "removed in 0.3x" notice — would live. One PyPI trick for this range: each release's sdist packages the README *as of that release*, so downloading e.g. the 0.30.0 sdist shows you the description users saw at that version.

### 4. No deprecation notice can be hiding in the repo

The grep for `deprecat` returned **0 matches**. Combined with the changelog gap, there is no in-repo location a removal/deprecation notice for 0.19–0.59 could be. The candidates are GitHub Release bodies, commit/PR titles, PyPI — or nowhere.

### 5. The undocumented range is most of the project's life

This is why finding those notes matters. `pyproject.toml` carries features that appear in *no* changelog entry, so they must have landed in 0.19–0.59:

- `reasons-mcp = "reasons.mcp_server:main"` (`pyproject.toml:28`) plus the `mcp` extra (line 19) — an entire MCP server, never changelogged.
- `pg` (line 16), `cluster` (line 18), and `api`/`vertex`/`langfuse`/`openai`/`llm` (lines 20–24) — Postgres persistence, embedding-based clustering, multi-provider LLM support.
- `.git/FETCH_HEAD` branch names like `add-contradictions-command` and `258-hive-proposal-lifecycle` — and note the issue-number jump: the changelog's highest reference is #38/PR #42 (`CHANGELOG.md:10`), while branches reference #258. (Some FETCH_HEAD branches are already-documented features, e.g. `feat/sync-agent` = 0.17.0, so branch names alone are only suggestive; the issue-number gap is the reliable signal.)

Roughly 200 issues' worth of work shipped after 0.18.0 (which itself claimed "63 tests covering 27 commands," `CHANGELOG.md:18`). With that much surface change, removals/renames almost certainly happened — and their notices are external.

### What the observations cannot confirm

The claim is a strong *inference*, not a verified fact:

1. **No `git tag -l` output.** GitHub Releases require tags; version bumps without tags would mean no Releases exist to find.
2. **No `git log`.** Commit messages in the range may be the only written record of removals.
3. **The `deprecat` grep is likely case-sensitive** — the lowercase pattern would miss `Deprecation`/`Deprecated` with a capital D, and code-level `DeprecationWarning`s in `reasons/` and `reasons_lib/` weren't searched at all.
4. **README.md was never read.** Since it *is* the PyPI description, it could carry a newer feature list or migration notes from the undocumented era.

## Topics to Explore

- [general] `github-releases-page` — `github.com/benthomasson/ftl-reasons/releases` is the primary candidate for per-version prose notes and any removal/deprecation notices in 0.19.0–0.59.0; even tag-only releases confirm the release cadence.
- [general] `pypi-release-history` — The PyPI JSON API (`pypi.org/pypi/ftl-reasons/json`) enumerates every uploaded version with timestamps, establishing which of the 41 missing version numbers actually shipped (the changelog already skips 0.11.0, so gaps are expected).
- [diff] `v0.18.0..HEAD` — Commit messages since the last changelog'd release may be the only in-repo record of renames, removals, and deprecations if GitHub Releases are empty; confirm tags exist first with `git tag -l`.
- [function] `reasons/cli.py:main` — The subcommand registry at HEAD versus the ~27 commands the 0.18.0 entry claims (`CHANGELOG.md:18`) quantifies the post-0.18 CLI surface; branch names suggest `ask`, `contradictions`, `verify-belief`, and `update` landed there.
- [file] `README.md` — Rendered as the PyPI long description (`pyproject.toml:9`); likely more current than CHANGELOG.md and may document features or migration steps from the undocumented era.

## Beliefs

- `changelog-lags-pyproject-version` — CHANGELOG.md's newest entry is 0.18.0 (line 7) while pyproject.toml declares 0.59.0 (line 7), so versions 0.19.0–0.59.0 have no in-repo release notes.
- `repo-contains-no-release-automation` — `.github/workflows` holds only `tests.yml` and no file matches `[Rr]elease`, so nothing in the repo generates or stores release notes; any notes for 0.19–0.59 must live outside the repository.
- `pyproject-extras-postdate-changelog` — The `mcp`/`pg`/`cluster`/`api`/`vertex`/`langfuse`/`openai` extras and the `reasons-mcp` entry point in pyproject.toml (lines 16–28) appear in no CHANGELOG.md entry, so they shipped during the undocumented 0.19.0–0.59.0 range.
- `changelog-omits-released-versions` — CHANGELOG.md folds 0.8.0/0.9.0 into the 0.10.0 entry (lines 76–77) and skips 0.11.0 entirely, so absence from the changelog does not imply a version was never released.
- `repo-docs-contain-zero-deprecation-notices` — A search for `deprecat` across the repository returned zero matches, so any deprecation notice for 0.19–0.59 must live outside the repo (though a case-sensitive search would miss capitalized `Deprecation`).
