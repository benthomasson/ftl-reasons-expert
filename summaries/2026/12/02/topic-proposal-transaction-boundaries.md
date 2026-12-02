---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Investigate how proposal mutations and network truth-value changes are or are not atomic across separate SQLite connections.

## Summary

The visible code does **not** establish atomicity between proposal mutations and network truth-value changes across separate SQLite connections.

The architecture separates:
- **In-memory TMS mutation** in `reasons/network.py`
- **SQLite persistence** in `reasons/storage.py`
- **Proposal parsing/formatting** in `reasons/propose_update.py`

SQLite transactions are scoped to a single connection. If proposal-row updates and network truth-value/node updates use different `sqlite3.Connection` objects, they cannot commit as one atomic unit. If they share the same `Storage.conn` and are wrapped in one transaction, they can be atomic — but that wrapper and the proposal-acceptance flow are not visible in the provided observations.

Also, the grep results reporting zero `sqlite3` or transaction matches are unreliable: `reasons/storage.py` visibly imports `sqlite3`, calls `sqlite3.connect`, and calls `commit()`.

## What the code shows

### 1. `Storage` owns one SQLite connection per instance

In `reasons/storage.py:126-133`, `Storage.__init__` does:

```python
self.conn = sqlite3.connect(str(self.db_path))
self.conn.execute("PRAGMA journal_mode=WAL")
self.conn.execute("PRAGMA foreign_keys=ON")
self._init_schema()
```

So a `Storage` object has one connection: `self.conn`. WAL mode at `reasons/storage.py:131` improves read/write concurrency, but it does **not** provide cross-connection atomic commits.

The module docstring at `reasons/storage.py:3-4` claims:

> ACID transactions ensure propagation cascades are atomic.

That is an intent statement. The provided first 200 lines do not show a transaction wrapper around a full propagation cascade. The only visible `commit()` calls are in migration/setup code at `reasons/storage.py:167` and `reasons/storage.py:189`.

Also, `PROPOSALS_SCHEMA` is defined at `reasons/storage.py:95-120`, but the visible `_init_schema` at `reasons/storage.py:140` executes only `SCHEMA`. It does not execute `PROPOSALS_SCHEMA` in the observed lines. That means the proposal-table initialization path is outside the observed snippet, so we cannot yet tell whether proposals are stored through the same `Storage.conn` or a separate connection/store.

### 2. Network truth-value changes are in-memory mutations

`reasons/network.py` mutates node state without any SQLite calls.

- `Network.add_node` at `reasons/network.py:71-146` inserts into `self.nodes`, updates dependents, computes `node.truth_value`, and logs.
- `Network.retract` at `reasons/network.py:148-179` sets `truth_value = "OUT"`, writes metadata, timestamps, logs, and propagates to dependents.
- `Network.assert_node` at `reasons/network.py:181-200` sets `truth_value = "IN"`, clears retraction metadata, timestamps, logs, and propagates.

These methods return changed node IDs, but they do not persist anything themselves. Persistence must be layered on afterward by `Storage` or a higher-level command. That separation means atomicity is not automatic: the caller must ensure that the in-memory mutation and the DB write happen as one unit of work.

### 3. Proposal parsing does not mutate the database

In `reasons/propose_update.py`:

- `format_belief_for_update` around `reasons/propose_update.py:93-161` only reads a `nodes` dict and formats text.
- `parse_update_proposals` around `reasons/propose_update.py:164-200+` only validates LLM JSON and returns Python dicts.

No database writes are visible in the provided portions of `propose_update.py`. The likely mutation point is elsewhere: accepting a proposal, updating `proposals.status`, and applying the corresponding network change.

### 4. Tests do not cover storage atomicity

`tests/test_network.py` tests in-memory propagation behavior. `tests/test_propose_update.py` tests formatting and parsing. Neither observed test file exercises a proposal-acceptance transaction that updates both proposal rows and network truth values.

## Atomicity analysis

SQLite atomicity is per connection. If the application does:

```python
proposal_conn.execute("UPDATE proposals SET status='accepted' ...")
proposal_conn.commit()

network_conn.execute("UPDATE nodes SET truth_value='OUT' ...")
network_conn.commit()
```

then there are two independent commits. A failure between them leaves a partially applied state: the proposal says accepted, but the network change did not happen — or vice versa.

If the application instead uses one connection:

```python
with storage.conn:
    storage.conn.execute("UPDATE proposals SET status='accepted' ...")
    storage.conn.execute("UPDATE nodes SET truth_value='OUT' ...")
    storage.conn.execute("INSERT INTO propagation_log ...")
```

then those writes can be atomic **provided** all affected network rows and propagation-log rows are written through the same connection and transaction.

The visible code does not show that transaction boundary. It also does not show the proposal-acceptance method, so we cannot confirm whether it uses `Storage.conn`, creates a new `sqlite3.connect`, or uses a separate proposal store.

Therefore, based on the observations:

- **Across separate SQLite connections:** proposal mutations and network truth-value changes are **not atomic** by default. SQLite has no cross-connection two-phase commit. WAL does not change this.
- **Across the same connection:** atomicity is possible, but not demonstrated. It requires a single transaction spanning proposal status updates, node/justification writes, and propagation-log writes.
- **As written in the visible code:** atomicity is not an enforced architectural invariant. It depends on the unseen call site.

## What is missing

To conclusively verify atomicity, inspect:

- `reasons/storage.py` lines 200-482 for proposal CRUD, network save/load methods, and transaction wrappers.
- The proposal acceptance command or function that changes `proposals.status` and applies `Network.retract`, `Network.assert_node`, `Network.add_node`, or nogood changes.
- Any additional `sqlite3.connect` calls or separate proposal-store class.
- Tests that simulate failure between proposal update and network persistence.

## Topics to Explore

- [file] `reasons/storage.py` — Read lines 200-482 to find proposal CRUD, save/load methods, and any explicit `commit`/`rollback` or transaction context manager.
- [function] `reasons/storage.py:Storage` — Determine whether proposal mutations and network truth-value writes share `self.conn` and are committed together.
- [general] `proposal-acceptance-flow` — Trace where an accepted proposal updates `proposals.status` and applies the corresponding network mutation and propagation cascade.
- [general] `sqlite-transaction-boundaries` — Search for `BEGIN IMMEDIATE`, `with self.conn`, `commit`, and `rollback` around multi-table mutations.
- [file] `reasons/propose_update.py` — Review `propose_updates` beyond line 200 to see whether proposal creation writes to SQLite or only returns proposal objects.

## Beliefs

- `storage-uses-one-sqlite-connection-per-instance` — `Storage.__init__` at `reasons/storage.py:126-133` calls `sqlite3.connect` once and stores it as `self.conn`.
- `network-mutations-are-in-memory-only` — `Network.add_node`, `Network.retract`, and `Network.assert_node` in `reasons/network.py:71-200` mutate truth values and dependents without SQLite calls.
- `proposals-schema-is-not-executed-in-visible-init` — `reasons/storage.py:95-120` defines `PROPOSALS_SCHEMA`, but the visible `_init_schema` at line 140 executes only `SCHEMA`.
- `proposal-parser-does-not-persist` — `parse_update_proposals` in `reasons/propose_update.py:164-200+` returns validated dictionaries and performs no database writes.
- `wal-mode-is-not-cross-connection-atomicity` — `Storage.__init__` sets `PRAGMA journal_mode=WAL` at `reasons/storage.py:131`, which changes concurrency but does not make two SQLite connections commit atomically.
