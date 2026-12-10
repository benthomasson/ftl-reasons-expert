---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Function: show_node in reasons/pg.py

# `show_node` — `reasons/pg.py`

## 1. Purpose

`show_node` is a **read-only inspection method** on the PostgreSQL-native `PgApi` backend. Given a node ID, it returns a fully-hydrated dict describing that belief: its core fields, its justifications, its reverse dependencies (who references it), its raw metadata, and its lifecycle timestamps. It is the primary "look at one belief in detail" entry point for the Postgres backend, mirroring what the SQLite backend (and the network layer) expose.

It exists specifically because the Postgres backend never loads the whole network into memory — so callers need a way to pull one node's complete local neighborhood via targeted SQL queries instead of walking an in-memory graph.

---

## 2. Contract

**Preconditions**
- `self.domain_id` is set and corresponds to an initialized domain.
- `node_id` is a string and *should* exist within `self.domain_id` (composite PK is `(id, domain_id)`).
- If `visible_to` is provided, it must be an iterable supporting `in` whose elements are access tags (typically a list/set of strings).

**Postconditions**
- Returns a `dict` with a stable set of keys (see §4).
- The `dependents` key is a **sorted list** of node IDs that reference this node in either `antecedents` or `outlist`.
- Timestamps are always strings (ISO-8601 with second precision, or `""` if NULL).
- No mutation of any persistent state.

**Invariants**
- Every SQL query is scoped by `domain_id = self.domain_id` (tenant isolation).
- The `with self.conn.cursor()` context manager ensures the cursor is closed, but **no `commit()` / `rollback()` is issued**. Under psycopg3 with `autocommit=False`, this leaves the connection inside a transaction block established by the SELECT(s). This is consistent with the other read methods on `PgApi` (`get_status`, `search`, `lookup`, `list_nodes`, `get_log`, etc.), all of which also omit commit. Callers are expected to manage transaction lifecycle (e.g., subsequent read in same snapshot, or an outer caller eventually rolls back / closes).

---

## 3. Parameters

| Name | Type | Notes |
|---|---|---|
| `node_id` | `str` | The bare node identifier. The composite PK is `(id, domain_id)`, so the same `node_id` can exist in rings of different domains. No normalizing/namespace expansion is applied here — if callers want to resolve `prefix:foo`, they must do it themselves (unlike `add_node`, which calls `ensure_namespace`). |
| `visible_to` | `Optional[Iterable[str]]` | Access tags the caller can see. When `None`, no visibility check is performed. When provided, `_is_visible` is consulted. **Important:** `None` is "skip check", not "empty allowed set" — an empty set therefore denies any node that carries access tags. |

**Edge cases**
- Node exists but `visible_to` is non-None and doesn't fully cover its `access_tags` → `PermissionError` (not `KeyError`), so callers can distinguish "not found" from "not authorized".
- `source_url` may be NULL in DB and is coalesced to `""`. `source` and `source_hash` are *not* coalesced — they will be `None` if the row has NULL for them.
- `metadata` is returned as the raw JSON dict, **including** internal keys such as `_retracted`, `superseded_by`, `challenges`, `summarizes`, `stale_reason`. Unlike `export_network`, which strips keys beginning with `_`, `show_node` does **not** filter them.

---

## 4. Return Value

Always returns a dict with exactly these keys:

```python
{
  "id":           str,
  "text":         str,
  "truth_value":  "IN" | "OUT",
  "source":       str | None,
  "source_url":   str,           # NULL coalesced to ""
  "source_hash":  str | None,
  "justifications": [
     {"type": "SL"|"CP", "antecedents": list[str], "outlist": list[str], "label": str},
     ...
  ],                             # ordered by justification row id (insertion order)
  "dependents":   list[str],     # sorted ascending
  "metadata":     dict,          # raw JSONB, may contain "_"-prefixed internal keys
  "created_at":   str,           # "" if NULL
  "updated_at":   str,
  "reviewed_at":  str,
  "verified_at":  str,
  "retracted_at": str,
}
```

**Callers must handle:**
- `KeyError` for a missing node (when `visible_to` allows the check to reach the "found" branch).
- `PermissionError` for a visibility-denied node.
- `json.JSONDecodeError` is theoretically possible if the row's `metadata`/`antecedents`/`outlist` are malformed; but since these are written by `json.dumps` everywhere, this should not happen in practice.
- `None` for `source`/`source_hash` if they were written as NULL (the schema default is `''`, but schema defaults are bypassed when INSERTs explicitly pass NULL).

