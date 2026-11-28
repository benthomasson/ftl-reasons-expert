---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: How `pyproject.toml`, `CHANGELOG.md`, `.forge/`, and `.github/workflows` coordinate version bumps; explains missing 0.8.0/0.9.0/0.11.0 headers.

# Version Coordination Across `pyproject.toml`, `CHANGELOG.md`, `.forge/`, and `.github/workflows`

## Short answer

**There is no automated coordination.** Each of these four artifacts is maintained independently, and the only file that actually drives the distributed package version is `pyproject.toml`. The observed evidence shows manual drift, consolidated changelog entries, and a knowledge-diary pipeline (`.forge/`) that has nothing to do with semver.

## What each artifact actually does

### 1. `pyproject.toml` — the runtime source of truth (kind of)

Line 7 declares `version = "0.58.0"`. This is the version that `pip install ftl-reasons` and `python -m build` will record in package metadata, and it is what tooling like `uv`, `setuptools`, and PyPI will read.

Notably, `0.58.0` does **not** match `CHANGELOG.md`, whose most recent header is `## [0.18.0] - 2026-04-25`. That's a 40-minor-version gap — strong evidence that the two files are bumped by different processes (or on different schedules) and are not validated against each other.

### 2. `CHANGELOG.md` — manually curated release notes

The file opens with the standard Keep-a-Changelog boilerplate (lines 1–3) and then a hand-written sequence of `## [x.y.z] - date` headers. There is no generator, no `towncrier` fragments, and no `## [Unreleased]` section that some CI step drains into a release. Entries are grouped by version and by `### Added` / `### Fixed` / `### Changed`, consistent with a human maintaining it at release time.

### 3. `.forge/` — a knowledge diary, not a release tool

`.forge/proposed-entries.json` is a hash map of diary source files (`entries/2026/04/23/*.md`) to content digests. `.forge/report.json` records a pipeline named **`diary-update`** with two steps:

- `propose-beliefs` — 17 entries → 260 proposed beliefs
- `accept-beliefs` — 0 accepted, total 201 beliefs

The pipeline timestamp (`2026-11-26T18:00:06+00:00`) is roughly seven months **after** the latest changelog entry (`2026-04-25`). If `.forge/` participated in version bumps, we would expect it to reference the changelog or the pyproject version — it does not. It is a diary → belief-graph ingestion pipeline, running independently of release engineering.

### 4. `.github/workflows/tests.yml` — test-only CI

There is exactly one workflow file. A grep across it for `version|bump|CHANGELOG|pyproject|forge` returns **zero matches**. That means CI does not:

- assert that `pyproject.toml` and `CHANGELOG.md` agree,
- generate changelog entries from commits,
- tag releases,
- or run `.forge/` pipelines.

The absence of any matches is the clearest evidence that the four artifacts are only "coordinated" by human convention.

## So how does a version actually get bumped?

The workflow is effectively:

1. A developer edits `pyproject.toml` line 7 by hand.
2. On release, someone appends a new `## [x.y.z]` section to `CHANGELOG.md` — *if they remember*.
3. CI runs tests only; it cannot catch a missing changelog entry or a stale version.
4. `.forge/` ingests diary entries on a separate schedule and records beliefs; it never reads `pyproject.toml`.

Because step 2 is optional and unverified, the two files drift — which is exactly what we see (`0.58.0` vs `0.18.0`).

## Why `0.8.0`, `0.9.0`, and `0.11.0` headers are missing

### `0.8.0` and `0.9.0` — folded into `0.10.0`

The `## [0.10.0] - 2026-03-29` entry contains two lines that name those versions directly:

```
- `--exhaust` flag on `derive`: repeat until saturation (0.9.0)
- Topic filter, budget, and random sampling on `derive` (0.8.0)
```

