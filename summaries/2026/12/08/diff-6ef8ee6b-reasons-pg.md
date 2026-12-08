---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/pg.py (6ef8ee6b)

## Step 1: Relevance Check

The diff **is still relevant**. The current `reasons/pg.py` `compact()` method (lines ~1860–1875, visible in `pg_compact_full_source`) still contains the exact post-change code: the new comment block ("Fetch nogoods; as in the SQLite path, hide a nogood that names a node left out above...") and the line `filter_nogoods = visible_to is not None or not include_out`, followed by the guard `if filter_nogoods and not all(n in visible_ids for n in nodes): continue`. The change and its effects are live in the current code.

## Explanation

The commit fixes a **backend parity bug** in the PostgreSQL `compact()` path:

- The SQLite path in `api.compact()` (see `api_compact_definition`) filters `net.nogoods` down to those whose nodes all survive into `filtered.nodes`, and this filtering kicks in whenever `visible_to is not None or not include_out`. So with default `include_out=False`, a nogood naming an OUT node is dropped, since that node never makes it into the filtered network.
- The PG path only applied the equivalent check when `visible_to` was provided. With `include_out=False` and no `visible_to`, OUT nodes were skipped from `all_nodes`, but nogoods referencing them were still emitted — producing a summary line that names a node the summary itself omitted (a dangling/retracted reference).
- The fix introduces `filter_nogoods = visible_to is not None or not include_out`, matching the SQLite gating condition exactly, and applies the `all(n in visible_ids)` check under that flag.

Net effect: the invariant "every nogood shown in compact output references only nodes present in the compact output" now holds on both backends, and `include_out=True` with no `visible_to` remains the one configuration where unfiltered nogoods may be shown (consistent with showing OUT nodes).

## Beliefs

- `pg-compact-hides-nogoods-with-excluded-nodes` — PG `compact()` drops any nogood containing a node absent from `visible_ids`, where `visible_ids` is the post-filter set of nodes (OUT excluded when `include_out=False`, inaccessible excluded when `visible_to` is given).
- `pg-compact-nogood-filter-matches-sqlite` — The PG nogood-filter gating condition `visible_to is not None or not include_out` is deliberately identical to the SQLite path's `needs_filter` in `api.compact()`, preserving cross-backend output parity.
- `include-out-controls-nogood-visibility` — `include_out` affects both OUT-node display and nogood filtering in PG compact: with `include_out=True` and no `visible_to`, no nogood filtering occurs; with `include_out=False`, nogoods naming OUT nodes are hidden.
- `pg-compact-nogoods-reference-only-visible-nodes` — Every nogood emitted by PG `compact()` is guaranteed to have all its node IDs present in the emitted node set, preventing summaries from naming retracted/omitted nodes.
- `pg-compact-fix-prevents-dangling-nogood-references` — The bug being fixed was that PG compact previously emitted nogoods naming OUT nodes that the summary had itself omitted (only reproducible when `visible_to` was unset and `include_out` was False).

## Belief Maintenance Signals

- `pg-compact-filters-nogoods-only-when-visible-to-given` — If such a belief exists, it is now **invalid**: the filter is applied whenever `visible_to is not None OR not include_out`, not only when `visible_to` is supplied.
- `include-out-only-affects-node-display` — If a belief asserts that `include_out` solely governs OUT node inclusion (and never nogood selection) in PG compact, it must be updated: `include_out=False` now also suppresses nogoods referencing OUT nodes.
- `sqlite-pg-compact-output-parity` — Any belief about SQLite/PG compact parity should be strengthened: nogood filtering semantics are now aligned across backends (previously a divergence point).