---

## 5. Algorithm

1. **Capture `pid = self.domain_id`** — a snapshot of the connection's domain so queries don't race a mutable attribute.
2. **Open a cursor** via `with self.conn.cursor() as cur:` (closes on exit; does not end the enclosing transaction).
3. **Fetch the node row** with 12 columns from `rms_nodes`, filtered by `(node_id, pid)`. Uses parameter binding. Selects `source_url`, `created_at`, `updated_at`, `reviewed_at`, `verified_at`, `retracted_at` beyond the older field set.
4. **Row miss → `KeyError(f"Node '{node_id}' not found")`.**
5. **Unpack the row** positionally. Note: order is `id, text, truth_value, source, source_url, source_hash, metadata, created_at, updated_at, reviewed_at, verified_at, retracted_at` — order must match the SELECT.
6. **Deserialize metadata** defensively: `if isinstance(meta, str): meta = json.loads(meta)`. This is needed because psycopg3's default row factory returns JSONB as already-parsed Python objects, but under some configurations (e.g., a text-typed column, or non-JSON adapter) the value may arrive as a string. The same defensive check is used throughout the file.
7. **Visibility gate**: `if visible_to is not None and not self._is_visible(meta, visible_to): raise PermissionError(...)`. `_is_visible` semantics: a node with empty/missing `access_tags` is visible to everyone; otherwise **all** its tags must be in `visible_to`.
8. **Fetch justifications** with `ORDER BY id` — this preserves insertion order so a caller iterating justifications gets them in the order they were added.
9. **For each justification row**, unpack `(type, antecedents, outlist, label)` and defensively JSON-decode `antecedents` / `outlist` if they came back as strings. Build a dict per justification.
10. **Compute dependents**: `_find_dependents(cur, [node_id])` — this queries `rms_justifications` for any row within the same domain whose `antecedents` or `outlist` JSONB **contains** the node's ID (`antecedents @> '["node_id"]'::jsonb OR outlist @> ...`). Returns a set; sorted to make output deterministic.
11. **Outside the cursor block**, define `_fmt_ts(val)` which returns `val.isoformat(timespec="seconds")` if `val` is truthy else `""`. This handles `None` cleanly — a NULL timestamp becomes `""`, not `"None"` or `"null"`.
12. **Assemble and return the dict.** The three timestamp-bearing attributes added in recent schema migrations (`reviewed_at`, `verified_at`, `retracted_at`) are included for parity with the network export shape.

Note on `_find_dependents`: it loops over `node_ids` and issues **one SELECT per node**. In `show_node` this is called with a single-element list, so it's exactly one query — no N+1 concern *for this call*, but the pattern matters if `show_node` is ever refactored to batch.

---

## 6. Side Effects

- **No writes.** No INSERT/UPDATE/DELETE, no `commit()`, no `rollback()`.
- **Transaction state:** Under psycopg 3 with `autocommit=False`, the SELECT opens a read transaction that remains open when `show_node` returns. This mirrors every other read method on `PgApi`. Concurrent `show_node` calls thus hold a shared snapshot open next to other reads — usually fine, but worth keeping in mind if a long-running reader blocks a writer (unlikely for plain read transactions at default isolation, but possible with `REPEATABLE READ`).
- **Memory:** allocates the returned dict, the justifications list, and the sorted dependents list.
- **Logging:** none. `_log` is not called. Read access is not audited.

---

## 7. Error Handling

| Condition | Behavior |
|---|---|
| Row not found | `raise KeyError(f"Node '{node_id}' not found")` — **not** an empty/`None` return. |
| `visible_to` provided but node's `access_tags` not fully covered | `raise PermissionError(f"Access denied for node '{node_id}'")`. |
| `metadata` or `antecedents`/`outlist` are valid JSON strings | `json.loads` is called. |
| Malformed JSON string in any of those fields | `json.JSONDecodeError` propagates (no try/except). |
| Database errors (connection, SQL) | Propagate unchanged from psycopg. |
| NULL timestamps | Swallowed into `""`. |
| NULL `source_url` | Swallowed into `""`. |
| NULL `source` / `source_hash` | **Not** swallowed — returned as `None`. |

