---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Assess whether `domain_id` should be included via `btree_gin` or partial indexes if node IDs are reused across tenants.

# Assessment: `domain_id` in GIN indexes vs. partial indexes for tenant-reused node IDs

## Verdict up front

**Yes — `domain_id` must be part of the index path for the JSONB and FTS lookups, and `btree_gin` is the right mechanism. Partial indexes are the wrong tool for this access pattern.** The urgency is asymmetric: `rms_nodes` has a workable fallback today, but `rms_justifications` has a genuine index gap that will hurt exactly on the hottest path (propagation cascades).

*(Note: the observation excerpts were returned without line annotations, so line numbers below are reconstructed from the 300-line head of `reasons/pg.py` starting at line 1, and may be off by ±2.)*

## What the schema already gets right

The multi-tenancy model in `reasons/pg.py` is consistent and deliberate:

- `rms_nodes` has composite `PRIMARY KEY (id, domain_id)` (~line 39), and `rms_justifications` has a composite FK `(node_id, domain_id) REFERENCES rms_nodes(id, domain_id) ON DELETE CASCADE` (~line 50). The composite PK **is** the design statement that node IDs are only unique *per domain* — the premise of this assessment is baked into the schema.
- The module docstring says it outright: *"Enables concurrent writers and multi-tenant deployment"* (~line 3).
- `PgApi.__init__` (~line 105) binds `self.domain_id` per instance, and every visible query thread starts with `pid = self.domain_id` (e.g., `_add_node_raw` ~line 168, `add_node` ~line 216, `init_db` ~line 129). So **essentially every query is domain-scoped**. That's the precondition that makes tenant-aware indexing worthwhile.

The SQLite backend (`reasons/storage.py` ~lines 21–24) is the contrast case: `nodes` has bare `id TEXT PRIMARY KEY` — single-tenant. This concern is PG-only.

## The gap

The `INDEXES` block (~lines 79–88) contains three GIN indexes with **no `domain_id` anywhere**:

```sql
CREATE INDEX ... idx_rms_nodes_fts ON rms_nodes USING gin(to_tsvector('english', text));
CREATE INDEX ... idx_rms_justifications_antecedents ON rms_justifications USING gin(antecedents);
CREATE INDEX ... idx_rms_justifications_outlist ON rms_justifications USING gin(outlist);
```

Why this matters when IDs are reused across tenants:

1. **`rms_nodes` (FTS): tolerable but suboptimal.** A search like `WHERE domain_id = $1 AND to_tsvector('english', text) @@ q` *can* use `BitmapAnd` with the existing `idx_rms_nodes_domain` btree (~line 80), because that index leads with `domain_id`. The planner intersects the two bitmaps before touching the heap. It works, but the GIN side still builds a cross-tenant bitmap, and the planner can misestimate common terms and fall back to a seq scan.

2. **`rms_justifications`: the real hole.** The only btree on this table is `(node_id, domain_id)` (~line 82) — `domain_id` is the *second* column, so it **cannot serve a domain-only predicate**. A query like `WHERE domain_id = $1 AND antecedents @> '["some-id"]'` (the reverse-dependency lookup that BFS propagation must do on every cascade step — `from collections import deque` at ~line 10 hints at exactly this) has **no Bitmap AND partner**. The planner's choices are: GIN-only scan matching *all tenants* then filter, or a full seq scan. Cost scales with total tenants, not per-domain fan-out.

3. **The `namespace:active` amplifier.** Inside `add_node` (~lines 241–262), every namespaced node gets `f"{namespace}:active"` injected into its antecedents — or gets it as its *only* antecedent if it has none. Namespaces are user-chosen strings, so `some_ns:active` will exist in **nearly every domain** that uses that namespace. GIN containment lookups on such hot IDs return rows from every tenant. This turns "GIN without tenant scoping" from a theoretical concern into a concrete degradation on the propagation hot path. The same applies to mundane collisions: node IDs are caller-supplied (`add_node(node_id, ...)`), so `"n1"`, `"premise"`, etc. repeat across domains.

## Option analysis

### Option A — `btree_gin` multi-column GIN indexes (recommended)

```sql
CREATE EXTENSION IF NOT EXISTS btree_gin;

CREATE INDEX IF NOT EXISTS idx_rms_justifications_antecedents_domain
    ON rms_justifications USING gin (domain_id, antecedents);
CREATE INDEX IF NOT EXISTS idx_rms_justifications_outlist_domain
    ON rms_justifications USING gin (domain_id, outlist);
CREATE INDEX IF NOT EXISTS idx_rms_nodes_fts_domain
    ON rms_nodes USING gin (domain_id, to_tsvector('english', text));
```

- **Semantics:** multi-column GIN indexes are usable with *any subset* of columns, so cross-domain admin queries (if any exist — none are visible) still work; queries constraining both columns intersect inside the index, which beats building two bitmaps and intersecting after the fact — exactly what you want for hot IDs like `ns:active`.
- **`btree_gin` supports `uuid`**, so `domain_id UUID` slots in cleanly; equality on the btree_gin column is all we need.
- **Costs:** new extension dependency (see below), GIN insert overhead (mitigated by `fastupdate`/`gin_pending_list_limit`), and GIN can't enforce uniqueness — irrelevant here since PKs handle that. After the composite indexes exist, the old single-column GINs (~lines 85–87) are redundant and should be dropped to avoid paying double maintenance.

### Option B — Partial indexes (rejected)

A partial index per tenant (`... WHERE domain_id = '...'`) would mean:

