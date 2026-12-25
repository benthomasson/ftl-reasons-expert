---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Function: list_namespaces in reasons/api.py

# `list_namespaces`

## 1. Purpose

`list_namespaces` enumerates the agent namespaces in an RMS (Reason Maintenance System) database. A *namespace* is a partition of the belief network belonging to one agent: every belief an agent contributes gets its ID prefixed with `<agent>:` and its justifications are wired to depend on a premise node `<agent>:active` (created by `ensure_namespace`, or auto-created by `add_node(namespace=...)` and `import_agent`). This function discovers those namespaces and reports per-namespace statistics: whether the namespace is currently trusted ("active"), how many beliefs it holds, and how many of those are IN.

It exists so callers (CLI, LangGraph tools, scripts) can answer "which agents have beliefs in this database, and are their beliefs currently in force?" without touching `Storage` or `Network` internals.

## 2. Contract

**Preconditions:**
- `db_path` points to a valid RMS SQLite database (or `pg_conninfo` points to a reachable PostgreSQL deployment).
- Every node's `metadata` is a dict — the code calls `node.metadata.get("role")` directly with no `or {}` guard (unlike `mark_duplicate`, which defends with `node.metadata or {}`).

**Detection invariant (the core convention):** a namespace `ns` is reported **iff** there exists a node with ID `ns:active` whose `metadata["role"] == "agent_premise"`. Both the string suffix *and* the metadata role are required. This convention is established by `ensure_namespace` and the auto-creation paths in `add_node`/`import_agent` — nothing in the schema enforces it.

**Postconditions:**
- Returns a JSON-serializable dict.
- SQLite path performs no writes; the database file is unchanged.

**Invariants:**
- Output ordering is deterministic (namespaces sorted by active-node ID).
- The active node itself is excluded from belief counts.

## 3. Parameters

| Parameter | Meaning | Edge cases |
|---|---|---|
| `db_path: str = DEFAULT_DB` | Path to SQLite file (default `"reasons.db"` — CWD-relative) | Ignored entirely when `pg_conninfo` is set; a nonexistent path is handed straight to `Storage` (see Side Effects) |
| `pg_conninfo=None` | PostgreSQL connection info; if truthy, the whole body is bypassed and the call forwards to `PgApi(pg_conninfo, domain_id).list_namespaces()` | Identity check (`if pg_conninfo:`), so an empty string takes the SQLite path. **No kwargs are forwarded** — the PG implementation must take no arguments; domain scoping happens in the `PgApi` constructor |
| `domain_id=None` | Multi-tenant selector for the PG backend | Meaningless without `pg_conninfo` |

None of the parameters are validated.

## 4. Return Value

`{"namespaces": [...]}`, where each element is:

```python
{
    "namespace": ns,          # "agent1" — ID minus the trailing ":active"
    "active_node": nid,       # "agent1:active"
    "active": bool,           # premise node's truth_value == "IN"
    "total_beliefs": count,   # nodes starting with f"{ns}:", excluding the active node (includes OUT)
    "in_beliefs": in_count,   # subset of those that are IN
}
```

Empty database or no namespaces → `{"namespaces": []}`. The function never returns `None` and has no in-band error channel — callers must handle exceptions.

The `active` flag is effectively "are this agent's beliefs trusted right now": because `add_node`/`import_agent` insert `ns:active` as an antecedent of every namespaced belief's justification, retracting the premise cascades the whole namespace OUT. `active: False` marks a detrusted agent.

## 5. Algorithm

1. **PG short-circuit:** if `pg_conninfo` is truthy, delegate via `_pg_dispatch` and return.
2. **Load read-only:** `_with_network(db_path)` with `write=False` — reuses the mtime-keyed `_network_cache` if the file hasn't changed.
3. **Scan:** iterate `sorted(net.nodes.items())` — sorted for deterministic output; since dict keys are unique strings, `Node` objects are never compared during the sort.
4. **Filter:** keep nodes where `nid.endswith(":active")` **and** `node.metadata.get("role") == "agent_premise"`.
5. **Derive namespace:** strip the 7-character suffix via `nid[:-len(":active")]`.
6. **Count (two full scans per namespace):**
   - `total_beliefs`: keys starting with `f"{ns}:"`, excluding `nid` itself.
   - `in_beliefs`: same set, additionally requiring `truth_value == "IN"`.
