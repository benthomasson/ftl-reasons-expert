---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Function: get_status in reasons/api.py

# `get_status` — `reasons/api.py`

## Purpose

`get_status` is the read-only "dashboard" view of the belief network. It answers two questions in one call:

1. **What is the overall state of the network?** — aggregate counts of IN vs. OUT beliefs, premises vs. derived nodes, challenged and superseded nodes, broken down per namespace.
2. **Which nodes are in it?** — a paginated, filterable list of minimal node summaries.

It exists so callers (CLI `status` command, LangGraph tools, service layer) can render an overview without loading the network themselves. It's the bulk counterpart to `show_node` (single-node detail) and overlaps with `list_nodes` (richer per-node filtering) and `get_stats` (SQL-only counts, no filtering).

## Contract

**Preconditions**
- `db_path` points to a readable SQLite database (or `pg_conninfo` points to a reachable PostgreSQL backend). The function does not verify existence itself; `Storage.load()` behavior governs what happens with a missing file (likely an empty network — worth verifying if you rely on it).
- `status_filter`, if provided, is expected to be exactly `"IN"` or `"OUT"` — **this is not validated**.

**Postconditions**
- The database is unchanged. The function opens the network with `_with_network(db_path)` — no `write=True` — so nothing is saved and no pubsub events fire.
- The returned dict is fully JSON-serializable (all ints, strs, lists, dicts).

**Invariants**
- **The function must not mutate `net`.** On cache hits, `_with_network` returns a *shared* Network object from the module-level `_network_cache`. Any mutation here would corrupt every other caller.
- Aggregate counts reflect **only** the `visible_to` and `namespace` filters. `status_filter`, `premises_only`, `limit`, and `offset` affect **only** the `nodes` list (see Algorithm — this is the most common source of confusion).

## Parameters

| Parameter | Type | Meaning / edge cases |
|---|---|---|
| `visible_to` | `list[str] \| None` | Access tags of the caller. `None` = no filtering (everything visible). An **empty list is not the same as `None`**: with `[]`, only nodes with no `access_tags` metadata are visible (see `_is_visible`). Nodes failing this check are excluded from *both* counts and list. |
| `db_path` | `str` | SQLite file path, defaults to `reasons.db`. Ignored when `pg_conninfo` is set. |
| `namespace` | `str \| None` | Restricts everything to node IDs starting with `f"{namespace}:"`. Empty string is falsy, so `""` behaves like `None`. |
| `status_filter` | `str \| None` | Filters the returned `nodes` list by truth value. **Does not affect any counts.** Case-sensitive: `"in"` silently yields an empty list. |
| `premises_only` | `bool` | When `True`, nodes with justifications (derived nodes) are excluded from the list. **Does not affect `premise_count`/`derived_count`.** |
| `limit` | `int \| None` | Max entries in `nodes`. `None` = unlimited; `0` = empty list. Negative values produce surprising slicing (`nodes[:limit]` truncates from the end) — not validated. |
| `offset` | `int` | Leading entries of `nodes` to skip, applied **after** the loop, on the sorted filtered list. Negative values slice from the end — not validated. |
| `pg_conninfo` | (opaque) | When truthy, the call is dispatched to the PostgreSQL backend via `_pg_dispatch`. **Only `visible_to` is forwarded** — `namespace`, `status_filter`, `premises_only`, `limit`, and `offset` are silently dropped on this path. This is a real behavioral asymmetry between backends. |
| `domain_id` | (opaque) | PG domain scoping, passed through to the dispatcher. |

## Return Value

```python
{
    "nodes": [                       # paginated, list-filtered
        {"id": str, "text": str,
         "truth_value": str,         # "IN" or "OUT"
         "justification_count": int},
        ...
    ],
    "in_count": int,                 # counts below reflect ONLY
    "out_count": int,                # visible_to + namespace filters
    "total": int,                    # == in_count + out_count
    "premise_count": int,            # nodes with no justifications
    "derived_count": int,            # nodes with ≥1 justification
    "challenged_count": int,         # metadata["challenges"] is truthy
    "superseded_count": int,         # metadata["superseded_by"] is truthy
    "by_namespace": {                # namespace -> per-ns tallies
        "<ns>": {"in": int, "out": int, "total": int}, ...
    },
}
```

