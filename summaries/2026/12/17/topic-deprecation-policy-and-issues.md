---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Search GitHub issues, README, and CONTRIBUTING for a deprecation policy or removal-date convention; the observed docs grep found no such terms.

# Deprecation Policy / Removal-Date Convention: Findings

## Short answer

**The repository contains no written deprecation policy, no removal-date convention, and no `DeprecationWarning`-style contract documented anywhere in Markdown.** The evidence is consistent across three independent signals (grep, README, CONTRIBUTING), but *one leg of the stated task — searching GitHub issues — was never actually performed*, so the conclusion is "no policy in the checked docs," not "no policy exists anywhere."

## What was actually checked

### 1. Markdown grep for deprecation vocabulary → zero hits

The pattern `(?i)deprecat|removal|removed|breaking|sunset|EOL|end of life` was run across Markdown and returned `total_count: 0`.

This is the strongest single piece of evidence, because it is **exhaustive over file contents**, not dependent on which files happened to be read. It covers `README.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, `CLAUDE.md`, `.claude/skills/reasons/SKILL.md`, and any other `.md` in the tree. A project that had a removal-date convention would almost certainly use at least one of *deprecat*, *removal*, *removed*, *breaking*, or *sunset* — the pattern deliberately includes both the noun and the verb forms.

### 2. `README.md` — no policy section

`README.md` is 244 lines; roughly the first 200 were returned. It is entirely a product/semantics document:

- `# Reasons` / `## Core Ideas` — TMS concepts (nodes, justifications, retraction cascade, nogoods, outlist)
- `## Install`, `## Usage`, `## Commands`, `## Semantic search`

The only match for the secondary policy pattern is incidental: `README.md:15` uses the word "support" in the *feature* sense — *"Justifications support **non-monotonic reasoning** via the **outlist**"* — not in the "supported versions" sense. There is no `## Versioning`, `## Deprecation`, `## Support`, or `## Breaking Changes` heading.

### 3. `CONTRIBUTING.md` — process only, 45 lines total, fully read

The whole file is returned, so absence here is conclusive. It covers:

- `## Setting up` — clone, venv, `pip install -e ".[test]"`
- `## Running tests` — `pytest`, tests live in `tests/`
- `## Submitting changes` — fork, branch from `main`, add tests, pass `pytest`, open a PR
- `## Reporting bugs` — open an issue with a minimal reproduction
- `## Code of Conduct` — Contributor Covenant

The `## Submitting changes` list mandates tests and a focused PR, and nothing else. In particular it does **not** say:

- whether breaking changes need a deprecation cycle,
- how long a deprecated API must live before removal,
- which version a removal must land in,
- who approves a removal.

That is the single most load-bearing absence: this is exactly the file where a removal-date convention would be stated, and the file is short enough that we can be certain it isn't there.

### 4. `CHANGELOG.md` — the only versioning artifact, and it is descriptive not prescriptive

`CHANGELOG.md` (140 lines, fully read) is the de facto versioning record:

- Line 5: *"The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)."*
- Releases run `## [0.18.0] - 2026-04-25` down to `## [0.1.0] - 2026-03-23`.
- Sections used are only `### Added`, `### Changed`, `### Fixed`.

Two concrete observations from this file undercut the idea of a removal convention:

**(a) A breaking rename shipped with no deprecation window.** The `## [0.3.0] - 2026-03-23` entry records, under `### Changed`:

> Renamed from `rms` to `reasons` (CLI, library, package) based on 5pp LLM accuracy improvement in ablation study

and

> Published to PyPI as `ftl-reasons`

This is a hard rename of the CLI command, the library, and the package — the most disruptive kind of change a tool can make — and it is logged as a one-line `Changed` entry in a patch/minor release of a `0.x` project. No old name is mentioned as retained, aliased, or deprecated. If a removal-date convention existed, this is where it would have been invoked.

**(b) No release entry has ever used a `### Removed` or `### Deprecated` section.** Keep a Changelog defines both; this project uses neither. So there is no historical instance of a formal removal to infer a convention from.

**(c) The changelog itself is incomplete**, which further weakens it as a policy source. The `## [0.10.0] - 2026-03-29` entry back-references versions that have no headings of their own:

> `--exhaust` flag on `derive`: repeat until saturation (0.9.0)
> Topic filter, budget, and random sampling on `derive` (0.8.0)

and the sequence jumps `0.12.0 → 0.10.0` with no `0.11.0`. Three releases (0.8.0, 0.9.0, 0.11.0) are referenced or implied but undocumented.

### 5. `.github/` — no policy-bearing files

