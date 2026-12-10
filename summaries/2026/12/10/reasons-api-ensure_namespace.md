---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Function: ensure_namespace in reasons/api.py

# `ensure_namespace` — Explanation

## Purpose

`ensure_namespace` is the idempotent "create-if-missing" primitive for namespace premises in the Reason Maintenance System. A namespace premise is a single premise node with ID `{namespace}:active` that acts as the *root trust gate* for every belief tagged into that namespace. Downstream code (e.g., `add_node(..., namespace=...)`) injects `{namespace}:active` as an antecedent into each namespaced belief's justification, so retracting that one node cascades every belief in the namespace to `OUT`.

It exists so callers (CLI, LangGraph tools, scripts) can guarantee the gate exists before adding beliefs to a namespace, without having to know how the storage layer is structured or how `Network`/`Storage` lifecycles work.

## Contract

**Preconditions**
- `namespace` is a `str`. Nothing enforces that it is non-empty, does not contain `:`, or is otherwise well-formed. `""` → node id `":active"`. `"a:b"` → `"a:b:active"`.
- For SQLite mode, `db_path` should point at a database previously created by `init_db` (otherwise `Storage(db_path)` may fail or auto-create depending on backend).
- For PostgreSQL mode, `pg_conninfo` must be a valid conninfo string and the `PgApi` class must expose `ensure_namespace(namespace=...)`.

**Postconditions**
- On success, the network stored at `db_path` (SQLite) or in the PG database contains a node `"{namespace}:active"` that is a premise (no justifications) whose `metadata` contains `{"agent": namespace, "role": "agent_premise"}` and whose text is `"Agent '{namespace}' beliefs are trusted"`.
- The returned dict has keys `namespace`, `active_node`, `created`.
- If the node already existed (regardless of its actual metadata), the function treats it as authoritative and does **not** modify it. `created` is `False`.
- The node is created with default premise semantics — i.e., it will be `IN` (visible from `list_namespaces`, which filters on `truth_value == "IN"` and `role == "agent_premise"`).

**Invariants / non-guarantees**
- Idempotent: repeated calls never produce a duplicate `{namespace}:active` in normal single-process use.
- Does **not** verify that an existing `{namespace}:active` node actually has `role: "agent_premise"` metadata — if a user manually creates `{namespace}:active` as something else, this function will silently accept it. `list_namespaces` and downstream cascade semantics could then be inconsistent.
- Does **not** guarantee the node is `IN` after creation if propagation is deferred — the premise is created with no justifications, so recomputation should leave it `IN`, but the function does not explicitly assert it.

## Parameters

| Param | Type | Meaning | Edge cases |
|---|---|---|---|
| `namespace` | `str` | Namespace / agent identifier | Not validated; `""`, `"a:b"`, `"a b"` all pass through to the node id |
| `db_path` | `str` (default `"reasons.db"`) | SQLite database path | Ignored entirely when `pg_conninfo` is truthy |
| `pg_conninfo` | `str \| None` | PostgreSQL conninfo; truthy → PG backend | Falsy check (`if pg_conninfo:`), so `""` falls through to SQLite |
| `domain_id` | anything | PostgreSQL multi-tenant/namespace key | Passed unmodified to `_pg_dispatch`; ignored in SQLite path |

## Return Value

Returns a plain dict, JSON-safe:

```python
{
    "namespace": namespace,       # echo of the input
    "active_node": f"{namespace}:active",
    "created": bool,              # True only if *this* call inserted the node
}
```

- SQLite path: returns inside the `with _with_network(...)` block, so the value is computed before the context manager's `__exit__` runs. If `__exit__` raises (e.g., save error), the caller never receives the dict — the exception propagates instead. So `created=True` implies persistence actually succeeded on exit.
- PG path: whatever `PgApi.ensure_namespace(namespace=...)` returns is passed straight through. The docstring implies the same dict shape, but the SQLite side does not verify it.

