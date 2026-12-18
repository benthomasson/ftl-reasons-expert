---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Function: topics in reasons/pg.py

# `PgApi.topics` in `reasons/pg.py`

## Purpose

`topics` is a **read-only, heuristic summary method** on the PostgreSQL backend. It derives a ranked list of "topics" for the current `domain_id` by **lexically tokenizing node IDs**, not node text. Tokens are split on `-`, `.`, `_`, and `:`; short/stop-word tokens are dropped; the remaining tokens are counted across all node IDs and ranked by frequency.

It exists to give callers (CLI/API/MCP-tools) a cheap "what is this domain about" overview without scanning the `text` column. Node IDs in this codebase are structured (namespaces, hyphenated slugs), so vetting them for recurring tokens is a meaningful signal. It mirrors an equivalent method on the SQLite backend in `reasons/api.py`, and deliberately reuses `_TOPIC_STOP_WORDS` from that module so both backends agree on what a "topic" is.

## Contract

**Preconditions**
- `PgApi.__init__` has run successfully (psycopg installed, `self.conn` is a live connection, `self.domain_id` is a UUID string).
- `rms_nodes` table exists with a `domain_id` column (created by `init_db`).
- `reasons.api._TOPIC_STOP_WORDS` must exist and be a container supporting `in` (presumably a `set`).

**Postconditions**
- Returns `{"topics": [...], "total_nodes": int}`; never `None`.
- `topics` is a list of at most `limit` dicts, ordered by descending `count`, then ascending `topic` name (tie-breaker).
- `total_nodes` counts **every** row in `rms_nodes` for the domain — including `truth_value = 'OUT'` nodes and retracted nodes.

**Invariants / implicit assumptions**
- Topic extraction is case-sensitive — `"Foo"` and `"foo"` are counted separately because there is no `.lower()` call.
- Tokens must be `len(word) > 2` (i.e. 3+ characters) and not in `_TOPIC_STOP_WORDS`.
- The query is not filtered by truth value, name, or visibility — every ID is counted.
- The method assumes node IDs are human-ish tokens; UUID-style IDs would produce low-signal topics.

## Parameters

| Name  | Type | Default | Meaning |
|-------|------|---------|---------|
| `limit` | `int` | `20` | Max number of topics to return. Passed straight into slice `[:limit]`. |

Edge cases / untyped assumptions:
- `limit=0` → `"topics": []` (empty list), `total_nodes` still correct.
- **Negative `limit`** → `sorted(...)[:limit]` returns all-but-the-last-`abs(limit)` items, not "none". This is a latent bug; the type system doesn't guard it.
- Non-integer `limit` → `TypeError` at the slice.
- Huge `limit` → returns all distinct tokens.

## Return Value

```python
{
  "topics": [{"topic": "<token>", "count": <int>}, ...],
  "total_nodes": <int>
}
```

- `topics[i]["topic"]` — a raw (case-preserved) token from a node ID.
- `topics[i]["count"]` — number of node IDs containing that token.
- Caller must handle the empty-dict shape; `topics` can be `[]` when a domain has no rows or when all tokens are stop words.

## Algorithm

1. Lazily `from reasons.api import _TOPIC_STOP_WORDS`. Doing this inside the method (rather than at module import time) avoids a circular import between `reasons.pg` and `reasons.api`.
2. Read `self.domain_id` into `pid`.
3. `SELECT id FROM rms_nodes WHERE domain_id = %s` with a parameterized query — safe against SQL injection because `pid` is passed as a bind parameter, not interpolated.
4. Materialize `node_ids = [row[0] for row in cur.fetchall()]`. All IDs are held in memory; for very large domains this is not streamed.
5. For each `nid`, `re.split(r'[-._:]', nid)`. This uses a regex character class — `-` placed first is literal, `.` is literal inside a class, `_` and `:` are literal.
6. Keep word if it's non-empty, `len(word) > 2`, and `word not in _TOPIC_STOP_WORDS`.
7. Increment `word_counts[word]` by 1.
8. `ranked = sorted(word_counts, key=lambda w: (-word_counts[w], w))[:limit]` — descending by count, ascending alphabetic tiebreak, then truncated.
9. Build and return the dict.

The cursor is opened via `with self.conn.cursor() as cur:` — the context manager closes the cursor but **does not commit or rollback**. Because `PgApi` is constructed with `autocommit=False`, a read transaction remains open after this method returns (see Side Effects).

## Side Effects