In other words, the features **were implemented**, but they were released in rapid succession (`0.7.0` on 2026-03-28; `0.10.0` on 2026-03-29 — a one-day window) and the changelog maintainer consolidated them into a single `0.10.0` header rather than writing three headers for one day of work. The `(0.8.0)` / `(0.9.0)` parentheticals are the only trace.

### `0.11.0` — never documented anywhere

A grep for `0\.8\.0|0\.9\.0|0\.11\.0` across the observed files returns zero matches, and — unlike `0.8.0`/`0.9.0` — `0.11.0` is not mentioned even parenthetically in `CHANGELOG.md`. It does not appear in `.forge/` hashes, workflow files, or any source snippet. The likely explanations:

- **A skipped release.** The version was incremented `0.10.0 → 0.12.0` directly in `pyproject.toml` (or in whatever internal file tracked it at the time) without a changelog entry.
- **A yanked/internal build.** `0.11.0` may have been cut locally or on TestPyPI and never announced, so no changelog header was created.
- **A merged entry.** The `deduplicate` command landed in `0.12.0`; it's plausible its intermediate `0.11.0` work was squash-committed into the `0.12.0` entry.

None of these hypotheses can be confirmed from the observations alone, but in all of them the root cause is the same: **there is no enforcement** that every `pyproject.toml` version has a matching `## [x.y.z]` header.

### Caveat on the grep observation

The `grep_missing_version_references` result reports `total_count: 0`, yet the raw `CHANGELOG.md` content visibly contains `(0.9.0)` and `(0.8.0)`. This is almost certainly a scope mismatch — the grep likely ran over source code (`.py` files) or excluded `CHANGELOG.md`, not that the strings are absent. Treat the grep as evidence about **source code**, and the changelog text itself as evidence about **documentation**. For `0.11.0`, both agree: it appears nowhere.

## What's missing from the observations

To fully confirm the release process, you'd want to look at:

- Any `Makefile`, `scripts/release.sh`, or `bumpversion`/`hatch-version` config that would show the manual bump step.
- Git tags (`git tag -l`) to see whether `v0.8.0`, `v0.9.0`, `v0.11.0` exist as tags even though the changelog lacks headers.
- The full `.github/workflows/tests.yml` body to confirm it truly has no `release`/`publish` job (the grep suggests this, but the file wasn't read in full).

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Confirm the workflow has only test/lint jobs and no release, tag, or version-consistency step.
- [file] `.forge/report.json` — Understand the `diary-update` pipeline steps (`propose-beliefs`, `accept-beliefs`) and why it runs on a totally different cadence than releases.
- [general] `version-bump-process` — Locate the manual mechanism (bumpversion config, release script, or git-tag convention) that writes `pyproject.toml` line 7.
- [general] `git-tags` — Check whether `v0.8.0`, `v0.9.0`, and `v0.11.0` were ever tagged, which would settle whether those were real releases or skipped numbers.
- [general] `changelog-consolidation` — See whether `0.12.0`, `0.13.0`, and later entries also fold multiple semver increments into one header, indicating a recurring pattern.

## Beliefs

- `pyproject-version-drifts-from-changelog` — `pyproject.toml` line 7 declares `version = "0.58.0"` while `CHANGELOG.md`'s newest header is `## [0.18.0]`, proving the two are not synchronized by tooling.
- `ci-has-no-version-logic` — `.github/workflows/tests.yml` contains zero matches for `version|bump|CHANGELOG|pyproject|forge`, so CI cannot catch a missing changelog header.
- `forge-pipeline-is-diary-update` — `.forge/report.json` records a `diary-update` pipeline (steps `propose-beliefs`, `accept-beliefs`), not a version-bump or release pipeline.
- `changelog-folds-0-8-0-and-0-9-0-into-0-10-0` — The `0.8.0` and `0.9.0` features appear only as parentheticals inside the `## [0.10.0]` entry, never as standalone headers.
- `0-11-0-has-no-documentation` — No observed file (source, changelog, workflow, or forge JSON) references version `0.11.0`, indicating a skipped or undocumented release.
