---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Diff: tests/test_api.py (2524d7e5)

## Relevance Check

The diff modifies `tests/test_api.py` by adding `TestGetStats` and `TestListNogoods` test classes. The observations confirm:
- `reasons/api.py` still contains the `get_stats` function (lines 870–939)
- `reasons/api.py` still contains the `list_nogoods` function (lines 3743–3761)
- `tests/test_api.py` still exists and is 2348 lines (consistent with the additions)

The changed code and its effects are still visible in the current codebase. **The diff is relevant.** Proceeding to extract beliefs.

## Analysis

The commit adds regression tests for two previously-untested API surface areas: `get_stats` and `list_nogoods`. What the tests reveal about design intent:

1. **`get_stats` is a lightweight SQL-only aggregator.** Its source confirms it uses direct SQL queries ("no full network load") rather than loading the network object. The tests lock in the exact return-schema (`total`, `in_count`, `out_count`, `premise_count`, `derived_count`, `nogood_count`, `blocked_count`, `blocker_count`) — an API contract.

2. **Premise vs. derived is inferred, not stored.** `premise_count` is computed as nodes with no entry in `justifications`; `derived_count = total - premise_count`. Tests confirm 2 premises + 1 derived → `premise_count==2, derived_count==1`.

3. **Retraction leaves rows in place.** After `retract_node("a")` on a 2-node chain, `total` stays 2 while `out_count` becomes 2. So retraction toggles truth values, not row counts — `out_count` is derived from `truth_value != 'IN'`.

4. **Blocked/blocker counts depend on "active" blockers.** A gated node is counted as blocked only when its `outlist_json` is non-empty *and* the node is not IN, and at least one outlist member is currently IN. `blocker_count` counts the *set* of such active blocker IDs (deduped).

5. **`list_nogoods` mirrors the `add_nogood` return shape.** The test asserts entries have `nodes` and `id`; source shows entries carry `id`, `nodes`, `discovered`, `resolution`. Unlike `get_stats`, `list_nogoods` uses `_with_network` (full load).

6. **`add_nogood` triggers propagation.** The existing `TestAddNogood` asserts `len(result["changed"]) > 0`, meaning adding a nogood over two IN premises immediately retracts something.

## Beliefs

- `get-stats-returns-fixed-schema` — `api.get_stats` always returns a dict with exactly the keys `total`, `in_count`, `out_count`, `premise_count`, `derived_count`, `nogood_count`, `blocked_count`, `blocker_count`, defaulting numeric fields to 0 (empty DB returns all zeros).
- `get-stats-avoids-network-load` — `api.get_stats` computes counts via direct SQLite SQL queries (with `pg_conninfo` dispatching to `_pg_dispatch`) rather than loading the full network, making it a lightweight aggregation path distinct from `list_nogoods`.
- `premise-count-derived-from-justifications` — A node is classified as a premise iff its id does not appear in the `justifications` table; `derived_count` is computed as `total - premise_count`.
- `retraction-preserves-total-row-count` — `retract_node` flips `truth_value` (to OUT) without deleting rows, so `total` is unchanged and `out_count` increases for every affected node.
- `blocked-count-requires-active-in-blocker` — A node counts toward `blocked_count` only when it is not IN, has a non-empty `outlist_json`, and at least one listed blocker is currently IN; `blocker_count` is the size of the deduplicated set of such active blockers.
- `list-nogoods-returns-per-nogood-dicts` — `api.list_nogoods` returns a list (empty `[]` when none) of dicts with `id`, `nodes`, `discovered`, and `resolution` keys, loaded via `_with_network`.

## Belief Maintenance Signals

- `add-nogood-id-format` — If a prior belief held that nogood IDs are arbitrary, the tests confirm the `nogood-<a>-<b>` format (asserted in `TestAddNogood.test_nogood` and indirectly by `TestListNogoods`); beliefs about nogood identity generation should align with `nogood-a-b`.
- `stats-implemented-via-network` — Any belief that network statistics are computed by loading the network object should be revised: `get_stats` deliberately bypasses the network load via SQL, unlike most other read APIs that use `_with_network`.
- There were no existing `reasons_search` beliefs retrieved for stats/nogoods (search found no `reasons.db`), so no directly referenced maintenance signals beyond the above.
