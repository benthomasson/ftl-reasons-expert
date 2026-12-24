---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Evaluate whether cascading updates issue one query per changed node or batch changed IDs into a single GIN-backed query.

# Does the cascade issue one query per changed node, or batch changed IDs into a single GIN-backed query?

## Short answer

**The observations don't contain the code that decides this.** The Postgres cascade engine — `PgApi._propagate` and `PgApi._find_dependents` — lives in `reasons/pg.py` beyond the two 400-line chunks that were read (the file is 3,738 lines; we've seen lines 1–800). What we *can* establish:

1. GIN indexes on the dependent-lookup columns exist, so the schema anticipates index-accelerated dependent discovery in SQL.
2. The **what-if impact path is demonstrably per-node** (in fact, worse than N+1).
3. Exactly **one batched query is visible, and it's a primary-key fetch**, not a GIN lookup.
4. Every observed call to `_find_dependents` passes a **single-element list**, even though the signature accepts a batch — weak evidence the batch parameter is under-used.

## The GIN indexes are purpose-built for dependent lookup

In the `INDEXES` block of `reasons/pg.py` (~lines 74–83, executed by `init_db`):

```sql
CREATE INDEX IF NOT EXISTS idx_rms_justifications_antecedents ON rms_justifications USING gin(antecedents);
CREATE INDEX IF NOT EXISTS idx_rms_justifications_outlist ON rms_justifications USING gin(outlist);
```

`antecedents` and `outlist` are JSONB arrays of node IDs (see the `rms_justifications` DDL in the `SCHEMA` block). A GIN index on a JSONB array supports the `?` (contains element), `?|` (contains any of array), and `@>` (contains) operators — precisely what a dependent lookup needs, whether issued per-node (`antecedents ? %s`) or batched across a frontier (`antecedents ?| %s::text[]`). So the schema is compatible with **both** designs; the index proves the *intent* to do discovery in SQL, but not which query shape the code uses.

> ⚠️ Note on the observations: `locate_gin_index_usage`, `locate_dependents_handling`, and `locate_batch_vs_loop_query_patterns` all reported 0 matches, yet the read chunks plainly contain `USING gin(...)`, `_find_dependents`, and `id = ANY(%s)`. Those searches are false negatives (likely regex-escaping or scoping failures in the tooling). Trust the direct file reads, not the zero-match greps.

## The observed cascade call graph

Every mutating entry point flips **one seed node** and calls `self._propagate(cur, node_id)` with a single ID:

- `retract_node` (~line 355): `UPDATE` seed to `OUT`, then `went_out, went_in = self._propagate(cur, node_id)`
- `assert_node` (line 401): same, to `IN`
- `add_justification` (~line 300): on truth change, same, then accumulates `changed.extend(went_out)` / `changed.extend(went_in)`

`_propagate` returns Python lists, so the *result* is materialized in application code; how many queries it issued to produce that result is invisible in the observed chunks.

## Where per-node querying is confirmed

The what-if simulation path (chunk 401–800) shows the per-node pattern explicitly. `_collect_what_if_results` (~line 515):

```python
for nid in changed:
    ...
    depth = self._cascade_depth_pg(cur, nid, source_id)
    dep_count = len(self._find_dependents(cur, [nid]))
```

One `_find_dependents` call per changed node — wrapped in a single-element list. Worse, `_cascade_depth_pg` (~line 547) is a BFS that calls `self._find_dependents(cur, [current_id])` once **per visited node**, and it runs once per changed node from the loop above. Impact analysis for a cascade of C changed nodes is O(C × visited) dependent-lookup calls. `show_node` (~line 690s) also calls `_find_dependents` with one ID.

## Where batching is confirmed (but not GIN-backed)

The only batched statement observed is in `_collect_what_if_results` (~line 524):

```python
"SELECT id, text, truth_value FROM rms_nodes "
"WHERE domain_id = %s AND id = ANY(%s)",
(pid, list(changed)),
```

So the codebase knows the `= ANY(list)` idiom — but applies it to a primary-key fetch of the changed set, not to GIN-backed dependent discovery.