- **Database reads only.** No INSERTS/UPDATES/DELETEs, no `conn.commit()`.
- **Open transaction leak (subtle):** `autocommit=False` plus no explicit `commit`/`rollback` means the SELECT starts a transaction that stays open. Later writes on the same connection will either piggyback on this transaction or the connection can sit "idle in transaction" holding a snapshot. This is a real behavior of the code as written, not enforced or documented by types.
- **Lazy import side effect:** the first call mutates `sys.modules` by importing `reasons.api` if not already imported.
- **All node IDs loaded into memory** — O(n) memory proportional to number of nodes, not streamed.
- No I/O beyond the database; no logging.

## Error Handling

- Nothing is caught. The method is "let exceptions bubble."
- `ImportError` from `_TOPIC_STOP_WORDS` if `reasons.api` moved or the symbol was renamed.
- `psycopg` DB errors (`ProgrammingError`, `OperationalError`, `UndefinedTable` if schema missing) propagate to the caller.
- Empty domain is **not** an error: returns `{"topics": [], "total_nodes": 0}`.
- A `None` `limit` is not handled — would raise `TypeError` on slice.

## Usage Patterns

Typical call:

```python
with PgApi(conninfo, domain_id) as api:
    summary = api.topics(limit=10)
    for t in summary["topics"]:
        print(t["topic"], t["count"])
```

Caller obligations:
- Ensure the schema was initialized (`api.init_db()` ran once).
- Treat the return as display data only — no guarantee of topic identity across runs if node IDs change.
- If called alongside writes on the same connection, be aware the transaction state may be open; callers that reopen with transactions should account for it or use a fresh connection.
- Do not assume `count` sums to `total_nodes` (it doesn't — a single node ID contributes to multiple tokens, and stop words are excluded).

## Dependencies

- `reasons.api._TOPIC_STOP_WORDS` — the shared stop-word set (also used by the SQLite backend, preserving parity).
- `re` (module-level import in `pg.py`) — specifically `re.split` with the character class.
- `psycopg` — via `self.conn.cursor()`.
- `self.domain_id` (UUID string set by `__init__`).

No dependency on `json`, `datetime`, or any other helper in `pg.py`.

## Notes / Assumptions the Type System Doesn't Enforce

1. **`_TOPIC_STOP_WORDS` must be case-insensitive or the comparison will silently mis-filter.** There's no `.lower()` here. If the constant holds lowercase words but node IDs mix case, stop words in mixed case leak through.
2. **`limit` is unvalidated.** Negative values do the "return all but N" slice trick rather than erroring.
3. **`domain_id` isolation is trusted from the caller / `__init__`.** No check that the value is a valid UUID at query time.
4. **Returned topics are transactionally stale** — because the cursor isn't committed/rolled back, a caller that later writes on the same connection shares that snapshot.

## Topics to Explore

- [file] `reasons/api.py` — Contains `_TOPIC_STOP_WORDS` and the SQLite counterpart of `topics`; verify case-sensitivity and stop-word contents match this backend's assumptions.
- [function] `reasons/api.py:topics` — The SQLite implementation of the same command; diff the tokenization/ranking so backend behavior stays consistent.
- [file] `tests/test_topics.py` — Confirms what edge cases (empty domain, stop words, `limit`) are actually asserted and which are assumed.
- [function] `reasons/pg.py:PgApi.__init__` — Explains the `autocommit=False` default that causes this read to leave a transaction open.
- [general] `backend-parity-topics` — Whether `topics` semantics (case sensitivity, OUT-node inclusion, delimiter set) are identical across SQLite and Postgres backends.

## Beliefs

- `topics-counts-node-id-tokens-not-text` — Topic counts are derived from `rms_nodes.id` split on `[-._:]`, never from the `text` column.
- `topics-reuses-api-stop-words-via-lazy-import` — The method imports `_TOPIC_STOP_WORDS` from `reasons.api` inside the function body to avoid a module-level circular import.
- `topics-includes-out-nodes` — `total_nodes` and topic counts include every node in the domain regardless of `truth_value`, including `'OUT'` and retracted rows.
- `topics-is-case-sensitive` — Token matching does not lowercase, so `Foo` and `foo` are counted as distinct topics.
- `topics-tie-break-alphabetical-ascending` — Ties on count are broken by sorting topic names ascending via the tuple key `(-count, word)`.
- `topics-requires-transaction-hygiene-from-caller` — Because the method never commits or rolls back, a caller sharing this connection inherits an open read transaction.
