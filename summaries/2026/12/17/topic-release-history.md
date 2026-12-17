---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Check GitHub releases or PyPI history for `ftl-reasons` to see whether skipped versions were consolidated into later releases.

# Checking for Skipped Releases / Consolidated Versions

## Short answer

**The provided observations do not include GitHub release tags or PyPI version history**, so the question cannot be fully answered from the codebase alone. However, the changelog and metadata reveal substantial evidence of skipped and consolidated versions — plus a very large gap that would need to be verified externally.

## What the codebase tells us

### 1. Explicitly documented consolidation (0.8.0 and 0.9.0 → 0.10.0)

The changelog is unusually helpful here: the `0.10.0` entry contains parenthetical notes that reference the versions these features *originally* targeted:

- `CHANGELOG.md:74-77` under `## [0.10.0] - 2026-03-29`:
  - `` `--exhaust` flag on `derive`: repeat until saturation (0.9.0) ``
  - `Topic filter, budget, and random sampling on `derive` (0.8.0)`

The `(0.9.0)` and `(0.8.0)` annotations are direct in-repo evidence that **0.8.0 and 0.9.0 were folded into 0.10.0**. No `## [0.8.0]` or `## [0.9.0]` heading appears in `changelog_version_headings`.

### 2. Silent gap at 0.11.0

The changelog jumps from `## [0.12.0]` (`CHANGELOG.md:67`) to `## [0.10.0]` (`CHANGELOG.md:72`). Unlike 0.8.0/0.9.0, the `0.12.0` entry (the `deduplicate` command) has **no parenthetical referencing 0.11.0**. So 0.11.0 was either:

- the intended version for `deduplicate`, renamed to 0.12.0 before release, or
- a version that was never published at all.

You'd need to confirm via GitHub tags or PyPI (`pip index versions ftl-reasons`) which of these is true.

### 3. A much larger undocumented gap: 0.19.0–0.58.0

This is the biggest signal in the observations and the main obstacle to answering the question:

- The newest changelog entry is `## [0.18.0] - 2026-04-25` (`CHANGELOG.md:7`).
- `pyproject.toml` declares `version = "0.59.0"` (line 6 of the returned content).

That is a **41-version gap** between the documented head of the changelog (0.18.0) and the current project version (0.59.0). The changelog content appears stale rather than the version file being wrong, because:

- The `## [0.18.0]` entry is at the *top* of the file (line 7), so nothing is hidden above it.
- `0.18.0` adds a `--version` flag `CHANGELOG.md:19`, implying `--version` output reflects what's in `pyproject.toml`, not the changelog.
- The `total_lines` is only 140 (`changelog_release_history.total_lines`), consistent with the file genuinely ending shortly after line 139.

So the observations alone **cannot** tell you whether versions 0.19.0 through 0.58.0 were:

- released to PyPI but never added to `CHANGELOG.md`, or
- skipped internally (e.g., bumping on each commit / CI build rather than each release), or
- consolidated into a few release points that the changelog simply didn't catch up with.

### 4. There is no publish workflow to cross-check

The only workflow in the repo is tests:

```json
"workflow_directory_contents": {
  "dir": ".github/workflows",
  "entries": [{ "path": ".github/workflows/tests.yml", "type": "file" }]
}
```

There is **no `.github/workflows/publish*.yml`**, so PyPI uploads are not visible from the repo's CI configuration. That means releases were likely pushed manually or via a workflow not committed here — another reason you must look at the external systems directly.

### 5. Where to look

The package is publicly published as `ftl-reasons` (`CHANGELOG.md:110`, `README.md:20,26,32`), and the repo is `benthomasson/ftl-reasons` (`CONTRIBUTING.md:9`). To actually answer the question, run/inspect:

```bash
# PyPI version list
pip index versions ftl-reasons
# or
curl -s https://pypi.org/pypi/ftl-reasons/json | jq '.releases | keys'

# GitHub tags / releases
gh release list --repo benthomasson/ftl-reasons
gh api repos/benthomasson/ftl-reasons/releases --paginate | jq '.[].tag_name'
git ls-remote --tags https://github.com/benthomasson/ftl-reasons
```

Then diff that tag list against the changelog headings in `changelog_version_headings` (0.1.0–0.18.0) to see exactly which of 0.19.0–0.58.0 exist as tags.

## Concrete conclusion from the observations

| Version | Evidence in repo | Inferred status |
|---|---|---|
| 0.8.0 | Tagged `(0.8.0)` in 0.10.0 entry (`CHANGELOG.md:74-77`) | Consolidated into 0.10.0 |
| 0.9.0 | Tagged `(0.9.0)` in 0.10.0 entry | Consolidated into 0.10.0 |
| 0.11.0 | No heading, no reference | Skipped or renamed to 0.12.0 — verify |
| 0.19.0–0.58.0 | No headings; `pyproject.toml` says 0.59.0 | **Unknown — must check PyPI / GitHub** |

The only way to definitively answer “were skipped versions consolidated into later releases?” for the big gap is to fetch the PyPI release list and GitHub tag list, then reconcile against `CHANGELOG.md:7` (0.18.0) and `pyproject.toml` (0.59.0).

## Topics to Explore

- [repo] `benthomasson/ftl-reasons` — Run `gh release list` and `git ls-remote --tags` here to see which of 0.19.0–0.58.0 actually exist as tags vs. only as PyPI uploads
- [general] `pypi-release-history` — `curl https://pypi.org/pypi/ftl-reasons/json` to enumerate every uploaded wheel/sdist and its upload timestamp; correlate with changelog dates (`CHANGELOG.md:7,21,30,37,48,57,67,72,79,85,93,98,106,112`)
- [file] `CHANGELOG.md` — The file stops at `## [0.18.0]` on line 7 while `pyproject.toml` says 0.59.0; determine whether this file is simply stale or whether releases paused/changed cadence
- [file] `CONTRIBUTING.md` — Lines 9–10 point to the canonical clone URL; check the repo's Releases tab to confirm tags match the changelog headings
- [general] `version-bumping-strategy` — Investigate whether version bumps happen per-commit (e.g., in CI or pre-commit) vs. per-release, which would explain 0.19.0–0.58.0 without corresponding changelog entries

## Beliefs

- `changelog-documents-consolidation-of-0.8.0-and-0.9.0-into-0.10.0` — The `## [0.10.0]` entry at `CHANGELOG.md:74-77` explicitly tags features with `(0.9.0)` and `(0.8.0)`, proving both versions were folded into 0.10.0.
- `version-0.11.0-is-absent-with-no-consolidation-note` — No `## [0.11.0]` heading exists and no parenthetical in `CHANGELOG.md:67-71` references it, unlike 0.8.0/0.9.0.
- `pyproject-version-is-0.59.0-while-changelog-tops-out-at-0.18.0` — `pyproject.toml` line 6 declares `version = "0.59.0"`, while the newest `CHANGELOG.md` heading (`CHANGELOG.md:7`) is `## [0.18.0]`, leaving a 41-version documentation gap.
- `repo-has-no-publish-workflow` — `.github/workflows` contains only `tests.yml`; there is no CI publish job, so PyPI release activity cannot be inferred from the workflow directory.
- `pypi-package-name-is-ftl-reasons` — `CHANGELOG.md:110` and `README.md:20` establish the published distribution name as `ftl-reasons`, which is the correct key to query on PyPI.
