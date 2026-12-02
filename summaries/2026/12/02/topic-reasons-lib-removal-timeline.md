---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Compare release notes, changelog entries, and git history for any planned deprecation or removal.

# Comparing Release Notes, Changelog Entries, and Git History for Planned Deprecations/Removals

## What the observations actually let us compare

The gathered evidence covers **changelog text**, **code-level deprecation markers**, **README**, **package metadata**, and **CI workflow**, but it does **not include a `git log`/commit history, tag list, or GitHub Releases**. So a true three-way comparison (release notes ↔ changelog ↔ git history) can't be completed; only the first two legs are auditable from what was returned. The gaps are called out below.

## Findings

### 1. Changelog stops far short of the declared package version

- `CHANGELOG.md` (139 of 140 lines returned) tops out at `## [0.18.0] - 2026-04-25`.
- `pyproject.toml:5` declares `version = "0.59.0"`.
- That's a **41-minor-version gap** (0.19 → 0.59) with no entries. Any deprecation or removal introduced in those releases would *not* be discoverable from the changelog alone; you'd need git history to reconstruct it.

### 2. No `Deprecated` or `Removed` headings exist in the changelog

`CHANGELOG.md` follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), whose `Deprecated` and `Removed` sections are exactly where planned removals should live. A scan of the visible content shows only `### Added`, `### Changed`, and `### Fixed` blocks — no `Deprecated` and no `Removed` sections anywhere. The only hit for `changelog` in the grep was line 5's format link.

### 3. Two deprecation markers exist in code, and neither is mentioned in the changelog

The code-side scan returned two genuine deprecation markers in `reasons/cli.py`:

- **`reasons/cli.py:3211`** — `help="(deprecated alias for --domain-id)"` — a deprecated alias for a long-form flag (likely `--domain`). It has no matching entry in the changelog, meaning it was introduced in the 0.19→0.59 window that isn't documented.
- **`reasons/cli.py:4027`** — `p = sub.add_parser("research", help="Alias for 'repair' (deprecated)")` — a deprecated subcommand alias retained for backward compatibility.

A third hit, **`reasons/api.py:4349`** (`'outdated', 'deprecated', 'fragile', 'brittle', 'hack', 'workaround'`), is **not** a deprecation marker — it's a keyword list, almost certainly used by a belief-quality/staleness heuristic in the API. It's noise for this comparison but worth noting to avoid misclassifying it.

Neither deprecated alias emits a `DeprecationWarning` per the grep hits (no such string exists in the returned matches). If they're meant to be warnings, the implementation isn't surfacing one at parse time — or the warning is emitted elsewhere and wasn't captured.

### 4. README does not mention the deprecated aliases

`README.md` (198 of 199 lines) documents canonical commands (`reasons add`, `reasons repair`-family, etc.) but never lists `--domain` as an alias or `research` as an alias. That's internally consistent with "deprecated" status, but it means the *only* signal that these are deprecated is the inline `help=` string — i.e., discoverable only via `--help`, not via changelog or docs.

### 5. No release automation exists to enforce any of this

- `.github/workflows/tests.yml` is the **only** workflow (total entries: 1).
- Searching that workflow for `release|changelog|deprecat|version` returned **0 matches** — there's no release job, no tag-driven publish, and no changelog linting.
- Consequence: nothing mechanically prevents the changelog from drifting 41 versions behind, and nothing cross-checks that a new `Deprecated` heading accompanies every code-level deprecation.

### 6. What's missing to complete the comparison

To actually compare against **git history**, you would still need:

- `git log --oneline v0.18.0..HEAD` (or `git log --grep='deprecat\|remov'`),
- a list of tags (`git tag -l`) to date the 0.19→0.59 window,
- the merged PR list (the changelog references PR numbers like `#38, PR #42` — those are useful anchors),
- any GitHub Releases text, which may exist without a corresponding `CHANGELOG.md` entry.

## Summary verdict

- **Changelog ↔ code:** inconsistent. The changelog paints a pristine, deprecation-free history up to 0.18.0; the code contains two deprecated aliases from an undocumented window (0.19–0.59).
- **Code ↔ README:** consistent — deprecated aliases are *not* documented in README, which matches "deprecated".
- **Release notes ↔ anything:** unobservable — no release automation, no `git log`, no GitHub Releases data returned.
- **Planned removals:** none are discoverable. There is no `Deprecated`/`Removed` entry, no `DeprecationWarning`, and no `will be removed` comment anywhere in the observation set. If a removal is planned, it is currently invisible to users.

## Topics to Explore

- [file] `CHANGELOG.md` — Reconcile the 0.18.0 terminal entry against `pyproject.toml`'s 0.59.0; the missing 0.19–0.59 window likely contains the true deprecation history.
- [diff] `v0.18.0..v0.59.0` — Diff the tag window to recover every deprecated/renamed API surface, using the PR numbers cited in the changelog (`#38`, `#42`, `#16`, `#17`, etc.) as anchors.
- [function] `reasons/cli.py:main` — Verify whether the deprecated `--domain` alias (line 3211) and `research` alias (line 4027) emit a `DeprecationWarning` at parse time or are silent.
- [file] `reasons/api.py` — Confirm line 4349's keyword list is a quality/staleness heuristic rather than a deprecation registry, and check for any other deprecation-like constants nearby.
- [general] github-releases — Check GitHub Releases and tags for release notes that never landed in `CHANGELOG.md`, since no release workflow (`tests.yml` only) enforces the two staying in sync.

## Beliefs

- `changelog-stops-at-0-18-0` — `CHANGELOG.md` ends at v0.18.0 (2026-04-25) while `pyproject.toml` declares version 0.59.0, leaving 41 minor versions undocumented.
- `cli-has-two-deprecated-aliases` — `reasons/cli.py` exposes a deprecated flag alias at line 3211 and a deprecated `research` subcommand alias at line 4027.
- `changelog-lacks-deprecated-and-removed-sections` — `CHANGELOG.md` contains only Added/Changed/Fixed headings, with no Deprecated or Removed sections anywhere in the returned content.
- `no-release-workflow-exists` — `.github/workflows` contains only `tests.yml`; a pattern search for release/changelog/version returned zero matches, so nothing enforces changelog/version sync.
- `api-py-deprecation-hit-is-keyword-not-marker` — The `'deprecated'` string at `reasons/api.py:4349` is an element of a quality-keyword list, not a deprecation or removal marker.
