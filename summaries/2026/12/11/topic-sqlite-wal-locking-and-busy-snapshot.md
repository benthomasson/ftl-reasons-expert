---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Understand how `BEGIN IMMEDIATE`, `busy_timeout`, and `SQLITE_BUSY_SNAPSHOT` interact for compare-and-set proposal updates.

# `BEGIN IMMEDIATE`, `busy_timeout`, and `SQLITE_BUSY_SNAPSHOT` in this codebase

## The short answer: none of them are present

The three grep passes come back empty:

- `find_begin_immediate_usage` — 0 matches
- `find_busy_timeout_usage` — 0 matches
- `find_busy_snapshot_usage` — 0 matches

So there is **no explicit transaction-mode control, no busy retry budget, and no `SQLITE_BUSY_SNAPSHOT` handling** anywhere in the tree. Whatever compare-and-set semantics exist for proposals are implicit in the schema and the raw `UPDATE ...` statements, not enforced by the SQLite primitives named in the question.

That means the honest answer is: *the interaction you're asking about is not implemented.* Below I'll describe (1) how the current code actually writes to SQLite, (2) what those three mechanisms *would* do, and (3) where they would have to be wired in for a correct CAS proposal update.

---

## How writes currently happen

### Connection setup — `reasons/storage.py`, `Storage.__init__`

```python
self.conn = sqlite3.connect(str(self.db_path))
self.conn.execute("PRAGMA journal_mode=WAL")
self.conn.execute("PRAGMA foreign_keys=ON")
```

- Isolation: default `sqlite3` behavior — a *deferred* `BEGIN` is emitted implicitly by `with self.conn:` blocks (or by statements outside a block when autocommit-off semantics kick in via the context manager).
- Journal: **WAL**, so readers don't block the single writer, but there is still exactly one writer at a time.
- No `PRAGMA busy_timeout` — this is the classic footgun. The default is `0`, meaning any lock contention surfaces as `sqlite3.OperationalError: database is locked` immediately.

### The only transaction boundary in the read dump — `Storage.save`

```python
def save(self, network: Network) -> None:
    with self.conn:
        ...
        self.conn.execute("DELETE FROM nodes")
        ...
```

`with self.conn:` wraps the whole rewrite in a single transaction. Because no explicit `BEGIN IMMEDIATE` is issued, this is a **deferred** transaction: the write lock is only acquired on the first `DELETE`/`INSERT`. Under WAL, if another connection commits between the moment this transaction's read snapshot was established and the moment it tries to upgrade to a writer, SQLite raises `SQLITE_BUSY_SNAPSHOT`. With `busy_timeout = 0`, that error is not retried — it propagates.

Note: `save()` deletes `nodes`, `justifications`, `nogoods`, `repos`, `propagation_log`, and `network_meta`, but **does not touch `proposals`**, so proposal rows survive a full network rewrite. That's the correct behavior for a CAS workflow — the proposal ledger outlives the state it's comparing against.

### The proposals table — `PROPOSALS_SCHEMA`

```sql
CREATE TABLE IF NOT EXISTS proposals (
    id TEXT PRIMARY KEY,
    ...
    snapshot_json   TEXT DEFAULT '{}',
    impact_json     TEXT DEFAULT '{}',
    status          TEXT NOT NULL DEFAULT 'pending'
                    CHECK (status IN ('pending','accepted','rejected','withdrawn','stale')),
    ...
);
```

This is the scaffolding for compare-and-set: a `status` state machine plus a `snapshot_json` column holding the state observed at proposal time. A CAS accept would be "flip `pending → accepted` **only if** the network still matches `snapshot_json`/`target_id` version."

One gap worth flagging: `Storage._init_schema` executes `SCHEMA` and `EMBEDDINGS_SCHEMA`, but the shown code does **not** execute `PROPOSALS_SCHEMA`. It must be created somewhere else (likely `api.py`), but that's not visible in these observations. Worth confirming before relying on the table.

### The status transitions — `reasons/api.py`

Five proposal-status mutations are visible:

