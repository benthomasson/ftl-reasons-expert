---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Function: _next_proposal_id in reasons/api.py

## `_next_proposal_id` — Explanation

### Purpose

Generates a deterministic, human-readable primary key for a new row in the `proposals` table. It replaces an auto-increment/UUID with a structured form: `prop-{target_id}-{action}-{n}`, where `n` is the 1-based ordinal for that `(target_id, action)` pair. The structured form makes proposal IDs self-describing (you can see at a glance which node and action it refers to) and is used as the `id` column in `propose_retraction`, `propose_supersession`, `propose_addition`, and `propose_nogood`.

### Contract

- **Precondition:** `conn` is a live `sqlite3.Connection` that already has the `proposals` table (created by `_proposals_db`, which runs `PROPOSALS_SCHEMA` and adds the `tags_json` column if missing). `target_id` and `action` are non-empty strings. The caller has already invoked `_stale_older_pending(conn, target_id, action, now)` for the same pair (all four `propose_*` callers do this).
- **Postcondition:** Returns a string `prop-{target_id}-{action}-{N}` with `N = count(existing rows with same target & action) + 1`. It does **not** insert the row; the caller must do so.
- **Invariants assumed:**
  1. Rows are never deleted from `proposals` (soft status transitions only — `pending` → `stale`/`accepted`/`rejected`/`withdrawn`). Otherwise `COUNT(*)` could recycle an ID.
  2. No other process inserts into `proposals` with the same `(target_id, action)` between this call and the subsequent `INSERT`.
  3. The `id` column is `PRIMARY KEY`/`UNIQUE` (enforced by the schema, not by this function).

### Parameters

| Name | Type | Meaning | Edge cases |
|---|---|---|---|
| `conn` | `sqlite3.Connection` | Open connection to the DB file. Must have `proposals` table. | If the caller omits `_proposals_db()`, this raises `OperationalError: no such table`. |
| `target_id` | `str` | The node (or synthetic composite) being acted on. | May already contain hyphens/colons (node IDs commonly do, e.g. when `propose_nogood` joins IDs with `-`). Not escaped — it's interpolated verbatim into the prefix. |
| `action` | `str` | One of `"retract"`, `"supersede"`, `"add"`, `"nogood"`. | Not validated; any string works (and any string forms a distinct numbering sequence). |

### Return Value

A `str` of the form `prop-{target_id}-{action}-{N}` where `N >= 1`. The caller must:
- Insert the row with this `id` (the function only reads).
- Commit the transaction.
- Handle `sqlite3.IntegrityError` if the ID was somehow reused (see "Assumptions" below).

### Algorithm (step by step)

1. Compose `prefix = f"prop-{target_id}-{action}-"`.
2. Run `SELECT COUNT(*) FROM proposals WHERE target_id = ? AND action = ?` with `(target_id, action)` as bound parameters (no SQL injection from `target_id`/`action`).
3. `cursor.fetchone()[0]` always returns a value — `COUNT(*)` produces one row with `0` if nothing matches, so this call is safe even on empty tables.
4. Return `f"{prefix}{count + 1}"`, i.e., the first proposal for a pair gets `…-1`.

### Side Effects

- **Read-only** at the DB layer. No `INSERT`, `UPDATE`, or `COMMIT` inside this function.
- No caching, no logging, no pubsub.
- The caller is expected to follow up with an `INSERT` on the same `conn` and (typically) a `conn.commit()`.

### Error Handling

- **Does not** wrap anything in `try`/`except`. Any `sqlite3.OperationalError` (missing table), `sqlite3.DatabaseError` (disk, lock, corruption), or `sqlite3.ProgrammingError` (closed conn) propagates to the caller.
- The `cursor.fetchone()[0]` is safe because `COUNT(*)` always returns exactly one row. No `None` check is needed (though the code doesn't add one either — it relies on SQLite's behavior).
- Race conditions are **not** handled here. Two concurrent callers that both see `count = 5` will both return `…-6`, and the second `INSERT` will raise `IntegrityError` (assuming `id` is a primary key). WAL mode is enabled globally (`_proposals_db` sets `PRAGMA journal_mode=WAL`), which improves reader/writer concurrency but does not serialize this read-modify-insert.

