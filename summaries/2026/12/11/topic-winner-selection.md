---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Search for transaction contention, commit arbitration, or competing-writer logic outside the observed snippets.

# Search for Transaction Contention / Commit Arbitration / Competing-Writer Logic

## What the search returned

The three searches together produce a very specific picture: **the codebase uses two storage backends with two different concurrency models, and neither of the observed snippets shows an explicit commit-arbitration or retry policy.**

### 1. False positives dominate the term search

`search_transaction_contention_terms` reports `total_count: 505`, but the sampled matches are almost entirely unrelated to actual transaction contention:

- `reasons/llm.py:57–323` — `_cost_lock = threading.Lock()` is a **cost-accounting mutex**, not a DB lock.
- `reasons/contradictions.py:25`, `reasons/propose_update.py:53` — "conflict" here means **logical contradiction** between beliefs, not a write conflict.
- `reasons/report_gated.py`, `reasons/mcp_server.py` — "blocker" refers to an **outlist / gated-belief** concept in the belief network, not a database lock.
- `reasons/import_agent.py:466` — "locked" means **immutable node**, not a row lock.

So the term-search is noisy; the real signal comes from the two targeted regex searches below.

### 2. PostgreSQL: upserts, but no row locks or isolation tuning

`search_postgres_conflict_and_lock_patterns` finds **4 matches, all `ON CONFLICT`**, at `reasons/pg.py:159, 1055, 2257, 2405`. There are **no** `SELECT … FOR UPDATE`, no `pg_advisory_lock`, no `SERIALIZABLE` / `SET TRANSACTION ISOLATION`, and no `LOCK TABLE`.

That matters because:

- `reasons/pg.py:1–4` advertises *"Each operation is a SQL transaction — no full-network load/save. Enables concurrent writers and multi-tenant deployment."*
- Yet `PgApi.add_node` (visible at `reasons/pg.py` ~lines 222–244 in the observation) performs a **check-then-act**: `SELECT 1 FROM rms_nodes WHERE id=%s AND domain_id=%s`, then `raise ValueError` if present, then `INSERT`. Without `FOR UPDATE` or a unique-violation-to-exception path, two concurrent callers can both pass the check before either inserts. The `PRIMARY KEY (id, domain_id)` on `rms_nodes` will surface this as a `UniqueViolation`, but the visible code doesn't translate that into a friendly error or retry.
- The only observed `ON CONFLICT` at `pg.py:159` is a **meta-key upsert** (`INSERT INTO rms_network_meta … ON CONFLICT (key, domain_id) DO NOTHING`), i.e. idempotent seeding, not contention arbitration. The other three are shape-identical to the check-then-act pattern — worth confirming what tables/columns they target.

### 3. SQLite: WAL is on, but no write-intent / retry policy is visible

`search_sqlite_contention_patterns` finds:

- `reasons/storage.py:154` — `self.conn.execute("PRAGMA journal_mode=WAL")` in `Storage.__init__`.
- `reasons/api.py:5994` — a second `PRAGMA journal_mode=WAL`.
- `reasons/ask.py:255`, `reasons/api.py:2876`, `reasons/api.py:3654` — `except sqlite3.OperationalError` (and `DatabaseError`).
- `tests/test_search_sources.py:104` — `with pytest.raises(sqlite3.OperationalError):`, implying that at least one failure mode is *expected and not caught* in tests.

What is **not** present in the observed snippets:

- No `PRAGMA busy_timeout` (so the default `0` ms applies — a writer that finds the lock held fails immediately).
- No `BEGIN IMMEDIATE` / `BEGIN EXCLUSIVE`, so writes are deferred transactions that acquire the write lock lazily and can fail on the very first write statement rather than at `BEGIN`.
- No visible retry loop around the `OperationalError` catches — the handler bodies at `ask.py:255`, `api.py:2876`, `api.py:3654` were not returned.

`Storage.save` (seen at `reasons/storage.py:230` onward) uses `with self.conn:` — a context manager that commits on exit — which gives atomicity but **not** serialization of competing writers. Combined with default `busy_timeout=0`, two processes opening the same DB file will race on the WAL writer lock with no automatic backoff.

### 4. The real commit boundary is likely outside the observed snippets

The strongest clue is in `reasons/pubsub.py:3–5`:

> *"Subscribers receive batched events after each `_with_network` write transaction completes (after save). Events are never emitted for intermediate cascade states — only the final stable state is visible."*

This tells us the project has a `_with_network` context manager (presumably in `reasons/api.py`, whose snippet cut off at 250 lines) that:

1. Opens a `Storage` connection.
2. Runs truth-propagation to a fixed point in memory.
3. Calls `save(network)`.
4. **Snapshots before/after and diffs them** (`pubsub.compute_changes`, `reasons/pubsub.py:97-113`).
5. Publishes `ChangeEvent`s only after the save succeeds.

That function is the place where any retry/backoff, retry-on-`database is locked`, or "last-writer-wins vs reject" policy would have to live — and it is **not in the observations**. Nothing in `storage.py`, `network.py`, `pg.py`, or `pubsub.py` arbitrates between two concurrent writers except the DB’s own row/table locks.

### 5. `mind_service.py` is a remote-client, not a competing writer

`reasons/mind_service.py:54–81` (`push_belief`) simply POSTs to `/api/agents/{agent_id}/beliefs` with `urlopen(...)` and **no retry, no idempotency key, no 409 handling**. Any contention resolution on the remote side is entirely server-side and out of view.

## Summary

The codebase is **deliberately architected for concurrent access** (WAL on SQLite, "each operation is a transaction" on PostgreSQL) but **the visible snippets do not include the arbitration policy**. The specific things missing are:

- Body of `_with_network` (the write transaction wrapper) in `reasons/api.py`.
- Handler bodies of the three `sqlite3.OperationalError` catches.
- Whether `sqlite3.connect(...)` is called with a `timeout=` argument anywhere (would set the implicit busy timeout).
- Whether `PgApi.add_node` (and siblings) translate `UniqueViolation` into `ValueError` — the check-then-act is provably racy.
- What tables the three `ON CONFLICT` statements at `pg.py:1055, 2257, 2405` target.
- Any `pytest` test that exercises two simultaneous writers (none matches the search patterns).

Without those, we can say *what the storage backends provide* but not *how the application arbitrates when two writers collide*.

## Topics to Explore

- [function] `reasons/api.py:_with_network` — The write-transaction wrapper invoked after every mutation; pubsub docstring at `reasons/pubsub.py:3` names it as the point where events are emitted "after save," so this is where any retry/backoff or serialization would live.
- [file] `reasons/api.py` — Contains the two `except sqlite3.OperationalError` sites (lines 2876, 3654) and the second `PRAGMA journal_mode=WAL` (line 5994); mismatch in WAL handling between `storage.py:154` and `api.py:5994` suggests two distinct connection paths.
- [function] `reasons/pg.py:add_node` — Demonstrates the check-then-act pattern (SELECT existence → INSERT) with no `FOR UPDATE`; verify whether `UniqueViolation` is caught or propagates to the caller.
- [file] `reasons/pg.py` — Confirm what `ON CONFLICT` at lines 1055, 2257, 2405 upserts onto (likely `rms_nodes` / `rms_justifications` / `rms_nogoods` re-save); establishes whether idempotent write is the arbitration strategy.
- [general] `sqlite-busy-timeout-and-retry` — Search for `sqlite3.connect(` calls with `timeout=`, `PRAGMA busy_timeout`, or a retry decorator; none appeared in the observed storage snippet, so confirming their absence (or presence elsewhere) determines how SQLite handles cross-process writer contention.

## Beliefs

- `sqlite-storage-enables-wal-mode` — `Storage.__init__` at `reasons/storage.py:154` executes `PRAGMA journal_mode=WAL` on every connection, and a second WAL pragma is issued at `reasons/api.py:5994` for a different code path.
- `sqlite-busy-timeout-is-unset-in-storage` — The observed `Storage.__init__` (lines 148–158) sets `journal_mode` and `foreign_keys` but not `busy_timeout`, so writers default to immediate `OperationalError` on lock contention.
- `postgres-backend-uses-upsert-not-row-locks` — The only conflict-handling SQL observed in `reasons/pg.py` is `ON CONFLICT (key, domain_id) DO NOTHING/UPDATE` at lines 159, 1055, 2257, 2405; there is no `FOR UPDATE`, `pg_advisory_lock`, or `SERIALIZABLE` in the observed code.
- `pg-add-node-is-check-then-act` — `PgApi.add_node` performs a `SELECT 1` existence check followed by `INSERT` inside one transaction with no `FOR UPDATE`, so concurrent callers can both pass the check and race on the `(id, domain_id)` primary key.
- `pubsub-signals-with-network-write-boundary` — `reasons/pubsub.py:3–5` documents that change events are published only after `_with_network` write transactions complete and save, identifying that function as the commit and event-ordering boundary.
- `mind-service-client-has-no-write-retry` — `reasons/mind_service.py:push_belief` issues a single `urlopen` POST with only 401 handling; there is no retry, backoff, or conflict-status branch observable in the file.