| Line | Statement |
|------|-----------|
| 6025 | `UPDATE proposals SET status = 'stale', updated_at = ?, ...` |
| 6486 | `UPDATE proposals SET status = 'stale', updated_at = ?, ...` |
| 6592 | `UPDATE proposals SET status = 'accepted', updated_at = ?, ...` |
| 6635 | `UPDATE proposals SET status = 'rejected', updated_at = ?, ...` |
| 6678 | `UPDATE proposals SET status = 'withdrawn', updated_at = ?, ...` |

These are the compare-and-set sites in practice. What we can see is the `SET` half; the `WHERE` half is truncated in the dump. Whether they are true CAS (`WHERE id = ? AND status = 'pending'`) or last-write-wins (`WHERE id = ?`) is **not determinable from the observations** — and that distinction is exactly what determines whether you need `BEGIN IMMEDIATE`.

---

## What the three mechanisms do, and how they interact

Understanding the interaction is the point of the question, so here it is in the abstract:

### 1. `BEGIN IMMEDIATE`

- Acquires the **RESERVED write lock immediately**, before any reads.
- In WAL, this means: "I am the writer; no other write transaction can start until I'm done."
- Prevents the read-then-upgrade pattern that produces `SQLITE_BUSY_SNAPSHOT`. The writer never has to upgrade from a read snapshot because it never *took* a read snapshot first.
- If the lock is held, it fails immediately with `SQLITE_BUSY` (unless a `busy_timeout` is set).

### 2. `PRAGMA busy_timeout = N`

- Makes **any** `SQLITE_BUSY` (lock contention) or `SQLITE_BUSY_SNAPSHOT` retry internally for up to `N` ms before surfacing an error.
- Without it, `BEGIN IMMEDIATE` contention becomes an instant exception; with it, a 5-second budget typically absorbs normal write bursts.
- It is a *retry*, not a *fix*: `SQLITE_BUSY_SNAPSHOT` during WAL upgrade is retried only because SQLite can restart the whole statement.

### 3. `SQLITE_BUSY_SNAPSHOT`

