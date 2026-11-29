---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Diff: tests/test_api.py (18d3bbcf)

## Step 1: Relevance Check

The diff is still relevant. The added tests (`test_strategy_newest` at line 626, `test_strategy_newest_keeps_ours_when_newer` at line 641) are present in the current file, as confirmed by the caller analysis. The underlying `merge_networks` implementation still contains the `"newest"` branch comparing `updated_at` timestamps of ours vs. theirs.

## Step 2: Extraction

### What the change reveals

The commit addresses a review gap: prior merge-strategy tests only covered `ours` and `theirs`, leaving `newest` — which is the only *data-dependent* strategy (its outcome is determined by timestamps rather than a fixed flag) — untested. The added tests exercise both branches of the comparison: theirs-newer and ours-newer.

Note the structure of both tests: they mutate **both** `text` and `updated_at` on the exported node. This is significant because the conflict-detection loop only diffs `text`, `truth_value`, `justifications`, and `metadata` — `updated_at` is *not* a conflict field by itself. So the tests rely on a text difference to make the node a conflict, while using `updated_at` solely as the tiebreaker input. A consequence: the "ours newer" case is achieved by setting theirs' `updated_at` to `2000-01-01`, i.e., it relies on the local node's `updated_at` being a real, current timestamp produced by `add_node`.

The comparison in `merge_networks` is a plain string comparison of ISO-8601 timestamps, with `theirs_ts > ours_ts` required to pick theirs — so ties (including empty/missing timestamps on both sides) default to keeping ours.

### Belief Maintenance Signals

- A belief like "merge strategy coverage includes ours/theirs strategies" should be updated to include `newest` in both directions.
- Any belief asserting `updated_at` is part of conflict-detection fields would be wrong — the tests demonstrate it is only a resolution input.
- A belief that "newest strategy is untested" is now invalidated.

## Beliefs

- `newest-strategy-compares-updated-at-lexicographically` — The `newest` merge strategy resolves conflicts by string-comparing `ours.updated_at` vs `theirs.updated_at`, keeping theirs only when `theirs_ts > ours_ts` and otherwise keeping ours (ties and missing timestamps favor ours).
- `updated-at-is-not-a-conflict-detection-field` — A differing `updated_at` alone does not create a merge conflict; conflicts are detected only on `text`, `truth_value`, `justifications`, and `metadata`, while `updated_at` is used solely as the tiebreaker for the `newest` strategy.
- `merge-result-counters-partition-resolved-conflicts` — `merge_networks` reports `resolved` alongside mutually exclusive `kept_ours` / `kept_theirs` counters, so the tests assert `resolved == 1` together with exactly one of the keep counters.
- `add-node-populates-updated-at-for-newest-comparisons` — The `add_node` API sets `updated_at` to a real current timestamp, which is what lets the `newest` tests establish an "ours is newer" baseline (theirs backdated to `2000-01-01` and future-dated to `2099-01-01`).
- `newest-strategy-tests-use-export-mutate-reimport-roundtrip` — The tests build "theirs" data by exporting the local network, mutating the node's `text` and `updated_at` in the exported dict, writing it to a temp JSON file, then merging that file back — so both directions of the `newest` branch are exercised end-to-end through the public API.