Note the asymmetry: a node that is *both* not-found and in a domain where the node exists but is hidden will raise `KeyError` first if the row is missing, or `PermissionError` if the row exists but is hidden. Callers that only want "tell me if this node is reachable" can catch both.

---

## 8. Usage Patterns

Typical caller: a CLI command (e.g. `belief show <id>`) or an MCP tool handler that dispatches to the active backend.

```python
try:
    info = api.show_node("risk:latency", visible_to=["public"])
    print(info["text"], info["truth_value"])
    for j in info["justifications"]:
        print(j["type"], j["antecedents"], j["outlist"])
    print("dependents:", info["dependents"])
except KeyError:
    ...
except PermissionError:
    ...
```

**Caller obligations:**
- Do not assume `source`/`source_hash` are strings; they may be `None`.
- Do not assume `metadata` is free of internal `_`-prefixed keys — filter if displaying to a user, or use `export_network` semantics.
- Do not mutate the returned dict expecting to affect the DB; it is a detached snapshot.
- If `visible_to` is passed as `[]`, any node with `access_tags` will be denied (empty iterable, but not `None`).
- Callers that need timestamps as `datetime` objects must parse the ISO strings themselves — `show_node` normalizes to second-precision ISO just like `export_network`.

---

## 9. Dependencies

| Dependency | Use |
|---|---|
| `json` (stdlib) | `json.loads` to defensively decode JSONB-as-string. |
| `psycopg` (via `self.conn`) | Cursor and parameterized SQL execution. Imported lazily in the module and required by `PgApi.__init__` via `_require_psycopg`. |
| `self._is_visible(metadata, visible_to)` | Visibility predicate. Defined in this file; treats absent `access_tags` as public and otherwise requires *all* tags be in `visible_to`. |
| `self._find_dependents(cur, node_ids)` | Sets-based reverse-reference lookup using JSONB `@>` containment. Shared with propagation logic. |
| `self.domain_id` | Composite-key tenant scoping applied to both queries. |

**Assumptions not enforced by the type system:**
- `metadata` is a `dict` — JSONB can happily store arrays or scalars. `_is_visible` calls `metadata.get(...)`, so a non-dict `metadata` would raise `AttributeError` at visibility time.
- `access_tags` is a list of strings, not a single string.
- `node_id` uses a text composite with `domain_id`, and the application enforces namespace consistency; the DB will happily accept a `foo:bar` node that has no `foo:active` premise, and `show_node` will show it.
- `source`, `source_hash` are effectively strings in practice, but the type system allows `None` (SQL NULL / columns have no `NOT NULL`).

---

## Topics to Explore

- [function] `reasons/pg.py:_find_dependents` — Understand the JSONB `@>` containment semantics and the per-node N-query pattern that `show_node` triggers with a single-element list.
- [function] `reasons/pg.py:export_network` — Contrast `show_node`'s unfiltered metadata (includes `_`-prefixed internal keys) with the export path's filtering.
- [file] `reasons/check_stale.py` — `show_node` exposes `source`/`source_hash` that feed staleness checks; understanding how those are populated explains the NULL-handling edge cases.
- [general] `transaction-lifecycle-in-pg-api` — Investigate how read methods on `PgApi` omit `commit()` and who rolls back / closes the transaction at end of a request.
- [file] `tests/test_pg.py` — Concrete assertions on `show_node`'s returned shape, visibility behavior, and dependents ordering.

---

## Beliefs

- `show_node-raises-keyerror-for-missing-node` — A missing `(node_id, domain_id)` row causes `KeyError`, never a `None`/`{}` return.
- `show_node-raises-permissionerror-when-invisible` — When `visible_to` is not `None` and does not cover all of a node's `access_tags`, `show_node` raises `PermissionError` rather than returning the node.
- `show_node-returns-dependents-as-sorted-list` — The `dependents` key is `sorted(self._find_dependents(...))`, converting a `set` to a deterministic ordered `list`.
- `show_node-does-not-commit` — `show_node` performs only SELECTs and never calls `self.conn.commit()` or `rollback()`, matching the file's other read methods.
- `show_node-returns-raw-metadata-unfiltered` — Unlike `export_network`, `show_node` returns `metadata` as-is, including `_`-prefixed internal keys like `_retracted` and `superseded_by`.
- `show_node-coalesces-null-timestamps-to-empty-string` — `_fmt_ts` maps falsy timestamps (NULL or empty) to `""` and otherwise outputs `isoformat(timespec="seconds")`.