- DDL churn per tenant at runtime — but `INDEXES` is a static string executed verbatim by `init_db` (~lines 131–133); tenants are runtime UUIDs, not a known enumerable set.
- Unbounded catalog bloat as tenants accumulate; lock overhead on creation.
- Partial indexes excel at a *fixed, small* set of predicates (e.g., `WHERE truth_value = 'OUT'`, or isolating one high-traffic "primary" domain), not per-tenant scoping. There's no evidence of a small fixed tenant set — quite the opposite, given per-instance `domain_id` binding.

### Option C — Companion btree + Bitmap AND (the no-extension fallback)

```sql
CREATE INDEX IF NOT EXISTS idx_rms_justifications_domain ON rms_justifications (domain_id);
```

This closes the `rms_justifications` hole with zero new dependencies and lets the planner `BitmapAnd` it against the existing GIN indexes. It's weaker than Option A for hot colliding IDs (the GIN bitmap is still cross-tenant before intersection), but it's a legitimate first step and makes the FTS path symmetric with `rms_nodes`.

### Option D — Partition by `domain_id` (worth knowing about)

Notably, **every PK in the schema already contains `domain_id`** (`rms_nodes`, `rms_nogoods`, `rms_network_meta`), so `PARTITION BY LIST/HASH (domain_id)` would require no PK changes. Per-partition GIN indexes are automatically tenant-scoped. This is a bigger operational change (and the FK from `rms_justifications` would need attention), but it's the long-run answer if tenant isolation and independent index maintenance start to matter.

## Recommendation

1. Add `CREATE EXTENSION IF NOT EXISTS btree_gin;` to `init_db` (before `cur.execute(INDEXES)`, ~line 133). Note: no `CREATE EXTENSION` exists anywhere in the observed code, so this becomes a new deployment prerequisite — it's supported on managed Postgres (RDS/Cloud SQL), but requires appropriate privileges.
2. Create the three composite GIN indexes (Option A) and drop the three old single-column GINs.
3. If the extension is blocked, ship Option C as the minimum fix — `rms_justifications` is the table that currently has **no** usable domain-scoped path.
4. Skip partial indexes for tenant scoping entirely.

## What the observations don't tell us (and one red flag)

- **The actual query SQL is unobserved.** Only lines 1–300 of 3,738 in `reasons/pg.py` were returned. `_compute_truth`, `_validate_refs`, the BFS propagation, FTS search construction, and nogood/backtracking queries (the `combinations` import suggests pairwise nogood work) all live past line 300. I'm inferring that these queries pair `domain_id = %s` with `antecedents @> ...` / `outlist @> ...` — every visible query does, but it should be verified before migrating.
- **Which JSONB operators are used.** If queries use `@>` only, `jsonb_path_ops` would make the indexes smaller and faster; if they use `?` / `?|`, the default `jsonb_ops` is required. Not visible.
- **`rms_nogoods.nodes` JSONB has no index at all** — if backtracking queries it by containment, that's a separate seq-scan problem, and adding `domain_id` to a nonexistent index doesn't help.
- **The automated searches returned 0 matches for patterns plainly present in the excerpt** (e.g., `domain_id`, `CREATE INDEX`, `USING gin`). Those search results are unreliable; this assessment rests entirely on the raw file content.
- No tenant cardinality, row counts, `EXPLAIN` plans, or `pg_stat_statements` evidence — all of which should inform the final call.

## Topics to Explore

- [file] `reasons/pg.py` — The unobserved lines 300–3738 contain `_compute_truth`, `_validate_refs`, BFS propagation, FTS search, and nogood backtracking; confirming their WHERE clauses is the prerequisite for any index migration.
- [function] `reasons/pg.py:_compute_truth` — The hot path that recomputes truth values and likely reverse-queries justifications by antecedents; its exact JSONB operators decide `jsonb_ops` vs. `jsonb_path_ops`.
- [general] `btree-gin-vs-bitmap-and-benchmark` — Build a multi-domain fixture with colliding IDs (including `namespace:active`), then compare composite-GIN vs. companion-btree plans with `EXPLAIN (ANALYZE, BUFFERS)`.
- [general] `domain-partitioning` — Since every PK already includes `domain_id`, LIST/HASH partitioning requires no PK changes; evaluate it as the long-run isolation and index-scoping strategy.
- [general] `row-level-security` — Indexes are performance; RLS policies on `domain_id` are the enforcement layer that guarantees tenant isolation even if a query forgets its WHERE clause.

## Beliefs

- `node-ids-unique-only-per-domain` — In `reasons/pg.py`, `rms_nodes` has composite `PRIMARY KEY (id, domain_id)`, so identical node IDs can coexist across domains; IDs are not globally unique.
- `gin-indexes-exclude-domain-id` — None of the three GIN indexes in `reasons/pg.py` (`idx_rms_nodes_fts`, `idx_rms_justifications_antecedents`, `idx_rms_justifications_outlist`) includes `domain_id`, so GIN matches span all tenants.
- `justifications-lack-domain-leading-btree` — `rms_justifications`' only b-tree index is `(node_id, domain_id)`, so domain-only predicates on that table have no usable index path and cannot Bitmap-AND against its GIN indexes.
- `namespaced-nodes-inherit-active-antecedent` — `PgApi.add_node` injects `{namespace}:active` into every namespaced node's antecedents (or creates it as the sole antecedent), producing a node ID replicated across every domain using that namespace.
- `pg-init-db-creates-no-extensions` — `init_db` executes only the `SCHEMA` and `INDEXES` strings; no `CREATE EXTENSION` exists anywhere in the observed code, so adopting `btree_gin` introduces a new deployment prerequisite.
