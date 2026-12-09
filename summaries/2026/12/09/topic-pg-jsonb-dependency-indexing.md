---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Explore how GIN indexes on `antecedents` and `outlist` affect dependent lookup performance and the per-node query pattern here.

## How the GIN indexes matter

The schema stores each justification as a row in `rms_justifications`:

- `node_id` is the conclusion being justified.
- `antecedents` is a JSONB array of node IDs that must be IN.
- `outlist` is a JSONB array of node IDs that must be OUT.

So a **dependent lookup** is inherently a reverse lookup: given node `X`, find justifications where `X` appears in `antecedents` or `outlist`. That is not served by the normal `node_id` index.

The two indexes in `reasons/pg.py`:

```sql
CREATE INDEX ... idx_rms_justifications_antecedents
ON rms_justifications USING gin(antecedents);

CREATE INDEX ... idx_rms_justifications_outlist
ON rms_justifications USING gin(outlist);
```

are the right shape for this. Default JSONB GIN indexes support containment/existence operators such as `@>`, `?`, `?|`, and `?&`. A query like:

```sql
SELECT node_id
FROM rms_justifications
WHERE domain_id = %s
  AND (
    antecedents @> jsonb_build_array(%s)
    OR outlist @> jsonb_build_array(%s)
  );
```

can use a bitmap index scan on each GIN index, then combine the results. Without those GIN indexes, every dependent lookup would require scanning `rms_justifications`, which is expensive as the justification table grows.

### Forward vs. reverse access paths

The per-node query pattern likely uses three different access paths:

1. **Forward justifications for a node**  
   `idx_rms_justifications_node ON rms_justifications(node_id, domain_id)` supports queries like “what justifies this node?”

2. **Reverse dependents for a node**  
   `idx_rms_justifications_antecedents` and `idx_rms_justifications_outlist` support queries like “which conclusions mention this node in their antecedents or outlist?”

3. **Node truth-value checks**  
   `rms_nodes` primary key `(id, domain_id)` supports checking whether an antecedent/outlist node is currently IN or OUT.

So the GIN indexes only accelerate the reverse step. They do not help the forward `node_id` lookup, and they do not directly help checking node status.

### Per-node query pattern

`reasons/pg.py` describes `PgApi` as SQL-transaction oriented, with no full-network load/save. That means dependent discovery is likely done on demand as propagation walks the graph:

- For a changed node, find its dependents via the GIN indexes.
- Recompute those dependents.
- If a dependent changes, queue it and repeat.

This is a per-node, or per-frontier, query pattern. The GIN indexes make each reverse lookup cheap, so the per-node pattern is viable. However, the pattern still has N+1-style round-trip cost: many small SQL queries rather than one bulk graph load. For large cascades, batching changed node IDs with `antecedents ?| ARRAY[...] OR outlist ?| ARRAY[...]` could reduce round trips, but that only works if the code is written that way.

### Important caveats

- **The actual SQL is not in the observations.** The observations show the indexes, but not the `PgApi` methods that consume them. `find_dependents_symbol` found no `dependents` definition. So we cannot confirm whether the code uses GIN-compatible operators. If it uses `jsonb_array_elements_text`, casts to `text`, or `LIKE` patterns, the GIN indexes will not be used.
- **`domain_id` is not part of the GIN indexes.** The indexes are global across domains. A reverse query must still filter `domain_id = %s`, and that filter happens after the GIN lookup unless the planner finds another path. Because `rms_nodes` uses composite `(id, domain_id)` and JSONB arrays store only text IDs, the same node ID can exist in multiple domains. If that happens often, the GIN lookup becomes less selective.
- **The in-memory reverse index is different.** `reasons/network.py:_rebuild_dependents` builds `node.dependents` by scanning justifications and registering conclusion IDs on antecedent nodes. That is a full rebuild, not a per-node GIN lookup. The captured snippet shows antecedent registration at line 39; outlist registration is not shown in the excerpt.
- **GIN write cost exists.** Every insert into `rms_justifications` updates both GIN indexes. `_add_node_raw` inserts justification rows, so bulk imports pay index maintenance cost. That is usually acceptable for read-heavy propagation, but it is part of the tradeoff.

## Topics to Explore

- [file] `reasons/pg.py` — Inspect the actual SQL in propagation/retraction methods to verify whether dependent lookup uses `@>`, `?`, or `?|` operators that can use the GIN indexes.
- [function] `reasons/network.py:_rebuild_dependents` — Compare the in-memory reverse-index construction with the PostgreSQL per-node lookup strategy.
- [general] `postgres-jsonb-gin-opclass` — Understand default `jsonb_ops` GIN behavior and which JSONB operators are indexable versus which force sequential scans.
- [general] `per-node-vs-batched-propagation` — Evaluate whether cascading updates issue one query per changed node or batch changed IDs into a single GIN-backed query.
- [general] `multi-tenant-gin-indexing` — Assess whether `domain_id` should be included via `btree_gin` or partial indexes if node IDs are reused across tenants.

## Beliefs

- `gin-indexes-enable-jsonb-containment-dependent-lookups` — The GIN indexes at `reasons/pg.py:85-86` can accelerate reverse-dependency queries that use JSONB containment or existence operators on `antecedents` and `outlist`.
- `dependent-lookup-inverts-node-id` — A dependent lookup must search `antecedents` and `outlist` for a node ID because `rms_justifications.node_id` stores the conclusion, not the dependent.
- `pg-api-docstring-describes-sql-transaction-operations` — `reasons/pg.py` states that each operation is a SQL transaction with no full-network load/save.
- `domain-id-is-not-covered-by-gin-indexes` — The GIN indexes on `antecedents` and `outlist` do not include `domain_id`, so domain filtering is applied after the GIN lookup unless another access path is used.
- `in-memory-dependents-index-is-rebuilt-by-scan` — `reasons/network.py:_rebuild_dependents` rebuilds `node.dependents` by iterating justifications and registering conclusion IDs on antecedent nodes.