Notes for callers:
- `total` equals the number of nodes passing the visibility + namespace filters — not the raw node count of the DB.
- Nodes without a colon in their ID are tallied under the literal key `"(default)"`.
- Node summaries are deliberately minimal; use `show_node` for justifications, sources, tags, etc.
- The function never returns an error dict and never raises on "not found" — an empty network simply yields zero counts and an empty list. Exceptions from storage/PG propagate.

## Algorithm

1. **PG dispatch.** If `pg_conninfo` is truthy, delegate immediately to the PostgreSQL implementation, forwarding only `visible_to`, and return its result. Everything below is the SQLite path.
2. **Open the network read-only** via `_with_network(db_path)`. On a cache hit (file mtime unchanged since last load), this reuses the shared in-memory `Network`; otherwise it loads from SQLite.
3. **Iterate `sorted(net.nodes.items())`** — deterministic lexicographic order by node ID, which makes pagination stable across calls with the same network state.
4. **Per node, in order:**
   - **Visibility gate:** if `visible_to is not None` and `_is_visible` fails (the node's `access_tags` are not all in `visible_to`), skip entirely — excluded from counts and list.
   - **Namespace gate:** if `namespace` is set and the ID doesn't start with `"{namespace}:"`, skip entirely.
   - **Counting phase** (runs for every node that passed the two gates above):
     - Derive the namespace key: `nid.rsplit(":", 1)[0]` if the ID contains a colon, else `"(default)"`. Initialize its `by_namespace` entry on first sight; bump `total`.
     - Bump `in_count`/`out_count` (and the per-namespace counterpart) based on `truth_value == "IN"`. Anything that isn't exactly `"IN"` counts as out.
     - Bump `premise_count` if `node.justifications` is empty, else `derived_count`.
     - Bump `challenged_count` if `metadata.get("challenges")` is truthy; `superseded_count` if `metadata.get("superseded_by")` is truthy.
   - **List-filtering phase** (does not touch the counters):
     - `if status_filter and node.truth_value != status_filter: continue`
     - `if premises_only and node.justifications: continue`
     - Append the minimal summary dict.
5. **Paginate:** `nodes = nodes[offset:]`, then `nodes[:limit]` if `limit is not None`. Slicing happens *after* full materialization, so the whole filtered list is built in memory regardless of `limit`.
6. **Assemble and return** the result dict, with `total` computed as `in_count + out_count`.

The single-pass design is why counts ignore the list filters: both the counters and the list are fed from one loop, but the `continue` statements for `status_filter`/`premises_only` sit *below* the counter updates.

## Side Effects

- **No writes to the database.** No `store.save()`, no pubsub publishing (that only happens with `write=True`).
- **Populates the module-level `_network_cache`** on context exit — the loaded `Network` is cached keyed by `(db_path, mtime)`, accelerating subsequent read calls. This is a process-wide side effect.
- Opens (and closes) a SQLite connection via `Storage` on cache misses; opens a PG connection on the dispatch path.
- If `db_path` doesn't exist, `Storage` may create the file/schema as a side effect of a nominally read-only call — verify `Storage.__init__` if this matters to you.

## Error Handling

- **Nothing is caught locally.** `sqlite3` errors from loading, and any exception from the PG backend, propagate to the caller.
- **Silent failure modes** (no exception, just surprising output):
  - `status_filter` with an invalid value (e.g. `"In"`, `"unknown"`) → empty `nodes` list, unaffected counts.
  - PG path: all list filters other than `visible_to` are dropped without warning.
  - Negative `offset`/`limit` → Python slice semantics, not validation errors.
  - Nodes whose `truth_value` is neither `"IN"` nor `"OUT"` (if such a state could exist) are counted as OUT.
- **Assumptions not enforced by the type system:**
  - `node.metadata` is always a dict (`.get()` would raise `AttributeError` on `None` — other functions in this file defensively write `node.metadata or {}`, this one doesn't).
  - `node.justifications` supports `len()`; empty means premise.
  - Colons in IDs denote namespaces; `rsplit(":", 1)` means an ID like `"a:b:c"` is attributed to namespace `"a:b"`, not `"a"` — nested namespaces are not a first-class concept here.
  - `access_tags` entries compare by string equality with `visible_to` entries.

## Usage Patterns

```python
# Full dashboard
get_status(db_path="my.db")

# Per-agent view (namespaced beliefs imported via import_agent)
get_status(namespace="agent1", db_path="my.db")

# "What's currently retracted?" — note counts still describe the whole network
get_status(status_filter="OUT", db_path="my.db")

# Access-controlled service layer: pass the user's tags
get_status(visible_to=user_access_tags, db_path="my.db")

# Paginated listing for large networks (deterministic, ID-sorted)
get_status(limit=50, offset=100, db_path="my.db")
```

Caller obligations:
- Don't expect the counts to match `len(nodes)` when using list filters or pagination.
- Don't pass list filters if you need cross-backend parity — the PG backend ignores them.
- For richer per-node fields (dependents, tags, review state), use `list_nodes`; for cheap counts without loading the network at all, use `get_stats`.

## Dependencies

- `_with_network` (same module) → `Storage` (`reasons/storage.py`), `Network` (`reasons/network.py`), and the module-level `_network_cache`.
- `_is_visible` (same module) — the access-tag containment check.
- `_pg_dispatch` → `reasons/pg.py:PgApi` (lazy import), which must implement a compatible `get_status(visible_to=...)`.
- `DEFAULT_DB` module constant (`"reasons.db"`).
- Node object attributes: `truth_value`, `justifications`, `metadata`, `text`.

---

## Topics to Explore

- [function] `reasons/api.py:_with_network` — The load/operate/cache context manager that makes repeated `get_status` calls cheap and imposes the "read paths must not mutate" discipline.
- [function] `reasons/api.py:_is_visible` — The access-tag subset semantics; explains why `visible_to=[]` differs from `visible_to=None`.
- [file] `reasons/pg.py` — The PostgreSQL backend's `get_status`; confirm which filters it actually supports versus the SQLite path.
- [function] `reasons/api.py:list_nodes` — The richer listing API (depth, review status, tags, sorting) that shares the count-vs-filter gotchas.
- [function] `reasons/api.py:get_stats` — The SQL-only statistics path that avoids loading the network entirely; useful comparison for when to use which.

## Beliefs

- `get-status-counts-ignore-list-filters` — The aggregate counters (`in_count`, `out_count`, `total`, `premise_count`, `derived_count`, `challenged_count`, `superseded_count`, `by_namespace`) are unaffected by `status_filter`, `premises_only`, `limit`, and `offset`; only `visible_to` and `namespace` restrict them.
- `get-status-pg-path-forwards-visible-to-only` — When `pg_conninfo` is set, `get_status` dispatches to the PostgreSQL backend passing only `visible_to`, silently dropping `namespace`, `status_filter`, `premises_only`, `limit`, and `offset`.
- `get-status-namespace-from-last-colon` — `by_namespace` keys are derived via `nid.rsplit(":", 1)[0]`, so an ID like `a:b:c` is attributed to namespace `a:b`, and colon-less IDs are tallied under the literal key `"(default)"`.
- `get-status-non-IN-counted-as-out` — Any truth value other than the exact string `"IN"` increments `out_count` and the namespace's `"out"` tally.
- `get-status-is-read-only-and-cache-populating` — `get_status` opens the network without `write=True`, so it never saves or publishes pubsub events, but it does refresh the module-level `_network_cache` on exit.
