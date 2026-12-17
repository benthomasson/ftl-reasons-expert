---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Inspect PRs `#42`, `#17`, `#14`, `#12`, `#13`, `#8`, and earlier referenced PRs for deprecation discussions, migration notes, or planned removals.

# Inspecting PRs #42, #17, #14, #12, #13, #8 (and earlier refs) for Deprecation / Migration / Removal Notes

## Short answer

**The observations do not contain the data needed to answer this question directly.** There are no PR descriptions, review threads, commit messages, `git log`, `.github/` workflow contents, or `docs/` files in the gathered results. What we do have is the `CHANGELOG.md`, two searches for the literal patterns `deprecat|migrat|remov|breaking|upgrade|planned|TODO|FIXME`, and one test file that references PR #42.

From that, the conclusion is: **none of the named PRs (#42, #17, #14, #12, #13, #8) carries an explicit deprecation, migration, or planned-removal note in the repository text.** They are all *feature/fix* PRs whose only trace is a one-line entry in `CHANGELOG.md`. The migration-adjacent text that *does* exist in the repo is not tied to any of them.

## What the observed references actually say

| Ref | File / line | Release | Entry |
|---|---|---|---|
| **PR #42** (issue #38) | `CHANGELOG.md:10` | 0.18.0 | Access tags (`access_tags`) for data source provenance filtering (RBAC) |
| **PR #42** | `tests/test_report_gated.py:83,89` | — | `"retract_reason": "Fixed in PR #42"`; asserted to survive into the gated report output |
| **PR #17** (issue #16) | `CHANGELOG.md:33` | 0.16.0 | Import-agent: moved active premise from antecedent to outlist so per-belief retraction works independently |
| **PR #14** (issue #11) | `CHANGELOG.md:51` | 0.14.0 | Outlist/supersession preserved during import-agent |
| **PR #12** (issue #9) | `CHANGELOG.md:53` | 0.14.0 | Propagation runs after import-agent to fix truth values |
| **(issue) #12** | `CHANGELOG.md:54` | 0.14.0 | `recompute_all` uses fixpoint iteration with iteration cap |
| **PR #13** (issue #10) | `CHANGELOG.md:55` | 0.14.0 | Backtick-wrapped IDs stripped in derive format parser |
| **#8** | `CHANGELOG.md:60` | 0.13.0 | GitHub Actions CI workflow for running tests on push and PR |
| Earlier: **#7** | `CHANGELOG.md:64` | 0.13.0 | Retract/assert cascade output split into "Went OUT" / "Went IN" |
| Earlier: **#6** | `CHANGELOG.md:65` | 0.13.0 | Deduplicate: rewrite dependents' justifications when retracting duplicates |
| Earlier: **#5** | `CHANGELOG.md:66` | 0.13.0 | Accept/derive guards against re-introducing retracted beliefs under variant IDs |
| Earlier: **#3** | `CHANGELOG.md` (0.4.0) | 0.4.0 | `supersede` command (outlist mechanism) |
| Earlier: **#2** | `CHANGELOG.md` (0.4.0) | 0.4.0 | Repos as first-class citizens with SQLite table |
| Earlier: **#1** | `CHANGELOG.md` (0.4.0) | 0.4.0 | `--reason` flag on `retract` with audit trail |

Two clarifications the reader should carry forward:

1. **`#12` is ambiguous.** Line 53 refers to *PR #12* fixing *issue #9* (propagation after import-agent). Line 54 (`recompute_all` fixpoint) is *issue* #12, not the same thing. If your audit needs PR #12's actual diff, you need GitHub, not this file.
2. **`#8` is written as just `(#8)`** in `CHANGELOG.md:60`, with no separate `PR #8` token, unlike `(#16, PR #17)`, `(#11, PR #14)`, etc. It is likely an issue whose (same-numbered) PR landed the workflow, but the changelog does not confirm it.

## Where the *real* deprecation/migration/removal signals live (and where they don't map to these PRs)

The searches surfaced several hits, but none are deprecation notices attached to the target PRs:

- **`SKILL.md:127`** — "**Use this to migrate research registries from `beliefs` to `reasons`.** After import, retraction cascades work…" This is a *data migration facility* (a CLI import path), **not** a deprecation warning, and it is not tied to any PR number.
- **`SKILL.md:109`** — "`reasons assert` alone is NOT sufficient… it marks the node IN but doesn't remove the SL justification" — usage caveat, not a deprecation.
- **`reasons/import_agent.py:470–510`** — `beliefs_removed` counter and `removed_ids = local_agent_ids - remote_ids`. This is *sync reconciliation* ("Beliefs removed from remote -> retracted", line 576), not planned removal of an API.
- **`reasons/network.py:704`** — `def remove_justification(...)`. A runtime mutator, not a deprecation.
- **`reasons/api.py:1034–1038`** — `remove_tags`: on PostgreSQL the function raises `NotImplementedError("remove_tags is not supported with PostgreSQL yet")`. The "yet" is the only *planned-implementation* hint in the whole search, and it belongs to the PR #42 feature line (access tags), not to a deprecation.
- **`CHANGELOG.md:117`** — "FTS5 full-text search upgrade" — an upgrade, not a removal.
- **`CHANGELOG.md`, 0.3.0 "Changed" section** — "Renamed from `rms` to `reasons` (CLI, library, package)… Published to PyPI as `ftl-reasons`." **This is the single clearest breaking-change / migration note in the repository**, but it predates every referenced PR and is not tied to one.

Nothing in the ~326 Python-pattern matches or the 5 Markdown matches describes a deprecated symbol, a removed command, a migration step owned by one of the target PRs, or a `TODO`/`FIXME` for a planned removal.

## What is missing (so the audit is blocked on retrieval, not on reasoning)

- **PR bodies, review comments, and linked issues** for #42, #17, #14, #12, #13, #8 — none were fetched.
- **`git log` / merge commit messages / `Co-authored-by` trailers** — none were fetched.
- **`.github/workflows/*.yml`** — the artifact produced by #8 is not in the observations, so we cannot check for `continue-on-error` deprecations, runner-image pins, or action-version bump notes.
- **A `docs/`, `MIGRATION.md`, `UPGRADING.md`, or `DEPRECATED.md`** — not searched.
- **`pyproject.toml`** — not searched; this is where a `deprecation`/`removal` policy or version pin for removed extras would usually live.
- **Note:** Keep a Changelog defines a `### Deprecated` and `### Removed` heading. Across 0.1.0 → 0.18.0, neither heading appears in `CHANGELOG.md`. That absence is itself evidence that this project has not formally advertised a deprecation through its changelog — a finding worth stating explicitly to your reviewer.

## Topics to Explore

- [file] `CHANGELOG.md` — Confirms every named PR resolves to a one-line feature/fix entry; no `### Deprecated` or `### Removed` heading appears from 0.1.0–0.18.0, except the 0.3.0 `rms`→`reasons` rename under `### Changed`.
- [file] `tests/test_report_gated.py` — Lines 83 and 89 embed `"Fixed in PR #42"` literally as a `retract_reason`, the only in-code reference to any target PR; shows PR provenance is preserved through the gated-report path.
- [function] `reasons/api.py:remove_tags` — Raises `NotImplementedError("remove_tags is not supported with PostgreSQL yet")` at line 1038; the sole explicit "not done yet" marker tied to the PR #42 feature area.
- [repo] `github-pr-descriptions` — Fetch PR #42/#17/#14/#12/#13/#8 body + comments; the deprecation/migration discussion, if any, lives there, not in the tree.
- [general] `postgres-parity-backlog` — Only `remove_tags` is gated behind PostgreSQL in the searches; worth checking whether other `api.py` functions have the same `NotImplementedError` pattern, i.e., an undocumented removal/parity plan.

## Beliefs

- `changelog-has-no-deprecated-or-removed-sections` — `CHANGELOG.md` follows Keep a Changelog (line 3) but across the 0.1.0–0.18.0 entries contains no `### Deprecated` or `### Removed` heading; the only breaking-change note is the 0.3.0 `rms`→`reasons` rename under `### Changed`.
- `pr-42-is-referenced-in-test-report-gated` — `tests/test_report_gated.py:83` and `:89` use `"Fixed in PR #42"` as a literal `retract_reason` and assert it appears in the gated report output.
- `remove-tags-rejects-postgres-with-not-implemented` — `reasons/api.py:1038` raises `NotImplementedError("remove_tags is not supported with PostgreSQL yet")`, the only explicit "not yet" backlog marker in the searched Python.
- `pr-17-moved-active-premise-to-outlist` — `CHANGELOG.md:33` records that PR #17 (issue #16) moved the active premise from antecedent to outlist so per-belief retraction works independently.
- `import-agent-tracks-removals-via-beliefs-removed-counter` — `reasons/import_agent.py:470–510` computes `removed_ids = local_agent_ids - remote_ids` and reports them as `beliefs_removed`, distinguishing sync reconciliation from deprecation.
