---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# File: CHANGELOG.md

# Explanation of `CHANGELOG.md`

## 1. Purpose

`CHANGELOG.md` is the canonical, human-readable release history for the `reasons` project — a Python Truth-Maintenance-System (TMS) / belief-network library and CLI published to PyPI as `ftl-reasons`. Its sole responsibility is to record *what changed, when, and why* for each released version of the package, in a format consumers and tooling can parse.

It owns **documentation of regressions and features**, not runtime behavior. It is the reference users consult to answer questions like "when did `--any` land?", "which PR fixed outlist preservation on import?", or "was `deduplicate` ever experimental?".

The file follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/) and (implicitly) Semantic Versioning — versions are `MAJOR.MINOR.PATCH` and minor bumps coincide with feature additions.

## 2. Key Components

Because this is a Markdown document, "components" are structural elements rather than symbols:

- **Format declaration header** (`# Changelog` + the two preamble paragraphs). Asserts that the file uses Keep a Changelog; makes the document self-describing.
- **Version sections** — `## [X.Y.Z] - YYYY-MM-DD`. Every released version gets one. Newest is at the top (reverse-chronological order).
- **Change-category subsections** — `### Added`, `### Fixed`, `### Changed`. These are the only three used; Keep a Changelog also permits `Deprecated`, `Removed`, `Security` and `Unreleased`, none of which appear here.
- **Entry bullets** — each describes one user-facing change. Many carry issue/PR traceability, e.g. `(#38, PR #42)`, `(#11, PR #14)`, `(#16, PR #17)`. Higher-level "PR" links indicate the pull request; bare numbers are issues.
- **Version-specific notes inside bullets** — e.g. in 0.10.0 the entries say `(0.9.0)` and `(0.8.0)` to retrofit a date/version to features that were released but never got their own section.

15 version sections are present: 0.1.0 → 0.18.0. Sections for **0.8.0, 0.9.0, and 0.11.0 are referenced in-prose but absent as headers**.

The 0.1.0 entry is effectively the architectural summary of the project — it enumerates the TMS primitives (nodes, SL justifications, outlist/non-monotonicity, dependency-directed backtracking, dialectical challenge/defend), the SQLite persistence layer, and `reasons_lib.api` as the dict-returning Python API used by both the CLI and tool-call consumers.

## 3. Patterns