`list_github_directory` returned exactly two entries:

- `.github/workflows/` (dir)
- `.github/workflows/tests.yml` (file)

There is **no** `.github/ISSUE_TEMPLATE/`, no `SECURITY.md`, no `GOVERNANCE.md`, no `SUPPORT.md`, and no release/deprecation workflow. The only automation is CI test execution.

## What the project's actual (implicit) convention is

Reading the evidence as a whole, the operative convention is the default `0.x` one:

1. Versioning is **CHANGELOG-described, not contractually specified** — no `## Versioning` statement, no SemVer claim. (The file references Keep a Changelog, which describes *changelog* style, not *version* semantics.)
2. Because every release is `0.x`, the SemVer pre-1.0 escape hatch ("anything may change at any time") applies by default — but the project never says so.
3. Breaking changes ship in normal minor bumps with a `### Changed` line and no migration window, as demonstrated by `0.3.0`.
4. Test coverage plus a focused PR is the only bar for merging (`CONTRIBUTING.md`, `## Submitting changes`).

A consumer should therefore treat **every `0.x` minor bump as potentially breaking** and pin versions accordingly.

## What is missing / insufficient

- **GitHub issues were never searched.** The task explicitly asked to search GitHub issues, but no observation contains issue data. Confirming this requires something like `gh issue list --search "deprecat OR removed OR breaking" --state all` or the issues API. Issue threads are a plausible place for an *unwritten* convention to be stated ("we'll keep it until 1.0"), so this gap is material.
- **`README.md` lines ~200–244 were not returned** (200 of 244). The grep covers them, but a policy stated *without* any of the eleven search terms would be missed. Low probability, non-zero.
- **No source-code search for runtime deprecation machinery.** Nothing checked for `DeprecationWarning`, `warnings.warn`, `FutureWarning`, `@deprecated`, or shim/alias modules (e.g., an `rms` → `reasons` compatibility entry point). A runtime deprecation policy without a written one is possible.
- **No PyPI or release-notes check.** The `0.3.0` entry says it was published as `ftl-reasons`; the PyPI project page or GitHub Releases may carry a policy statement that the repo doesn't.
- **No branch/tag inspection.** `CONTRIBUTING.md` says to PR against `main` only; there is no evidence of release branches or backport policy, so we cannot say whether older minors receive fixes.

## Topics to Explore

- [general] `github-issues-deprecation-search` — The one requested source never queried; run `gh issue list --search "deprecat OR removed OR breaking OR sunset" --state all` to see if maintainers stated a convention in discussion rather than in files.
- [file] `CHANGELOG.md` — The only versioning record; inspect the `0.3.0` rename and the missing `0.8.0`/`0.9.0`/`0.11.0` entries to judge how reliably released behaviour is documented.
- [general] `runtime-deprecation-warnings` — Grep the Python source for `DeprecationWarning`, `warnings.warn`, and `@deprecated`; a code-level policy may exist with no Markdown counterpart.
- [file] `.github/workflows/tests.yml` — The sole CI file; confirm whether any publish/release job exists and what gate (if any) precedes a version bump.
- [repo] `benthomasson/ftl-reasons` — Check GitHub Releases and the PyPI `ftl-reasons` page for policy text, supported-version tables, or yanked releases outside the repo tree.

## Beliefs

- `no-deprecation-policy-is-documented` — A case-insensitive grep of all Markdown for `deprecat|removal|removed|breaking|sunset|EOL|end of life` returns zero matches.
- `changelog-implements-keep-a-changelog` — `CHANGELOG.md` line 5 declares the format is based on Keep a Changelog 1.1.0, and entries are dated `## [x.y.z] - YYYY-MM-DD`.
- `changelog-contains-no-removed-or-deprecated-sections` — Every release entry in `CHANGELOG.md` uses only `### Added`, `### Changed`, and `### Fixed`; no `### Removed` or `### Deprecated` section appears at any version.
- `version-0-3-0-renames-rms-to-reasons-without-deprecation-window` — The `[0.3.0]` entry records a simultaneous CLI, library, and package rename from `rms` to `reasons` under `### Changed`, with no alias or migration period described.
- `changelog-has-missing-release-headings` — `CHANGELOG.md` references versions `0.8.0` and `0.9.0` only parenthetically inside the `[0.10.0]` entry and skips from `[0.12.0]` to `[0.10.0]`, leaving `0.11.0` undocumented.
- `dot-github-contains-only-tests-workflow` — `.github/` has exactly two entries, `workflows/` and `workflows/tests.yml`; it contains no issue templates, security policy, or governance files.