- Only occurs under **WAL + deferred transaction + read-then-write**.
- Sequence: connection A does `SELECT ... FROM proposals WHERE id=?` (snapshot established at WAL frame #100), connection B commits an update (frame #101), connection A tries `UPDATE proposals ...` → SQLite cannot upgrade A's snapshot to the new head → `SQLITE_BUSY_SNAPSHOT`.
- `busy_timeout` *will* retry it, but the retry restarts the statement against a fresh snapshot — which is fine for a pure UPDATE, dangerous for a read-then-validate-then-write (your CAS validation was against the stale snapshot).
- **The correct cure is `BEGIN IMMEDIATE`**, not a longer timeout: it eliminates the upgrade path entirely.

### The CAS recipe

```sql
BEGIN IMMEDIATE;                    -- take writer lock up front
SELECT status, snapshot_json, basis FROM proposals WHERE id = ?;   -- authoritative read
-- compare snapshot to current network state / version
UPDATE proposals
   SET status = 'accepted', resolved_at = ?, resolved_by = ?
 WHERE id = ? AND status = 'pending';     -- CAS guard: 1 row = won, 0 = lost
COMMIT;
```

The `WHERE status = 'pending'` clause is what makes this a *compare-and-set* even between two `BEGIN IMMEDIATE` callers: SQLite serializes them, the second one sees `status='accepted'` and its `UPDATE` affects 0 rows, and the caller knows it lost the race and can return "already accepted by someone else."

---

## What this means for `reasons`

1. **Stale-status updates at `api.py:6025` and `api.py:6486`** depend on a snapshot of node state that was computed earlier. If the `WHERE` clause is only `WHERE id = ?`, a "mark stale" write can clobber a concurrent "accept" write. That is a lost-update bug. `BEGIN IMMEDIATE` + `WHERE status = 'pending'` prevents it.
2. **Accept/reject/withdraw at `api.py:6592:6678`** are exactly the transitions where a double-click or a second CLI invocation should be idempotent or rejected. Without a status guard, "accept twice" is silently allowed; the second accept overwrites `resolved_by`/`resolved_at`.
3. **No `busy_timeout`** means any concurrent `reasons` invocations (two terminals, a CLI plus `mcp_server.py`) will race to `database is locked` instead of serializing. Adding `PRAGMA busy_timeout = 5000` in `Storage.__init__` is a one-line, low-risk improvement.
4. **`Storage.save()` is a full-rewrite deferred transaction**. Under WAL, if it starts after reading (the `SELECT node_tags` / `SELECT node_sources` snapshot-grab at the top of `save()`), a concurrent commit triggers `SQLITE_BUSY_SNAPSHOT`. Wrapping the mutation in `BEGIN IMMEDIATE` would remove that risk and is strictly better than relying on `busy_timeout` retries.
5. **Casualties of empty search**: no test in `tests/test_propose_update.py` exercises concurrency. Every test is single-threaded and mocks `invoke_model`; there is no test that spawns two writers. Any change here should be paired with a threaded test that holds one connection open while another tries to accept.

---

## What's missing from the observations

To fully answer the question I would need:

- The **`WHERE` clauses** on the five `UPDATE proposals SET status ...` statements in `reasons/api.py` (lines 6025, 6486, 6592, 6635, 6678). Without them I cannot say whether these are already CAS or last-write-wins.
- The function-level context that wraps those statements — whether they open `with self.conn:`, whether they validate `snapshot_json` before writing.
- Where `PROPOSALS_SCHEMA` is actually executed (`Storage._init_schema` doesn't execute it in the shown code).
- Any migration that adds a `version` or `updated_at` guard to the `proposals` table.

---

## Topics to Explore

- [function] `reasons/storage.py:Storage.__init__` — Where `PRAGMA journal_mode=WAL` is set; the natural place to add `PRAGMA busy_timeout` and to inspect the default isolation behavior.
- [function] `reasons/storage.py:Storage.save` — The only explicit `with self.conn:` transaction in the dump; study its deferred-begin behavior and the `SELECT` before the `DELETE` for `SQLITE_BUSY_SNAPSHOT` exposure.
- [file] `reasons/api.py` — Lines 6025–6678 hold all proposal-status transitions; read the full statements to see the `WHERE` clauses and whether they are CAS.
- [general] `transaction-isolation-strategy` — Enumerate every place a transaction opens and whether it is deferred, immediate, or exclusive; today the codebase is implicitly all-deferred.
- [general] `proposal-status-state-machine` — Map the five transitions (`stale`, `accepted`, `rejected`, `withdrawn`) against legal source states and decide which need `BEGIN IMMEDIATE` + status guard.

## Beliefs

- `begin-immediate-is-absent` — There are zero occurrences of `BEGIN IMMEDIATE` in the repository, so all SQLite transactions use SQLite's default deferred mode.
- `busy-timeout-is-unset` — There are zero occurrences of `busy_timeout`, so the connection inherits SQLite's default of `0` and lock contention raises `database is locked` immediately rather than retrying.
- `busy-snapshot-is-unhandled` — There are zero occurrences of `SQLITE_BUSY_SNAPSHOT`, meaning no code path explicitly catches or retries WAL snapshot-upgrade conflicts.
- `storage-uses-wal-journal-mode` — `reasons/storage.py:Storage.__init__` sets `PRAGMA journal_mode=WAL` on every connection, which enables the single-writer / many-reader model where `SQLITE_BUSY_SNAPSHOT` can occur.
- `proposal-status-updates-are-raw-updates` — All five status transitions in `reasons/api.py` (lines 6025, 6486, 6592, 6635, 6678) are plain `UPDATE proposals SET status = ...` statements; the dump does not show a `WHERE status = ?` guard.
- `proposals-table-is-not-created-by-storage` — `Storage._init_schema` executes `SCHEMA` and `EMBEDDINGS_SCHEMA` but not `PROPOSALS_SCHEMA`, so proposal-table creation must occur elsewhere (likely in `api.py`).
