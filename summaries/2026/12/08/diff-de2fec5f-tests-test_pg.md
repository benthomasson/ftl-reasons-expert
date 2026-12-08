---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: tests/test_pg.py (de2fec5f)

## Step 1: Relevance Check

The diff **is still relevant**. Comparing the diff against the current `tests/test_pg.py`:

- `test_compact_out_nodes` now calls `pg_api.compact(include_out=True)` — present.
- `test_compact_default_excludes_out_nodes` exists as a new test — present (asserting active shown, retracted omitted, no `OUT (retracted)` section).
- `test_compact_nogoods` calls `pg_api.compact(budget=5000, include_out=True)` — present.
- `test_compact_nogoods_filtered_by_visible_to` passes `include_out=True` on both calls with the explanatory comment — present.

The current file also contains additional related tests (`test_compact_default_hides_nogood_with_out_node`) consistent with the same invariant. The effects of this change are visible and not superseded.

## Step 2: Beliefs

The commit resolves a mismatch between a default that was introduced in the PG backend (`include_out=False` for `compact()`) and older tests that still assumed OUT nodes were included. The key design facts are that `compact()` excludes OUT nodes by default, and that nogood display is contingent on all of a nogood's nodes being present — so a nogood whose recording retracted one of its nodes becomes invisible unless OUT nodes are included.

## Beliefs

- `compact-defaults-to-excluding-out-nodes` — `compact()` defaults `include_out=False`, so OUT (retracted) nodes are omitted from the summary unless the caller opts in; this default is asserted for the PG backend by `test_compact_default_excludes_out_nodes`.
- `compact-nogood-display-requires-all-nodes-present` — A nogood appears in compact output only when all of its nodes are in the emitted node set; filtering out any node of a nogood (e.g., an OUT node) suppresses the nogood entirely.
- `recording-nogood-can-retract-a-node` — `add_nogood` may retract one of its constituent nodes during backtracking, so tests that expect to see a nogood must pass `include_out=True` to keep that retracted node visible.
- `include-out-opt-in-produces-out-section` — Passing `include_out=True` to `compact()` emits the `## OUT (retracted)` section including retract reasons such as `obsolete`.
- `compact-names-only-honors-include-out` — In `compact()`'s `names-only` format, `include_out` maps to `status_filter = None if include_out else "IN"`, so the default restricts the names list to IN nodes.

## Belief Maintenance Signals

- `compact-includes-out-nodes-by-default` (hypothetical prior belief) — Invalidated; `include_out` on the PG `compact()` defaults to `False`, so any belief asserting OUT nodes are included by default is now wrong.
- `test-compact-nogoods-reads-with-default-compact` (hypothetical prior belief) — The `test_compact_nogoods` and `test_compact_nogoods_filtered_by_visible_to` tests now pass `include_out=True`; a belief describing these tests as exercising the default compact call should be updated to reflect the explicit opt-in and the nogood/retraction reasoning.
- No existing indexed beliefs were found via search for `compact include_out OUT nodes retracted nogoods`; the signals above describe the class of beliefs that would need revisiting if they exist.
