---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Function: remove_tags in reasons/api.py

# `remove_tags` — Explanation

## Purpose

`remove_tags` deletes one or more tags from a node's tag list in the Reason Maintenance System database. Tags are a many-to-many association stored in the `node_tags` table (`node_id`, `tag` pair rows), kept separate from the node itself and from the network's truth-value graph. This function exists so that any Python caller (CLI, tools, scripts) can strip tags from a belief without loading the full `Network` object, without triggering TMS propagation, and without publishing pubsub events.

It is the inverse of `add_tags` and is called independently of justification/truth-value changes.

## Contract

- **Precondition:** the node identified by `node_id` must exist in the `nodes` table of the SQLite database at `db_path`. The `pg_conninfo` argument must be falsy (PostgreSQL is not supported for tag operations).
- **Postcondition:** the DELETE statements for the requested tags have been committed. The function returns the node's *remaining* tag set and the subset of requested tags that were actually deleted.
- **Invariant:** the node's existence is checked *before* any deletion; a `KeyError` is raised without touching `node_tags`.
- **Invariant:** the returned `removed` list only contains tags that were actually present. Requesting a tag that does not exist is a silent no-op — no error, no entry in `removed`.

## Parameters

| Param | Type | Meaning | Edge cases |
|---|---|---|---|
| `node_id` | `str` | ID of the node to strip tags from. | Must match an existing row. Not validated beyond the existence query (no format check). |
| `tags` | `list[str]` | Tags to remove. | Empty list is fine (no-op). Duplicates in the list: the first `DELETE` removes the row, the second has `rowcount == 0` and contributes nothing to `removed`. |
| `db_path` | `str` (default `DEFAULT_DB` = `"reasons.db"`) | Filesystem path to the SQLite database. | Passed straight to `sqlite3.connect`; nonexistent path creates an *empty* DB file with no tables, and the existence query errors (`no such table: nodes`). |
| `pg_conninfo` | `any` (default `None`) | PostgreSQL connection info. | Any truthy value raises `NotImplementedError`. |
| `domain_id` | `any` (default `None`) | Domain selector for the PG backend. | **Accepted but unused here** — kept for signature-symmetry with other API functions. No effect on SQLite path. |

## Return Value

A JSON-serializable dict:

```python
{
  "node_id":   str,           # echoes the input node_id
  "tags":      list[str],     # ALL remaining tags on the node, sorted ascending
  "removed":   list[str],     # subset of `tags` argument that actually existed & was deleted
}
```

- `tags` reflects the full current tag set — not just the requested tags.
- `removed` order follows the input `tags` list order (first-come-first-served for duplicates), **not** sorted.
- Both lists are `[]` if the input `tags` was empty.

## Algorithm

1. **Backend guard** — if `pg_conninfo` is truthy, raise `NotImplementedError`. This short-circuits before opening any connection.
2. **Open connection** — `sqlite3.connect(db_path)`.
3. **Existence check** — `SELECT id FROM nodes WHERE id = ?`. If `fetchone()` returns falsy, raise `KeyError(f"Node '{node_id}' not found")`.
4. **Delete loop** — for each `tag` in `tags`:
   - Execute `DELETE FROM node_tags WHERE node_id = ? AND tag = ?`.
   - Inspect `.rowcount`. If `> 0`, append `tag` to `removed`. Otherwise silently skip.
   - Note: in Python's `sqlite3`, the first DELETE opens an implicit transaction that remains open across all loop iterations.
5. **Commit** — `conn.commit()` flush of all DELETEs.
6. **Re-read tags** — `SELECT tag FROM node_tags WHERE node_id = ? ORDER BY tag`, materialized into a list.
7. **Return** the `{node_id, tags, removed}` dict.
8. **Cleanup** — `finally: conn.close()` runs on every exit path.

## Side Effects

- **Database mutation:** deletes rows from the `node_tags` table and commits them.
- **File mtime change:** the SQLite file is physically modified, which invalidates any `_network_cache` entry on the next `_with_network(..., write=False)` load (via the mtime check).
- **No TMS propagation:** unlike `retract_node` / `assert_node`, no `Network.recompute_all` is invoked.
- **No pubsub:** does not call `pubsub.publish` — subscribers do **not** observe tag changes.
- **No cache update:** unlike `add_node` etc., this does not touch `_network_cache`. (Historically irrelevant, because tags are not stored in the in-memory `Network` object — they are queried ad hoc from `node_tags`.)
- **Connection lifecycle:** always closed via `finally`.

## Error Handling

