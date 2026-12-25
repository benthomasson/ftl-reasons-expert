---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Function: list_namespaces in reasons/pg.py

# `list_namespaces` — `reasons/pg.py`

A read-only method on `PgApi` that enumerates all agent namespaces in the current domain and reports, for each one, whether it is currently "live" and how many beliefs it contains.

## 1. Purpose

In this system, a **namespace** is an agent-scoped prefix on belief IDs. Beliefs belonging to agent `foo` live under IDs like `foo:some-belief`, and each namespace is anchored by a special premise node `foo:active` (created by `ensure_namespace` with metadata `{"agent": ..., "role": "agent_premise"}`). That anchor gates the whole namespace: `add_node(namespace=...)` appends `foo:active` to every justification's antecedents, and `import_agent`/`sync_agent` use a complementary `foo:inactive` kill-switch in outlists. Retracting the anchor therefore propagates the entire agent's beliefs OUT.

`list_namespaces` is the read-side counterpart to those writers: it discovers namespaces by finding their anchor nodes and returns per-namespace statistics. It's the introspection endpoint behind "list agents" style commands.

## 2. Contract

**Preconditions:**
- `PgApi` is constructed (psycopg importable, connection open, `self.domain_id` set).
- `rms_nodes` exists with a JSONB `metadata` column (`init_db` has run).

**Postconditions:**
- No data is modified; no propagation log entries are written; no commit occurs.
- Every returned entry satisfies `active_node == f"{namespace}:active"` and `0 <= in_beliefs <= total_beliefs`.

**Invariants:**
- Discovery is purely convention-based — there is no namespace registry table. A namespace appears in the output **iff** a node exists with an ID ending in `:active` *and* `metadata->>'role' = 'agent_premise'`. Any namespace created through `ensure_namespace` (the only sanctioned path, used by `add_node`, `import_agent`, `sync_agent`) is therefore guaranteed discoverable.

## 3. Parameters

None besides `self`. Notable omissions relative to sibling read methods:

- **No `visible_to`** — access-tag filtering is *not* applied. Namespace names and counts are returned regardless of `access_tags`, unlike `get_status`, `search`, and `list_nodes`.
- **No pagination** — all namespaces are returned.
- **No `include_out` flag** — OUT beliefs are counted in `total_beliefs` by design.

## 4. Return Value

```python
{"namespaces": [
    {
        "namespace": ns,           # prefix, ":active" suffix stripped
        "active_node": active_id,  # e.g. "foo:active"
        "active": bool,            # anchor truth_value == "IN"
        "total_beliefs": int,      # nodes matching "{ns}:%" excluding the anchor
        "in_beliefs": int,         # of those, count with truth_value = 'IN'
    },
    ...  # ordered by active-node ID (ORDER BY id)
]}
```

An empty list is a normal result, not an error. The dict is JSON-serializable. **Caveat for callers:** counts include infrastructure nodes — for agent-imported namespaces the `{ns}:inactive` kill-switch is counted (only the anchor is excluded), so `total_beliefs` = real beliefs + 1, and `in_beliefs` may count the kill-switch as IN *precisely when the namespace is deactivated*.

## 5. Algorithm

1. **Discovery query** — find all anchors:
   ```sql
   SELECT id, truth_value FROM rms_nodes
   WHERE domain_id = %s AND id LIKE '%%:active'
     AND metadata->>'role' = 'agent_premise'
   ORDER BY id
   ```
   - `'%%:active'` is psycopg escaping: `%` is the placeholder prefix under client-side parameter binding, so a literal `%` must be doubled. The SQL actually sent is `id LIKE '%:active'` — this matches at any colon depth (`a:b:active` matches too).
   - `metadata->>'role' = 'agent_premise'` extracts the JSONB key as text. Rows without the key yield NULL, and `NULL = '...'` is not true, so they're excluded. This role check is what distinguishes genuine anchors from coincidentally-named nodes.
   - `fetchall()` materializes the rows, so the cursor can be safely reused inside the loop.

2. **Per-namespace count (N+1 loop)** — for each anchor, strip the 7-character suffix via `active_id[:-len(":active")]`, then:
   ```sql
   SELECT COUNT(*), COUNT(*) FILTER (WHERE truth_value = 'IN')
   FROM rms_nodes
   WHERE domain_id = %s AND id LIKE %s AND id != %s
   ```
   with params `(pid, f"{ns}:%", active_id)`.
   - Here the LIKE pattern is a *bound parameter*, so a single `%` is correct — no `%%` doubling. Note the asymmetry with step 1.
   - `id != active_id` excludes only the anchor; nothing else is excluded.
   - `COUNT(*) FILTER (...)` is Postgres-specific aggregate syntax (PG ≥ 9.4).
   - An aggregate with no GROUP BY always returns exactly one row, so `fetchone()` cannot return `None`.

3. **Assemble** each entry dict, wrap in `{"namespaces": [...]}`, return.

## 6. Side Effects