## The two functions that decide the question are unread

- **`PgApi._find_dependents(cur, ids)`** — the plural, list-taking signature suggests it *can* batch (e.g., compile `antecedents ?| %s::text[]` in one statement). But no observed caller passes more than one ID.
- **`PgApi._propagate(cur, node_id)`** — the mainline cascade loop. Whether it walks flipped nodes one at a time (per-node discovery + per-node `UPDATE` + per-node recompute) or processes whole frontions per iteration is entirely unknown.

Also unseen: `_compute_truth(cur, node_id)`, already called per-node in `_add_node_raw`. If `_propagate` recomputes truth per affected node the same way, the cascade has per-node query costs on the recompute side *regardless* of how discovery is batched. Stylistically, everything observed in pg.py is row-by-row inside one transaction (per-justification INSERTs, per-action `_log`) — suggestive of per-node cascade queries, but that's inference, not evidence.

## The SQLite backend is out of scope for this question

GIN indexes are Postgres-only. In the SQLite path, cascades run **in memory** on `Network` (`reasons/network.py:907` — "Iterates to a fixpoint so cascading changes propagate…") using a per-node `dependents` reverse index (see `tests/test_dependents_integrity.py`, which exercises `_rebuild_dependents`/`verify_dependents` and `node.dependents` sets). Persistence is `storage.py:save()`, which DELETEs and re-INSERTs every row. No per-node SQL occurs during SQLite propagation — a completely different cost model (O(total nodes) writes per save).

## What would settle it

Read `pg.py` past line 800 and look for: (1) the body of `_propagate` — count `execute()` calls per iteration; (2) the SQL in `_find_dependents` — `?` with a scalar (per-node) vs `?|`/`@>`/OR-chains over the `ids` list (batched); (3) whether flipped truth values are persisted with one `UPDATE` per node or a set-based update.

---

## Topics to Explore

- [function] `reasons/pg.py:_propagate` — The unseen mainline cascade engine; counting its `execute()` calls per iteration directly answers the per-node vs. batched question.
- [function] `reasons/pg.py:_find_dependents` — The dependent-lookup primitive; its SQL reveals which JSONB operators hit the antecedents/outlist GIN indexes and whether the `ids` list is compiled into one statement.
- [file] `reasons/network.py` — The in-memory fixpoint cascade (~line 907) and `dependents` reverse index; the semantic reference implementation the Postgres path must replicate.
- [function] `reasons/pg.py:_compute_truth` — Whether per-node truth recomputation during a cascade also issues row-by-row queries, capping the benefit of batched discovery.
- [general] `jsonb-gin-query-shapes` — How `?`, `?|`, and `@>` map onto GIN indexes for JSONB arrays, and the round-trip vs. selectivity tradeoffs between per-node and frontier-batched dependent queries.

## Beliefs

- `pg-indexes-enable-gin-dependent-lookups` — The `INDEXES` block in reasons/pg.py builds GIN indexes on `rms_justifications.antecedents` and `rms_justifications.outlist`, so dependent discovery can be index-accelerated in SQL.
- `what-if-analysis-queries-per-changed-node` — pg.py's `_collect_what_if_results` calls `_cascade_depth_pg` and `_find_dependents(cur, [nid])` once per changed node, and `_cascade_depth_pg` itself calls `_find_dependents` once per BFS-visited node.
- `changed-node-fetch-batches-via-any` — The only batched query observed in the Postgres cascade path is `_collect_what_if_results`'s `id = ANY(%s)` fetch, which uses the primary key rather than the GIN indexes.
- `pg-mutations-are-single-transaction-cascades` — `retract_node`, `assert_node`, and `add_justification` each flip one seed node, call `_propagate(cur, node_id)` with that single ID, and commit once per operation (pg.py's docstring: "no full-network load/save").
- `sqlite-cascades-run-in-memory-before-full-rewrite` — The SQLite backend computes cascades on the in-memory `Network` via per-node `dependents` sets and persists through storage.py's `save()`, which rewrites every table.