| Situation | Behavior |
|---|---|
| `pg_conninfo` is set | `NotImplementedError("remove_tags is not supported with PostgreSQL yet")` |
| `node_id` not in `nodes` | `KeyError(f"Node '{node_id}' not found")` |
| `db_path` points to a missing/schema-less file | `sqlite3.OperationalError: no such table: nodes` propagates (last line of defense) |
| A `tag` in the list doesn't exist | Silently ignored (no entry in `removed`) |
| Any exception mid-loop | SQLite's deferred transaction is rolled back implicitly by `conn.close()` in `finally`; no partial commits escape. |

No custom exception classes are caught or wrapped — SQLite errors bubble up unchanged.

## Usage Patterns

```python
from reasons.api import remove_tags

result = remove_tags(
    node_id="claim-42",
    tags=["topic:networking", "status:needs-review"],
    db_path="reasons.db",
)
# result["removed"] == ["topic:networking"]   # if only one existed
# result["tags"]    == [... sorted remaining tags ...]
```

Typical callers strip tags after re-classification, before promoting a belief, or when pruning a stale label. Since `removed` distinguishes "was present" from "wasn't present," callers can safely build idempotent re-tag workflows:

```python
r = remove_tags(nid, ["status:draft"])
if "status:draft" in r["removed"]:
    log.info("draft status cleared")
```

Callers must **not** rely on `remove_tags` to be transactional across multiple nodes — it is single-node only. If a caller loops over nodes and one raises, previously-committed nodes remain modified.

## Dependencies

- **Standard library:** `sqlite3` (imported at module top).
- **Module constant:** `DEFAULT_DB = "reasons.db"`.
- **No imports from the rest of `api.py`:** it deliberately avoids `_with_network`, `Storage`, `Network`, `logger`, and `pubsub` — this is a raw-SQL bypass of the normal load/operate/save cycle.

## Assumptions Not Enforced by Types

- `tags` elements are assumed to be plain strings. Passing a non-string (e.g. an `int` or `None`) will let SQLite attempt binding; non-ASCII or empty strings are accepted silently.
- The `node_tags` table is assumed to exist with columns `(node_id, tag)`. A missing table produces `OperationalError` rather than a friendlier message.
- The `nodes` table is assumed to use `id` as its primary key.
- `db_path` is assumed to point at a **SQLite** file, even when `pg_conninfo` is provided — but the `pg_conninfo` guard prevents ever reaching it.
- `domain_id` is accepted for interface uniformity but is completely ignored — a caller passing `domain_id="prod"` on the SQLite path gets no error and no effect.
- The function assumes it is the only writer at that instant. No `PRAGMA` locking hint is issued, so concurrent writers on the same DB process will serialize via SQLite's default `DEFERRED` isolation but not fail-fast.

---

## Topics to Explore

- [function] `reasons/api.py:add_tags` — Inverse operation; note the `INSERT OR IGNORE` semantics and how tag-list return values match `remove_tags`.
- [function] `reasons/api.py:get_tags` — Read-only companion that returns the same `{node_id, tags}` shape without mutating.
- [file] `reasons/storage.py` — Defines the schema for `nodes`, `node_tags`, and `node_sources`; look for the `node_tags` foreign key / uniqueness constraints that make duplication behavior well-defined.
- [function] `reasons/api.py:show_node` — Demonstrates how `node_tags` is queried in a larger read path (alongside `node_sources`), showing where tags actually surface to callers.
- [general] `postgres-backend-parity` — Investigate `_pg_dispatch` and `reasons/pg.py` to see which API functions have PG parity and why tag operations were left SQLite-only.

## Beliefs

- `remove_tags-bypasses-network-cache` — `remove_tags` writes directly via `sqlite3.connect` and never updates `_network_cache`, relying on file mtime invalidation for subsequent reads.
- `remove_tags-requires-existing-node` — The function raises `KeyError` for a missing node *before* any DELETE runs, making it safe against silently modifying nonexistent nodes.
- `remove_tags-removed-list-tracks-only-actual-deletions` — The `removed` list contains only tags whose `DELETE ... rowcount` was nonzero, so tags not present on the node are omitted without error.
- `remove_tags-pg-unsupported` — Any truthy `pg_conninfo` raises `NotImplementedError`, so no SQLite connection is opened on the PostgreSQL path.
- `remove_tags-skips-pubsub-and-propagation` — Unlike `retract_node`/`assert_node`, this function performs no `recompute_all` and publishes no pubsub events; tag changes are invisible to subscribers.
