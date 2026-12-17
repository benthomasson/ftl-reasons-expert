---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: The API/storage write path is not visible in the provided search results; inspect where `add_node`, `add_justification`, `update_node`, and `supersede_with_text` mutate graph state.

## Write path: load → mutate in memory → full save

The part that **is** visible is the SQLite write path for `add_node`, plus the generic persistence layer in `Storage.save`.

1. `reasons/api.py:277` defines `add_node`.
2. It builds `Justification` objects from `sl`, `cp`, and `unless`, handles namespace resolution, and then enters:
   ```python
   with _with_network(db_path, write=True) as net:
       ...
       node = net.add_node(...)
   ```
3. `_with_network(...)` in `reasons/api.py` is a load/mutate/save context manager. For `write=True`, it loads a fresh `Storage(db_path)` / `Network`, and on successful exit calls:
   ```python
   self.store.save(self.network)
   ```
4. `reasons/storage.py:Storage.save` persists the **entire network state** by clearing and rewriting graph tables: `nodes`, `justifications`, `nogoods`, `repos`, `propagation_log`, `network_meta`, `node_tags`, `node_sources`, and the FTS table. It is a full snapshot replace, not per-function incremental SQL.

So for `add_node`, the actual graph mutation happens on the in-memory `Network` via `net.add_node(...)`; the SQLite write is deferred to `Storage.save` on context exit.

`add_node` also has a PostgreSQL branch: if `pg_conninfo` is supplied, it immediately calls `_pg_dispatch(..., "add_node", ...)` and does **not** use the local `_with_network` / `Storage.save` path.

### Function-by-function visibility

- **`add_node`** — visible at `reasons/api.py:277`. It constructs justifications, may create `namespace:active` via another `net.add_node(...)` call, mutates antecedent/outlist IDs for namespaces, and then calls `net.add_node(id=node_id, text=text, justifications=..., ...)`. The persistence write is handled later by `Storage.save`.

- **`add_justification`** — only definition locations are visible: `reasons/api.py:406` and the MCP wrapper at `reasons/mcp_server.py:204`. The body of the API function is **not in the provided excerpt**, so we cannot verify whether it appends directly to `node.justifications`, calls a `Network` method, or recalculates truth values.

- **`update_node`** — the search found **zero definitions**. It may be absent, renamed, or not indexed by the search. Its mutation path cannot be determined from these observations.

- **`supersede_with_text`** — only `def supersede_with_text(` at `reasons/api.py:1250` is visible. The body is missing, so the exact retract/add/supersede sequence and whether it uses `_with_network(write=True)` cannot be confirmed.

### What is missing

To fully answer the write path for all four functions, inspect:

- `reasons/api.py` around line 406 for the full `add_justification` body.
- `reasons/api.py` around line 1250 for the full `supersede_with_text` body.
- A broader search for `update_node` or equivalent update logic.
- `reasons/network.py` for `Network.add_node` / justification mutation methods.
- `reasons/pg.py` for the PostgreSQL branch used when `pg_conninfo` is provided.

## Topics to Explore

- [function] `reasons/api.py:add_justification` — Body around line 406 is missing; verify how it mutates `node.justifications` and whether it triggers truth propagation.
- [function] `reasons/api.py:supersede_with_text` — Body at line 1250 is missing; inspect the retract/add/justification sequence it performs.
- [general] `update_node-search` — Search found zero `update_node` definitions; determine whether the operation is absent or implemented under another name.
- [file] `reasons/network.py` — Contains the in-memory `Network` mutation methods called by the API before `Storage.save`.
- [file] `reasons/pg.py` — Implements the PostgreSQL dispatch path used when `pg_conninfo` is supplied.

## Beliefs

- `api-add-node-defers-sqlite-write-to-storage-save` — `reasons/api.py:add_node` calls `net.add_node` inside `_with_network(..., write=True)`, and the SQLite write occurs later in `Storage.save` on context exit.
- `storage-save-is-full-snapshot-replace` — `Storage.save` clears and rewrites `nodes`, `justifications`, `nogoods`, `repos`, `propagation_log`, `network_meta`, `node_tags`, `node_sources`, and `nodes_fts`.
- `postgres-path-bypasses-local-storage-save` — When `pg_conninfo` is supplied, `add_node` dispatches to `PgApi.add_node` before entering the local `_with_network` block.
- `add-justification-mutation-body-not-observed` — Only the definition lines for `add_justification` are visible at `reasons/api.py:406` and `reasons/mcp_server.py:204`; the mutation code is not shown.
- `update-node-and-supersede-bodies-not-observed` — `update_node` has zero definitions in the search, and `supersede_with_text` shows only its definition at `reasons/api.py:1250`, not its body.