Callers should treat `created` as informational. `created=False` means "the gate already existed at call time"; it does not distinguish "created by a prior `ensure_namespace`" from "user-authored node with the same id".

## Algorithm

```python
if pg_conninfo:                              # 1. backend switch
    return _pg_dispatch(pg_conninfo, domain_id,
                        "ensure_namespace", namespace=namespace)

active_id = f"{namespace}:active"            # 2. derive the id

with _with_network(db_path, write=True) as net:   # 3. load/save context
    created = False
    if active_id not in net.nodes:                 # 4. existence check
        net.add_node(                              # 5. create premise
            id=active_id,
            text=f"Agent '{namespace}' beliefs are trusted",
            metadata={"agent": namespace, "role": "agent_premise"},
        )
        created = True
    return {...}                                   # 6. return inside ctx
```

1. **Backend dispatch.** Truthy `pg_conninfo` short-circuits to `_pg_dispatch`, which internally does `from .pg import PgApi; with PgApi(pg_conninfo, domain_id) as pg: return getattr(pg, "ensure_namespace")(namespace=namespace)`. `db_path` is completely ignored.
2. **ID derivation.** String interpolation. No sanitization.
3. **Enter `_with_network(db_path, write=True)`.** With `write=True`, the cache is bypassed — a fresh `Storage(db_path).load()` is performed. `__enter__` snapshots the current truth values if there are pubsub subscribers, so change events can be computed on exit.
4. **Existence check** is on `net.nodes` (the dict of nodes keyed by id). Any node with that id passes, regardless of metadata.
5. **Creation.** `net.add_node(...)` is the `Network` primitive. No justifications are passed → the node is a **premise**. `metadata` carries `agent` and `role`, which is what `list_namespaces` scans for.
6. **Return inside the `with`.** Because `__exit__` is what actually calls `store.save(network)`, publishing pubsub events and updating `_network_cache[db_path]`, the caller sees `created=True` only after the save completes successfully. If save fails, the exception replaces the return value.

## Side Effects

For the SQLite path (default):

- **Database write.** `_with_network` writes the entire network back to `db_path` on `__exit__` when no exception is in flight — even if `created=False`. So calling `ensure_namespace("foo")` when the gate already exists still rewrites the database and refreshes the mtime.
- **Cache update.** `_network_cache[db_path]` is replaced with `(new_mtime, net)` after exit.
- **Pubsub.** If `pubsub.has_subscribers(db_path)` is True, `_with_network.__exit__` diffs truth values before/after and publishes `pubsub.compute_changes(...)` events. Creating a new premise typically produces a small "went OUT/IN" delta (or none) — worth knowing for callers subscribed to change streams.
- **No external I/O.** No HTTP, no subprocess, no filesystem beyond the SQLite file (and its WAL/journal, if applicable).
- **PG path:** whatever `PgApi.ensure_namespace` does — typically an upsert inside its own transaction. No interaction with `_network_cache` or `pubsub` from this module.

## Error Handling

No explicit `try/except`. Exceptions propagate:

- `ImportError` (PG path) if `psycopg`/`PgApi` dependencies are missing — surfaces from `_pg_dispatch`.
- `AttributeError` if `PgApi` lacks `ensure_namespace` — surfaces via `getattr(pg, method_name)`.
- `sqlite3.OperationalError` / `sqlite3.DatabaseError` from `Storage(db_path)` if the file doesn't exist and can't be created, or is not a database.
- `sqlite3.IntegrityError` from `store.save(...)` if a concurrent process inserted `{namespace}:active` between this call's `load()` and its `save()`. The `if active_id not in net.nodes` guard is **not** a concurrency guard — it only checks the freshly-loaded snapshot.
- Any exception from `net.add_node` (duplicate id — should not happen given the guard, in a serial execution).
- Save/publish failures (in `__exit__`) propagate.

The function never swallows errors and never returns an error dict. Callers must handle exceptions.

## Usage Patterns

Typical patterns:

```python
# 1. Explicit upfront ensure before adding beliefs
ensure_namespace("alice", db_path="reasons.db")
add_node("alice-belief-1", "...", namespace="alice", db_path="reasons.db")

# 2. Import path (import_agent uses namespacing) — usually the ensure is implicit
# via add_node(namespace=...), which inlines the same creation logic.

# 3. PG path — the DSN determines the database, db_path is ignored
ensure_namespace("alice", pg_conninfo="postgresql://...", domain_id="tenant-1")
```

Caller obligations:

- Do **not** rely on the function to also verify the node is `IN`. Run `propagate(db_path)` if you're not sure propagation has happened.
- If you care about strict type of the premise (must have `role: "agent_premise"`), check the node with `show_node("{ns}:active")` — this function does not fail on mismatched existing nodes.
- Don't pass namespaces containing `:` if you plan to use namespace-prefix splitting (`list_namespaces` strips the last `:active` suffix, and `get_status` uses `nid.rsplit(":", 1)[0]`), because a `:` in the namespace will confuse the "namespace" extraction on other callers.

## Dependencies

Internal (in `reasons/api.py`):

- `_with_network` — context manager that loads fresh, yields `Network`, saves on clean exit.
- `_pg_dispatch` — thin shim over `PgApi`.
- `DEFAULT_DB` — `"reasons.db"`.

External to this module:

- `reasons.network.Network` — `add_node(id, text, metadata=...)` primitive; the resulting node is a premise by default (no justifications).
- `reasons.storage.Storage` — used inside `_with_network` for SQLite persistence.
- `reasons.pg.PgApi` — imported lazily inside `_pg_dispatch`; must expose `ensure_namespace(namespace=...)`.
- `reasons.pubsub` — used by `_with_network` on write exit.

Notable duplication: `add_node()` in the same file **inlines the exact same creation logic** when called with `namespace=` — it checks `if active_id not in net.nodes`, calls `net.add_node` with the same text/metadata, and additionally prepends `active_id` as an antecedent on the belief's justification. This means `ensure_namespace` and the namespaced `add_node` path must be kept in sync; if the metadata or text shape changes in one place, `list_namespaces` (which matches on `role == "agent_premise"`) should still work, but text drift is possible.

## Topics to Explore

- [function] `reasons/api.py:_with_network` — The load/operate/save context manager; explains why calls that set `created=False` still rewrite the DB and bump the cache mtime, and how pubsub change events are computed.
- [function] `reasons/api.py:add_node` — Inlines the same namespace-premise creation logic plus antecedent injection; comparing both is required to keep namespace semantics consistent.
- [function] `reasons/api.py:list_namespaces` — Consumes the metadata written by this function (`role == "agent_premise"`); shows the read-side contract for what a "namespace" is.
- [file] `reasons/pg.py` — The `PgApi` backend; check that its `ensure_namespace` returns the same dict shape and upholds the same creation semantics as the SQLite path.
- [general] `namespace-cascade-semantics` — How `{ns}:active` propagating `OUT` cascades through namespaced beliefs, and how that interacts with `retract_node` / `what_if_retract`.

## Beliefs

- `ensure-namespace-is-idempotent` — Calling `ensure_namespace(ns)` repeatedly produces exactly one `{ns}:active` node in a non-concurrent single-process run.
- `ensure-namespace-writes-database-on-clean-exit` — The SQLite path persists changes only via `_with_network.__exit__`; the returned `created` flag is not observed by the caller if save fails.
- `ensure-namespace-dispatches-to-pg-when-pg-conninfo-is-truthy` — Any truthy `pg_conninfo` skips the SQLite path entirely and ignores `db_path`.
- `ensure-namespace-does-not-validate-namespace-string` — No check rejects empty namespaces or namespaces containing `:`, which produces malformed node ids like `":active"` or `"a:b:active"`.
- `ensure-namespace-uses-role-agent-premise-metadata` — Existing-node acceptance depends only on ID membership; the `role: "agent_premise"` metadata on `{ns}:active` is what `list_namespaces` and downstream tooling inspect to recognize the namespace.