### Usage Patterns

All four `propose_*` functions follow the same template:

```python
conn = _proposals_db(db_path)
try:
    staled = _stale_older_pending(conn, target_id, action, now)   # soft-close old pending rows
    proposal_id = _next_proposal_id(conn, target_id, action)     # <- this function
    conn.execute("INSERT INTO proposals (...) VALUES (...)", (proposal_id, ...))
    conn.commit()
finally:
    conn.close()
```

Key caller obligations:
- Must already have staled older pending proposals (so the caller sees the "real" latest state after the insert).
- Must perform the `INSERT` themselves — the ID alone is not persisted.
- Must call `commit()` — this function won't.
- Must not delete rows from `proposals` — the count-based scheme depends on soft lifecycle transitions only.

### Dependencies

- Standard library only (`sqlite3` implicitly via the passed `conn`). No project imports.
- Requires the `proposals` table schema from `reasons/storage.PROPOSALS_SCHEMA` (imported at module scope) with at least `id`, `target_id`, and `action` columns; `id` must be unique/primary.
- Sibling helpers called by the same call sites: `_proposals_db`, `_stale_older_pending`.

### Assumptions Not Enforced by the Type System

1. **`id` uniqueness is TS-invisible.** The suffix is only unique if rows are never deleted and inserts are serialized per `(target_id, action)`. Nothing in the signature or docstring conveys this.
2. **`target_id` may be a synthetic composite.** `propose_nogood` passes `"-".join(sorted(node_ids))` as `target_id`, producing IDs like `prop-a-b-c-nogood-1`. There is no contract test that forbids embedding delimiters, and the resulting ID is not reverse-parseable.
3. **`action` is not validated.** Nothing stops a caller from passing `"retract"` vs `"retracts"` and producing a parallel numbering sequence that appears unrelated to the real one.
4. **`_stale_older_pending` is expected but not required by this function.** It's called by convention in all current callers but `_next_proposal_id` itself works fine (`COUNT(*)` includes stale rows) without it — the semantics of what "the next ID" means just shifts if stale rows were somehow removed.
5. **Schema presence is assumed.** If `proposals` doesn't exist, this raises `OperationalError` rather than lazily creating it — `_proposals_db` is the sole schema enforcer.

---

## Topics to Explore

- [function] `reasons/api.py:_proposals_db` — Creates the `conn` this function requires; look at schema creation, WAL mode, and the `tags_json` migration.
- [function] `reasons/api.py:propose_retraction` — One of four callers; shows the full pattern of `_stale_older_pending` → `_next_proposal_id` → `INSERT` → `commit`.
- [function] `reasons/api.py:_stale_older_pending` — Always called immediately before this function; explains why "count all rows" still yields monotonic IDs.
- [function] `reasons/api.py:accept_proposal` — Consumes proposals created with these IDs and shows the "pending" lifecycle this counter builds on.
- [general] `PROPOSALS_SCHEMA-constraints` — Inspect `reasons/storage.py` for the `id` column's PRIMARY KEY / UNIQUE definition to see what actually enforces ID uniqueness.

---

## Beliefs

- `_next_proposal_id-counts-all-proposals` — The `COUNT(*)` query filters only by `target_id` and `action`, so status is irrelevant; stale, accepted, and rejected rows all count toward the next ID.
- `_next_proposal_id-does-not-insert` — The function performs only a `SELECT`; the actual `INSERT` and `COMMIT` are the caller's responsibility.
- `_next_proposal_id-requires-proposals-schema` — The function assumes the `proposals` table exists; it raises `sqlite3.OperationalError` if the caller did not use `_proposals_db`.
- `_next_proposal_id-assumes-no-deletions` — The monotonic ID scheme relies on rows never being deleted from `proposals`; a deletion could yield a reused primary key.
- `_next_proposal_id-has-no-concurrency-guard` — Two callers observing the same `COUNT(*)` produce identical IDs; the race is only caught later by the primary-key constraint on insert.