- **Keep a Changelog** — fixed heading vocabulary, dated version sections, reverse-chronological layout.
- **SemVer minor bumps per feature** — `0.12.0` adds `deduplicate`; `0.17.0` adds `add-justification`, `--any`, and `sync-agent`; `0.18.0` adds `access_tags`. Patch versions are unused (no `0.x.1`), consistent with pre-1.0 SemVer where fixes can roll into a new minor.
- **Traceability links** — issue and PR numbers are embedded inline for changes with GitHub history. Non-linking releases (0.18.0's derived features beyond PR #42, 0.12.0, 0.10.0, 0.7.0, 0.6.0, 0.5.0, 0.4.0, 0.3.0, 0.2.0, 0.1.0) are documented without links.
- **Feature-grouping bullets** — the 0.18.0 section bundles an entire coherent surface (`access_tags`, `--visible-to` on every read command, `trace-access-tags`, `--access-tags` on `add`, tag inheritance, forward propagation, `PermissionError` semantics, nogood filtering, CLI test coverage, `--version`). This is a "release narrative" rather than a per-commit log.
- **Retroactive version tagging** — the `(0.8.0)` / `(0.9.0)` and `(0.9.0)` parenthetical in 0.10.0 is a de-facto pattern for "this feature arrived in an earlier release, but the section for that release is missing."

## 4. Dependencies

- **Imports / runtime dependencies:** none. It is a static Markdown file with no code.
- **Consumed by (imports/references `CHANGELOG.md`):**
  - `pyproject.toml` — likely declares `CHANGELOG.md` in the package metadata or as part of a long-description assembly (the changelog references "PyPI packaging with readme and license" for 0.2.0 and "Published to PyPI as `ftl-reasons`" for 0.3.0).
  - `README.md` — conventionally links to the changelog for release notes.
  - `.github/workflows/` — the CI workflow introduced in 0.13.0 typically validates the changelog on version bumps/tags.
- **Referenced concepts (not code dependencies)**
  - CLI commands enumerated across sections: `add`, `add-justification`, `assert`, `retract`, `supersede`, `status`, `show`, `explain`, `trace`, `search`, `list`, `lookup`, `nogood`, `propagate`, `log`, `challenge`, `defend`, `what-if`, `derive`, `accept`, `deduplicate`, `import-agent`, `import-beliefs`, `import-json`, `sync-agent`, `export-markdown`, `export`, `compact`, `check-stale`, `check-quotes`, `hash-sources`, `convert-to-premise`, `trace-access-tags`.
  - Corresponding modules: `reasons/cli.py`, `reasons/api.py`, `reasons/storage.py` (SQLite), `reasons/hf.py` (HF import referenced from `import_hf` tests), `reasons/merkle.py` (probably `hash-sources`).

## 5. Flow

There is no code execution flow — the file is data. The **authoring flow** implied by the structure is:

1. Maintainer finishes a release branch.
2. New `## [X.Y.Z] - YYYY-MM-DD` section is prepended above the previous version, grouped under `### Added`, `### Fixed`, `### Changed`.
3. Each bullet is written from the user's perspective (`--visible-to flag on all read commands`) rather than the internal module name.
4. GitHub issue/PR references are pasted inline.
5. `pyproject.toml` version and PyPI-published package name (`ftl-reasons`) are updated.
6. Consumers (README, PyPI) read this on-demand — there is no build-time parsing, so no propagation pipeline to worry about.

The `reasons/` and `reasons_lib/` directories both appear in the repo tree, which is consistent with 0.3.0's note: the project was renamed from `rms` and the library is exported as `reasons_lib`.

## 6. Invariants

- **Reverse-chronological order** — newer versions are always above older ones.
- **Heading grammar** — every version is `## [X.Y.Z] - YYYY-MM-DD`; Keep a Changelog conventions.
- **Only `Added` / `Fixed` / `Changed`** categories are used — no `Removed`, `Deprecated`, or `Security` headings appear, so features are never described as removed even when superseded (e.g. the `rms` → `reasons` rename is logged under `### Changed`, not `### Removed`).
- **Version monotonicity** — 0.1.0 → 0.18.0, but **not contiguity**: 0.8.0, 0.9.0, 0.11.0 have no sections. This is a documented-ish invariant violation; the missing sections are referenced inside the 0.10.0 block but never materialized.
- **Dates are non-decreasing** in the listed order (0.1.0–0.4.0 all `2026-03-23`, 0.6.0–0.7.0 `2026-03-24`, 0.10.0 `2026-03-29`, 0.12.0–0.14.0 `2026-04-17`, 0.14.0–0.17.0 `2026-04-18`, 0.18.0 `2026-04-25`). 0.5.0 and 0.6.0 share the same date, consistent with multiple same-day micro-releases.
- **Feature granularity** — bullets are feature- or command-level, not file-level. A single bullet (`--visible-to flag on all read commands: show, list, search, lookup, status, explain, trace, export, export-markdown, compact`) enumerates the full CLI surface.

## 7. Error Handling

This file has no error paths. The closest thing is that it fails to document three releases (0.8.0, 0.9.0, 0.11.0). A future maintainer looking for those release notes will find only self-referential asides inside 0.10.0 (e.g. "Repeat until saturation (0.9.0)", "Topic filter, budget, and random sampling on derive (0.8.0)"), and — for 0.11.0 — nothing at all. If a release-audit or a tool that enumerates version tags against this changelog exists, those three versions will be reported as missing entries.

## Topics to Explore

- [file] `pyproject.toml` — How the version string is kept in sync with `CHANGELOG.md`, and whether the changelog is included in the PyPI long description for `ftl-reasons`.
- [file] `.github/workflows/` — CI introduced in 0.13.0; check whether it enforces changelog entries on PRs or validates version bumps.
- [function] `reasons/cli.py:main` — Maps the command surface (`add`, `add-justification`, `retract`, `supersede`, `derive`, `what-if`, `trace-access-tags`, …) documented across every version section to the argparse/click wiring.
- [general] `access-tags-rbac` — The 0.18.0 feature spans tag inheritance (unions from parent nodes), forward propagation on new justifications, and `PermissionError` semantics on `show`/`explain`/`trace` — worth tracing through `storage.py`, `network.py`, and the CLI filtering layer.
- [general] `import-agent-reconciliation` — The recurring fixes across 0.14.0, 0.16.0, and 0.17.0 (`sync-agent`, outlist preservation, `_retracted` flag) suggest a subtle multi-agent sync contract worth reading alongside `reasons/import_agent.py` and `tests/test_sync_agent.py`.

## Beliefs

- `changelog-implements-keep-a-changelog-v1-1-0` — The file declares conformance to Keep a Changelog 1.1.0 in its preamble and uses only `Added`, `Fixed`, and `Changed` subsections.
- `reasons-replaces-rms` — Version 0.3.0 renamed the CLI, library, and package from `rms` to `reasons`, citing a 5-percentage-point LLM accuracy improvement in an ablation study.
- `reasons-pypi-name-is-ftl-reasons` — Version 0.3.0 states the project is published on PyPI as `ftl-reasons` while the importable package is `reasons` / `reasons_lib`.
- `changelog-has-missing-version-sections` — The changelog references versions 0.8.0, 0.9.0, and 0.11.0 inside the 0.10.0 block but contains no `## [0.8.0]`, `## [0.9.0]`, or `## [0.11.0]` sections.
- `access-tags-enables-visible-to-filtering` — Version 0.18.0 ties the `access_tags` feature to a `--visible-to` flag on all 10 read commands and to `PermissionError` on single-node queries when access is denied.
- `derived-nodes-inherit-parent-access-tags` — Version 0.18.0 establishes that derived nodes automatically inherit the union of their parents' access tags, and that adding justifications propagates tags forward to existing dependents.