7. **Emit** the record; return the dict from inside the `with` block (`__exit__` runs after the return value is computed).

**Complexity:** O(K·N) for K namespaces and N nodes — each namespace triggers two full passes. Fine for small networks; a single-pass prefix accumulator would scale better.

## 6. Side Effects

- **SQLite path:** no writes, no pubsub events (`write=False` keeps `_before` as `None`). Indirect effects:
  - `_network_cache` may be populated/refreshed (in-memory only).
  - On a cache miss, `Storage(db_path)` is constructed. Since `init_db` creates databases by constructing `Storage(...)`, this "read-only" call likely **materializes an empty DB file** if `db_path` doesn't exist (depends on `Storage` semantics outside this file).
- **PG path:** opens and closes a PostgreSQL connection via the `PgApi` context manager.

## 7. Error Handling

Nothing is raised explicitly; nothing is caught. Indirect failure modes:

- `sqlite3` errors from `Storage.load()` on a corrupt/unreadable file.
- PG connection errors from `PgApi`.
- `AttributeError` if any node has `metadata=None` (unenforced assumption).
- **Silent heuristic failures:** a `foo:active` node lacking the role metadata makes namespace `foo` invisible; conversely, `foo:*` belief nodes with no active node are never reported at all. These are not errors — the namespace simply doesn't appear.

## 8. Usage Patterns

- Companion to `ensure_namespace` (creation) and `import_agent`/`sync_agent` (bulk import under a namespace).
- Distinct from `get_status`'s `by_namespace` breakdown, which derives namespaces from *any* node containing `:` via `nid.rsplit(":", 1)[0]` — looser. `list_namespaces` only reports agent premises, so it can under-report relative to `get_status`.
- **No access-tag filtering:** unlike `get_status`, `lookup`, `search`, etc., this function accepts no `visible_to` — callers wanting per-namespace visibility must layer it themselves.
- Counting is by string prefix, so nested namespaces double-count: a node `foo:bar:active` (namespace `foo:bar`) starts with `foo:` and counts as a belief of namespace `foo`. Cross-namespace references (kept unprefixed by `_resolve_namespace`) also count under their literal prefix.

## 9. Dependencies

- `_with_network` (same module) — load/operate/save context manager with the mtime-keyed `_network_cache`
- `_pg_dispatch` → lazy import of `.pg.PgApi`
- `Storage` (`.storage`) and `Network` (`.network`), indirectly
- Module constant `DEFAULT_DB = "reasons.db"`

## Topics to Explore

- [function] `reasons/api.py:ensure_namespace` — The creation side of the detection contract: builds the `ns:active` node with `role: agent_premise` and documents the cascade-on-retract design.
- [function] `reasons/api.py:add_node` — Shows `ns:active` being inserted as justification antecedent, which is why the `active` flag gates an entire namespace.
- [function] `reasons/api.py:_with_network` — The mtime-keyed caching and save semantics this function relies on for read-only access.
- [file] `reasons/pg.py` — The `PgApi.list_namespaces` implementation serving the `pg_conninfo` path (no-argument signature).
- [general] `nested-namespace-counting` — How `startswith(f"{ns}:")` counting interacts with nested namespaces and cross-namespace references.

## Beliefs

- `namespace-detection-requires-suffix-and-role` — `list_namespaces` reports a namespace only when a node both ends with `:active` and carries `metadata.role == "agent_premise"`; either condition alone is insufficient.
- `list-namespaces-excludes-active-node-from-counts` — `total_beliefs` and `in_beliefs` exclude the exact `ns:active` node ID but include every other `ns:`-prefixed node, regardless of how it was created.
- `active-flag-reflects-premise-truth-value` — The `active` field reports only whether the `ns:active` premise is IN; namespaced beliefs go OUT with it because `add_node` and `import_agent` wire it as an antecedent.
- `list-namespaces-is-read-only-sqlite` — The SQLite path performs no writes and publishes no pubsub events; only the in-memory `_network_cache` may change.
- `prefix-count-double-counts-nested-namespaces` — Belief counts use `startswith(f"{ns}:"`, so nodes belonging to nested namespaces (including their `:active` nodes) are counted under the outer namespace.
