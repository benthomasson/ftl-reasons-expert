---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Read full issue bodies (not just branch names) for issues 171–210 and any vocabulary-related ticket, since branch names alone are insufficient.

# Reading Full Issue Bodies vs. Relying on Branch Names

## What the instruction is actually asking for

This is a **research/verification directive**, not a code-change directive. It says: when reconstructing the intent behind issues **171–210** plus **any ticket touching vocabulary**, do not infer the work from the branch name — open the issue and read the body. The claim embedded in the instruction is that branch names are a lossy encoding of intent.

For this repo, that's easy to justify. A branch name can only carry a slug and (at best) one number, e.g. `171-fix-import`. It cannot carry:

- acceptance criteria and reviewer-agreed scope,
- the discussion that decided *against* an approach,
- a rename table (old term → new term → symbol → CLI flag → DB column),
- linked/dependent tickets (a ticket in the 171–210 band may be blocked by, or supersede, an earlier one),
- the distinction between a proposal that was rejected and one that shipped.

**Why this matters especially for "vocabulary" tickets:** `CLAUDE.md` (99 lines) contains a de-facto glossary in its `## Key Concepts` section — *Node, Premise, Justification, Outlist, Retraction cascade, Restoration, Nogood, Backtracking, Challenge/Defend, Summary nodes*. A vocabulary ticket proposes changing exactly these words. The branch name `rename-nogood` conveys none of the following, all of which the body would: which identifiers change, whether a compat alias is kept, whether persisted JSON keys migrate, whether the CLI flag text changes. The repo has a precedent that proves the point: `CHANGELOG.md` 0.3.0 records the `rms` → `reasons` rename as touching CLI, library, *and* package name, published to PyPI as `ftl-reasons`, and `CLAUDE.md` documents a surviving `reasons_lib/` backwards-compat shim that re-exports from `reasons/`. A branch called `rms-rename` would tell you none of that.

## What the observations actually establish

| Probe | Pattern / scope | Result |
|---|---|---|
| `issue_number_references_in_docs` | `\b#?(17[1-9]\|18[0-9]\|19[0-9]\|20[0-9]\|210)\b` | **0 matches** |
| `issue_number_references_in_code` | `(issue\|ticket\|#)[ _-]?(17[1-9]\|…\|210)\b` | **0 matches** |
| `vocabulary_terms_in_code` | `vocab\|vocabulary\|glossary\|terminology` | **0 matches** |
| `vocabulary_terms_in_docs` | same | **0 matches** |
| `issue_body_or_branch_process_mentions` | `branch name\|issue body\|issue bodies\|full issue\|ticket` | **0 matches** |

Meanwhile the two documents that *do* carry ticket provenance:

- `CHANGELOG.md` — 140 lines total (whole file returned). The most recent section, `## [0.18.0] - 2026-04-25`, cites **#38 and PR #42**. That is the **highest** issue number anywhere in the changelog; every other citation is in the #1–#17 range (`#16, PR #17`; `#11, PR #14`; `#9, PR #12`; `#12`; `#10, PR #13`; `#8`; `#7`; `#6`; `#5`; `#3`; `#1`; `#2`).
- `CLAUDE.md` — 99 lines, zero ticket references at all. It ends with a `## Running Tests` block asserting **211 tests** and a `## Design Decisions` list.

So: **nothing in the committed tree mentions 171–210, and nothing in the committed tree discusses vocabulary/terminology as such.** Absence of textual references is not proof the tickets don't exist — it proves that if they exist, their content lives only in the remote issue tracker (`gh`) and/or in branch/PR titles. That is precisely the failure mode the instruction is designed to prevent. A history reconstructed from branch names is the only history this repository currently has for that band, and it is un-auditable from the repo alone.

## Traps to avoid when executing this

1. **Do not treat the zero-match result as "these tickets don't exist."** The greps scanned docs and code; issue bodies are not stored in the repo. The data source is missing, not the tickets.
2. **False positives from the test count.** `CLAUDE.md` states "211 tests." A sloppy grep for `21[01]` will hit that line and masquerade as an issue reference. The word-boundary pattern above correctly excluded it — keep the boundaries.
3. **Two different counting schemes.** `CHANGELOG.md` mixes `#NN` (issues) with `PR #NN` (pull requests) in the same clause, e.g. `(#38, PR #42)` and `(#16, PR #17)`. When you read 171–210, confirm whether a number is an issue or a PR before attributing intent; a PR body often just restates the branch.
4. **Version/date drift.** The changelog's newest entry is dated 2026-04-25 and versioned 0.18.0, while `CLAUDE.md` claims 211 tests and documents commands (`check-integrity`, `backfill-hashes`, `merkle.py`) that never appear in `CHANGELOG.md`. If any ticket in 171–210 shipped a Merkle or integrity feature, the changelog is already out of sync — another reason to read bodies rather than titles.

## What is missing to actually complete the task

The observations give **no** access to the issue corpus. To satisfy the instruction you need, outside this snapshot:

- the issue list and bodies for the 171–210 range (e.g. `gh issue list --state all --limit 200 --json number,title,body,labels` then filter to 171–210),
- the branch list for cross-referencing (`gh api repos/{owner}/{repo}/branches` or `git ls-remote --heads`), so you can prove which branch maps to which issue,
- a label/term search for the vocabulary ticket (search `vocabulary`, `glossary`, `terminology`, `rename`, `naming` across all states — the ticket may be older than 171 and still open),
- the unread `.claude/skills/reasons/SKILL.md`, which is the most plausible in-repo home for canonical term definitions and would be the artifact any vocabulary ticket must update.

## Topics to Explore
- [file] `CHANGELOG.md` — 140 lines of issue-linked history; the #1–#42 citation cluster is the ground truth for how tickets map to shipped behavior
- [file] `.claude/skills/reasons/SKILL.md` — Unread; likely holds the canonical vocabulary exercised by CLI/LLM consumers and therefore the file a vocabulary ticket would rewrite
- [file] `CLAUDE.md` — The `## Key Concepts` block is the repo's only glossary; the `rms`→`reasons` rationale and `reasons_lib/` shim show what a term change costs
- [general] `gh-issue-body-harvest-171-210` — Fetch and diff issues 171–210 against their branch names to measure how much intent branch slugs drop
- [general] `vocabulary-rename-precedent` — Trace the 0.3.0 `rms`→`reasons` rename (library, CLI, PyPI name, compat shim) as the template for scoping any new terminology ticket

## Beliefs
- `no-issue-refs-171-210-in-committed-files` — Both the docs grep and the code grep for issue numbers 171–210 return zero matches.
- `changelog-highest-cited-issue-is-38` — The maximum issue number cited in `CHANGELOG.md` is #38, appearing with PR #42 in the 0.18.0 section.
- `vocabulary-terms-absent-from-tracked-files` — The pattern `vocab|vocabulary|glossary|terminology` matches zero times in both code and docs.
- `claude-md-contains-sole-glossary` — The only terminology documentation in the repo is the `## Key Concepts` list in `CLAUDE.md`.
- `rms-rename-requires-compat-shim` — The `rms`→`reasons` rename is preserved for callers by the `reasons_lib/` shim, which re-exports from `reasons/`.
- `claude-md-claims-211-tests` — `CLAUDE.md` asserts 211 tests, a numeric string that risks false-positive matches against the 171–210 issue range.
