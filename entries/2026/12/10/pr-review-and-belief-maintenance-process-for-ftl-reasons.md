# PR Review and Belief Maintenance Process for ftl-reasons

**Date:** 2026-12-10
**Time:** 14:16

## Overview

This session established a complete end-to-end pipeline for evaluating contributor PRs on benthomasson/ftl-reasons and maintaining the expert knowledge base (~190 beliefs) in ftl-reasons-expert. The pipeline extends the automated stages documented in [the pipeline entry](../pr-review-pipeline-for-ftl-reasons.md) with human evaluation, merge decisions, and belief updates.

## The Full Pipeline

### Automated stages (run by another agent)

1. **Rebase** — `reasonsforge code rebase` to isolate each PR's diff
2. **Agentic belief search** — `reasonsforge code beliefs` selects 10-25 relevant beliefs and posts them as a PR comment
3. **Container code review** — DeepSeek V4.1 Flash reviews the diff against the belief database, producing PASS/CONCERN/BLOCK verdicts per section

### Human evaluation stages (this session)

4. **Fetch and cross-reference** — Read the review comment and belief citations via `gh api`. Verify every cited belief ID against the knowledge base using `reasonsforge show`. Assess whether each belief is genuinely relevant to the PR's changes.
5. **Evaluate PR value** — Decide whether the PR is worth merging before touching any beliefs. Read the diff, understand the change, check for bugs found by the review.
6. **File follow-up issues** — For bugs found during review that aren't merge-blockers, file issues on the target repo.
7. **Merge and update beliefs** — After merge, supersede/retract/add beliefs to reflect the new codebase state. Always export afterward.

## Belief Citation Accuracy

Across the reviews checked in this session:

| PR | Beliefs cited | Valid IDs | Hallucination rate |
|----|--------------|-----------|-------------------|
| #343 | 15 | 15 | 0% |
| #344 | 24 | 24 | 0% |
| #345 | (combined with #344 review) | — | 0% |

Earlier sessions observed much higher hallucination rates (32-84%) before the compound-ref fix was deployed. The current pipeline with agentic search and compound refs produces reliable citations.

## Belief Change Techniques

Three operations, each for a different situation:

**Supersede** (`reasonsforge supersede old-id --id new-id --text "..."`) — when the concept still exists but the details changed. The old belief goes OUT and the new one goes IN with a succession link. Example: `check-stale-is-read-only` → `check-stale-mutates-metadata-for-lines-hash` after PR #344 made check_stale store pinned_lines_hash.

**Retract** (`reasonsforge retract id --reason "..."`) — when the concept itself is gone. Example: `parse-diff-hunks-is-only-unified-diff-parser` after PR #344 added a second parser.

**Add** (`reasonsforge add id "text"`) — for genuinely new behaviors not covered by any existing belief. Used sparingly — beliefs added outside the full code-expert pipeline lack provenance (no entry, no source hash, no pin). Important ideas will be rediscovered by the walk-commits cycle.

**Decision framework:** Supersede when the concept evolved. Retract when it's invalidated. Add only what can't be derived by reading the current code.

## Accuracy Philosophy

"We throw out 12% of good ideas that fail review so we can have 98% correct ideas left in the knowledge base."

The cost of an incorrect belief propagating through the network (via justification chains and derivations) is higher than losing a correct idea that can be rediscovered. This means:
- Verify every belief ID before acting on a review's suggestions
- Omit rationales rather than validating them — rationales help agents look up beliefs but aren't worth the validation cost
- When review suggestions overlap with changes already made under different IDs, triage rather than duplicate

## Session Stats

- **3 PRs merged** with belief updates: #343, #344, #345
- **22 belief changes total**: 20 supersedes, 3 retracts, 5 adds (some overlap with pre-session work)
- **1 PR reviewed in depth**: #346 (core TMS engine rewrite — propagation, retraction, assert semantics)
- **1 PR reviewed**: #374 (CI improvements — found missing test target)
- **2 issues filed**: #373 (CI skipped tests), #375 (README check-quotes delimiter drift)
- **0% hallucination** on all belief citations verified in this session

## Key Observations

**Batch processing requires dedup.** Reviews for later PRs in a stacked series often cover earlier PRs' changes too (the branch includes cumulative commits). The PR #345 review covered PRs #343-345 combined. Triage against completed work before acting on suggestions.

**Container reviews find real bugs.** The check-quotes delimiter drift in README (issue #375) was caught by the container review's belief compliance check against `check-quotes-checks-typographic-and-straight-quote-delimiters`. The latent SCC ordering bug in PR #346's `_relabel` was found by tracing the control flow against the new code.

**The review model (DeepSeek V4.1 Flash) is thorough but has blind spots.** It consistently flags README test count drift (a real but minor issue). It traces code paths carefully and identifies PG backend parity gaps. It doesn't always distinguish between bugs in the PR and pre-existing issues.
