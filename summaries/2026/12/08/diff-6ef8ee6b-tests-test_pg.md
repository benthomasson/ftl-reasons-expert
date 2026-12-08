---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: tests/test_pg.py (6ef8ee6b)

## Relevance Check

The diff is still relevant. The current `tests/test_pg.py` content shows both changed tests in place: `test_compact_nogoods` now calls `pg_api.compact(budget=5000, include_out=True)`, and the new `test_compact_default_hides_nogood_with_out_node` exists asserting "0 nogoods" and absence of "Nogoods" / "nogood-a-b" in default output. The corresponding `PgApi.compact` implementation still contains the `filter_nogoods = visible_to is not None or not include_out` logic described in the commit.

## Beliefs

- `pg-compact-nogood-filter-honors-include-out` — The PG `compact()` nogood filter runs when either `visible_to` is provided *or* `include_out` is False, so nogoods naming OUT nodes are hidden by default just like the SQLite path.
- `pg-compact-matches-sqlite-nogood-visibility` — Both backends implement the same invariant: a nogood is included only if every node it references survives the node-visibility filter applied to the summary; PG previously only enforced this when `visible_to` was given.
- `add-nogood-retracts-a-node` — Recording a nogood via `add_nogood` triggers dependency-directed backtracking that retracts (sets OUT) one of its member nodes, so a freshly added nogood referencing all-IN nodes will reference at least one OUT node afterward.
- `compact-include-out-required-to-see-retracted-nogoods` — Callers must pass `include_out=True` to `compact()` to see nogoods whose member nodes are OUT; the default suite reflects this by updating `test_compact_nogoods`.
- `compact-visible-to-filter-still-requires-include-out` — Even when `visible_to` is supplied, seeing a nogood that references an OUT node (e.g., one that was retracted by recording the nogood) still requires `include_out=True`, as exercised by `test_compact_nogoods_filtered_by_visible_to`.

## Belief Maintenance Signals

- `compact-default-nogood-visibility` — Any existing belief stating that PG `compact()` shows all nogoods regardless of node truth values by default is now wrong; the default hides nogoods that reference OUT nodes unless `include_out=True`.
- `pg-sqlite-compact-parity` — Beliefs claiming the PG path differs from SQLite in default nogood filtering should be updated; the commit aligns PG with the SQLite behavior in `reasons/api.py` `compact`.
