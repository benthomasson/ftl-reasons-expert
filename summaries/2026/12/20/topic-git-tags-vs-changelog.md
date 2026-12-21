---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: `git tag --list` compared against the headings in `CHANGELOG.md` will show exactly which versions between 0.19.0 and 0.59.0 were actually released, and whether release notes exist per tag

## The claim has two halves — one verifiable now, one not

The statement proposes a diff between two independent records:

1. **`git tag --list`** — the git tags, treated as ground truth for "what was actually released."
2. **The version headings in `CHANGELOG.md`** — treated as the record of "what has release notes."

From the observations, we can fully evaluate half of this, and the half we can evaluate already answers the release-notes question definitively.

## What the observations already settle

**No release notes exist for anything in 0.19.0–0.59.0.** The heading scan (`^#+.*[0-9]+\.[0-9]+\.[0-9]+`) found **15 headings**, spanning `## [0.1.0]` (line 126) up to `## [0.18.0] - 2026-04-25` (line 7). The changelog simply stops there. Meanwhile, `pyproject.toml` declares `version = "0.59.0"` in its `[project]` table — the working tree is **41 minor versions ahead** of the last documented entry. The `version_bounds_mentions` search (pattern `0\.19\.0|0\.59.0`) returned zero matches, so outside of pyproject.toml's version field, neither bound of the range is acknowledged anywhere in the gathered documentation. (Note the mild scoping quirk: that search returned 0 hits even though pyproject.toml contains `0.59.0` — it was evidently scoped to docs/workflows, not the whole tree. The substantive point holds either way.)

So the comparison's release-notes half is decided: **every tag in 0.19.0–0.59.0, if it exists, will come back as "released with no changelog entry."**

**Tags are the only possible ground truth here.** Two observations confirm there is no competing release record in the repo:

- `.github/workflows/` contains exactly one file, `tests.yml`, and a scan for `tags?:|refs/tags|release` across workflows matched **zero times**. No CI job creates tags or publishes releases — any tag was cut manually.
- `CONTRIBUTING.md` (all 45 lines shown) documents setup, tests, PRs, bug reports, and conduct, but contains **no release process whatsoever** — no versioning scheme, no tagging step, no "update the changelog" requirement.

This is exactly why the claim proposes `git tag --list` as the arbiter: with no automation and no documented process, git refs are the only mechanism that ever tied a version number to a commit.

**The changelog was already drifting before 0.18.0.** Even in its documented range, headings ≠ versions: 0.8.0, 0.9.0, and 0.11.0 have no headings. The `## [0.10.0]` entry (line 72) folds two of them in parenthetically — "`--exhaust` flag on `derive`: repeat until saturation (0.9.0)" and "Topic filter, budget, and random sampling on `derive` (0.8.0)" — and 0.11.0 is absent entirely. So "changelog heading exists" was already an unreliable proxy for "released" before the file stopped being maintained. The tag comparison is precisely the check that separates tag-truth from changelog-drift.

## What the observations cannot settle

**The output of `git tag --list` itself is missing.** Tags are git refs, not working-tree files — no static file read can enumerate them. Therefore we cannot say:

- Which of the 41 versions in 0.19.0–0.59.0 were actually tagged. It's entirely possible version bumps landed in pyproject.toml without anyone tagging, since nothing enforces it.
- Whether even the documented versions were tagged — e.g., whether 0.18.0 itself has a tag. The diff could expose reverse gaps (changelog entries with no tag).
- The tag naming convention (`v0.18.0` vs `0.18.0`) — needed to normalize before diffing against the bracketed `[0.18.0]` headings.

Two further caveats a senior engineer would raise:

- **"Tagged" ≠ "released."** The 0.3.0 entry (line 106) says the package is *published to PyPI as `ftl-reasons`*. For a PyPI package, the published version list (`pip index versions ftl-reasons` or the PyPI JSON API) is a second, independent release record that may diverge from local tags.
- **Local tags ≠ remote tags.** `git tag --list` shows only the local clone; `git ls-remote --tags origin` (and `gh release list`) is needed to see what was actually pushed and whether GitHub Releases carry notes the changelog lacks.

## Predicted outcome

Running the comparison will partition the range into "tagged but undocumented" (expected: most or all of 0.19.0–0.59.0), "never tagged" (possibly some or all of it), plus likely a handful of pre-0.19.0 discrepancies from the 0.8.0/0.9.0/0.11.0 gaps. The observations are sufficient to guarantee the release-notes half of the claim's outcome; they are insufficient to enumerate tags, and that missing `git tag --list` output is the one input required to complete the audit.

## Topics to Explore

- [general] `tag-vs-changelog-diff` — The exact missing input: run `git tag --list` (plus `git ls-remote --tags origin`), normalize any `v` prefixes, and diff against the 15 headings to classify each of 0.19.0–0.59.0 as tagged-undocumented vs. never-tagged.
- [file] `.github/workflows/tests.yml` — The sole workflow; confirm its triggers are push/PR only (per the 0.13.0 changelog entry) and that no release job exists, which explains why tag creation is manual and unenforced.
- [diff] `pyproject.toml` — `git log -p -- pyproject.toml` will surface the ~41 version-bump commits between 0.18.0 and 0.59.0; check whether any coincided with tag creation or changelog edits in the same commit.
- [file] `CHANGELOG.md` — The head observation stopped at line 120 of 140; the tail contains the `## [0.1.0]` entry (line 126) and the end of the 0.2.0 entry — read it to complete the notes inventory.
- [general] `pypi-release-record` — The package is published to PyPI (per the 0.3.0 entry); the PyPI version list is an independent release record that may diverge from git tags and the changelog.

## Beliefs

- `changelog-lacks-entries-for-0.19.0-through-0.59.0` — CHANGELOG.md contains 15 version headings, the newest being `## [0.18.0] - 2026-04-25` (line 7); no heading exists for any version from 0.19.0 to 0.59.0.
- `pyproject-version-exceeds-last-changelog-entry` — pyproject.toml declares `version = "0.59.0"` while the changelog stops at 0.18.0, leaving 41 version bumps with no release notes.
- `workflows-contain-no-tag-or-release-automation` — `.github/workflows/` contains only `tests.yml`, and a scan for `tags?:|refs/tags|release` matched zero times, so no CI job creates tags or publishes releases.
- `changelog-skips-0.8.0-0.9.0-and-0.11.0` — Headings jump from 0.7.0 (line 79) to 0.10.0 (line 72) and from 0.10.0 to 0.12.0 (line 67); 0.8.0/0.9.0 changes appear only as parentheticals inside the 0.10.0 entry, and 0.11.0 is absent.
- `contributing-omits-release-process` — CONTRIBUTING.md's 45 lines cover setup, tests, PRs, bug reports, and conduct, but define no versioning, tagging, or release procedure.
