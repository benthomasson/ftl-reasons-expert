---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Review `git-cliff` source/docs for how it parses refs, tags, and commit ranges containing slashes.

# Review: How git-cliff Parses Refs, Tags, and Commit Ranges Containing Slashes

## TL;DR — The observations can't answer this question, and that itself is the finding

The probes were run against `benthomasson/ftl-reasons` (a Python belief-justification tool), and **this repository does not use git-cliff at all**. Every search for `cliff` came back empty:

- `find_cliff_references_in_workflows` (pattern `cliff`): `matches: []`, `total_count: 0`
- `find_cliff_references_in_docs`: `matches: []`, `total_count: 0`
- `find_cliff_config_files`: `matches: []`, `total_count: 0`

There is no `cliff.toml`, no `git-cliff` invocation in CI, and no docs referencing it. The ref/tag/range parsing logic you want to review lives entirely in the upstream project (`orhun/git-cliff`, a Rust codebase), none of which appears in these observations.

## What the observations actually establish

**1. CI is a single test-only workflow.** `list_workflow_files` shows `.github/workflows` contains exactly one entry: `tests.yml`. Combined with `CONTRIBUTING.md` (lines 14–22: tests run via `pytest`, live in `tests/`, no plugins beyond pytest-cov), CI is test-only — there is no release or changelog job that *could* run git-cliff.

**2. The changelog is hand-curated with flat version identifiers.** `read_changelog_header` returned lines 1–50 of `CHANGELOG.md` (140 lines total). It declares the Keep a Changelog 1.1.0 format and contains release sections from `[0.14.0] - 2026-04-17` through `[0.18.0] - 2026-04-25`, with manual annotations like "(#38, PR #42)". Critically for your question: **every version identifier is a bare `X.Y.Z`** — no `v` prefix visible, no slash-containing or component-prefixed tags. Even if git-cliff were adopted here, this project's tag conventions would never exercise slash parsing.

**3. No release process exists to review against.** `read_contributing_release_section` returned lines 1–44 of a 45-line `CONTRIBUTING.md` — i.e., the whole file: setup, running tests, submitting changes, reporting bugs, code of conduct. There is no release, tagging, or changelog section. The absence of any documented release process is presumably why the git-cliff question arose in the first place.

## Why the actual question can't be answered from this repo

The behavior you're asking about — splitting `release/v1.2.3..HEAD` into refs, matching slash-containing tags, resolving commit ranges — is implemented in git-cliff's own source tree. The observations contain none of:

- git-cliff's argument parsing (the positional `RANGE` argument like `v1.0.0..v2.0.0`, plus flags such as `--latest`, `--current`, `--unreleased`, `--tag`)
- Its tag-matching config (`[git] tag_pattern` in `cliff.toml`, a regex with named capture groups)
- Its git plumbing (git2-based commit walking)
- Its docs or example configs demonstrating monorepo/slash tags

## Upstream orientation (from general knowledge of git-cliff — verify against the actual repo, not these observations)

To guide the eventual review, the relevant upstream mechanics are roughly:

- **Range tokenization**: the positional `<RANGE>` is split on `..`, which is exactly where slashes create ambiguity — a ref like `release/v1.2.3` must not be confused with the range operator.
- **Fully-qualified refs**: git-cliff's docs recommend `refs/tags/release/v1.2.3` style when tags contain slashes, so the tag resolver isn't guessing between branch names, tag names, and operators.
- **Tag patterns**: `tag_pattern` regexes with named capture groups (e.g., `(?<version>...)`) are how git-cliff extracts `1.2.3` from `foo/v1.2.3` in monorepo setups.

These are the pieces to read in `orhun/git-cliff`'s source and examples — the review target is a different repository.

## What's missing

1. **git-cliff's source and docs** — the entire subject of the question.
2. **`tests.yml` content** — only its existence was observed; its steps are unread.
3. **Lines 51–140 of `CHANGELOG.md`** — the Keep-a-Changelog link definitions (e.g., `[0.18.0]: .../compare/0.17.0...0.18.0`) would reveal the actual git tag naming (`0.18.0` vs `v0.18.0`), which matters for any future `tag_pattern` config.
4. **Actual `git tag --list` output** — the real tag format is unconfirmed from the changelog headers alone.

---

## Topics to Explore

- [repo] `orhun/git-cliff` — The upstream Rust project where range tokenization, tag resolution, and git plumbing actually live; the real subject of this review.
- [general] `tag-pattern-regex` — How git-cliff's `[git] tag_pattern` named capture groups extract versions from slash-containing/monorepo tags like `foo/v1.2.3`.
- [general] `commit-range-parsing` — How the positional `A..B` range is split and when fully-qualified refs (`refs/tags/release/v1.2.3`) are required to disambiguate slashes from range operators.
- [file] `.github/workflows/tests.yml` — This repo's only workflow; read it to confirm CI is purely pytest with no release or changelog steps.
- [file] `CHANGELOG.md` — Lines 51–140 are unread; the Keep-a-Changelog link definitions there would reveal the actual git tag naming convention.

## Beliefs

- `ftl-reasons-lacks-git-cliff` — Searches for the pattern `cliff` across workflows, docs, and config files each returned zero matches, so this repository neither invokes nor configures git-cliff.
- `workflows-dir-contains-single-workflow` — `.github/workflows` contains exactly one entry, `tests.yml`, so CI has no release or changelog job.
- `changelog-versions-are-flat` — All version headers in the first 50 lines of `CHANGELOG.md` are bare `X.Y.Z` identifiers (`[0.14.0]`–`[0.18.0]`), with no slash or component prefix.
- `changelog-declares-keep-a-changelog` — `CHANGELOG.md` states it follows the Keep a Changelog 1.1.0 format, with dated release sections spanning 2026-04-17 to 2026-04-25.
- `contributing-omits-release-process` — The 45-line `CONTRIBUTING.md` documents setup, testing, PR guidelines, bug reporting, and code of conduct, but no release, tagging, or changelog procedure.