- **None on data** — strictly SELECTs, no `_log`, no commit.
- On the default non-autocommit connection, the first SELECT implicitly opens a transaction that stays open until a later operation commits/rolls back or the connection closes (this is the pattern for all read methods in this class).
- Network I/O: `1 + N` round trips (one count query per namespace).
- Consistency: under READ COMMITTED, each statement gets its own snapshot, so a concurrent writer on another connection could make individual counts reflect slightly different instants.

## 7. Error Handling

- No domain-level exceptions; nothing is caught or swallowed. Database-level failures propagate as psycopg exceptions (e.g., `UndefinedTable` if `init_db` never ran, `OperationalError` on a dead connection).
- "Not found" is not an error — an empty `namespaces` list is a valid result.

## 8. Usage Patterns

- Called for namespace/agent introspection after `import_agent`, `sync_agent`, or `add_node(namespace=...)` have populated namespaces. No caller obligations beyond an initialized `PgApi`.
- Typical flow: inspect `active` to decide whether an agent's beliefs are live, then use `namespace` as the `namespace=` filter to `list_nodes` for drill-down (which uses the same `f"{ns}:%"` prefix convention).
- Safe inside `with PgApi(...) as api:` — surrounding exceptions trigger rollback, which is a no-op here since nothing was written.

## 9. Dependencies

- **psycopg v3** — connection/cursor protocol, `%s` placeholders with `%%` escaping, default tuple row factory.
- **Schema** — `rms_nodes` with `id TEXT`, `domain_id UUID`, `truth_value TEXT` (CHECK-constrained to `'IN'`/`'OUT'`), and a JSONB `metadata` column (the `->>'role'` filter depends on JSONB).
- **Convention dependencies** — `ensure_namespace` (creates anchors with the `agent_premise` role), and the prefix conventions maintained by `add_node`/`import_agent`/`sync_agent`.

## Hidden Assumptions (not enforced by the type system)

- **LIKE wildcard safety**: a namespace name containing `%`, `_`, or `\` corrupts the count query (`f"{ns}:%"` treats them as wildcards, e.g. namespace `a_b` would count every `a?b:*` node). The discovery pattern `'%:active'` is fixed and unaffected.
- **Prefix implies membership**: counting is purely by ID prefix. `add_node(namespace=...)` only prefixes when `":" not in node_id`, so a node like `other:x` passed with `namespace="foo"` is *not* counted under `foo`.
- **Anchors are genuine**: any manually created node with an ID ending `:active` *and* role `agent_premise` becomes a phantom namespace.
- **Tuple row factory**: `__init__` accepts an arbitrary connection object; one configured with `psycopg.rows.dict_row` would break the tuple unpacking (`for active_id, tv in ns_rows` and `total, in_count = cur.fetchone()`).
- **Indexing**: the per-namespace `LIKE '{ns}:%'` cannot be served by the declared B-tree indexes (`domain_id`, `(domain_id, truth_value)`) without a `text_pattern_ops` index on `id`, so each count may degrade to filtering all nodes in the domain — O(namespaces × domain size).

## Topics to Explore

- [function] `reasons/pg.py:ensure_namespace` — The writer that creates the `{ns}:active` anchor with `role: agent_premise`; this method's discovery query is its exact inverse.
- [function] `reasons/pg.py:import_agent` — Establishes the complementary `{ns}:inactive` kill-switch; explains why imported namespaces' counts include an infrastructure node and how retracting the anchor flips a whole agent's beliefs.
- [function] `reasons/pg.py:list_nodes` — Uses the same `{ns}:%` prefix filter but *does* enforce `visible_to` access tags; contrast with this method, which exposes namespace names/counts unfiltered.
- [file] `tests/test_pg.py` — Coverage for the PG backend including namespace listing and the dispatch layer that routes to `PgApi`.
- [general] `single-query-namespace-rollup` — How to collapse the N+1 loop into one aggregate (GROUP BY on a computed prefix or a LATERAL join) and which indexes (`text_pattern_ops` on `id`) would make prefix LIKE efficient.

## Beliefs

- `namespace-discovery-requires-role-metadata` — A node is listed as a namespace anchor only if its ID ends with `:active` and `metadata->>'role'` equals `'agent_premise'`; either condition alone is insufficient.
- `namespace-counts-are-by-id-prefix` — `total_beliefs` and `in_beliefs` count every node whose ID starts with `{ns}:` except the active node, regardless of whether that node is actually gated by the anchor.
- `kill-switch-node-counted-in-totals` — For namespaces created by `import_agent`, the `{ns}:inactive` kill-switch node is included in `total_beliefs` because only the active node is excluded from the count.
- `list-namespaces-never-commits` — The method issues only SELECT statements and never calls `self.conn.commit()`, leaving the implicitly opened transaction to be ended by a later operation or connection close.
- `active-flag-maps-to-anchor-truth-value` — The `active` field in each returned entry is `True` iff the namespace's `{ns}:active` node has `truth_value = 'IN'` at query time.
