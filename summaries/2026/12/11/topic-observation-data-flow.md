---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Trace what object actually supplies reason rows, where it is created, and whether it exposes any row-state information.

## Trace: who actually supplies "reason rows"?

### Key finding up front

**No object named for "reason rows" exists in this codebase.** The probes confirm this:

- `search_row_state_terms` (`row_factory|sqlite3\.Row|DictRow|RealDictRow|row_state|reason_rows|ReasonRow`) → **0 matches**
- `find_reason_row_symbol` (`ReasonRow`) → **0 definitions, count 0**
- `search_tests_for_reason_rows` (`ReasonRow|reason_rows|get_reasons|iter_reasons|list_reasons|row_state`) → **0 matches**

So the premise of the question is slightly off — there is no `ReasonRow` class, no `reason_rows` collection, and no object with an attribute called "row state". What exists instead is a two-layer pipeline: **SQL rows → `Network` / `Node` / `Justification` objects**, and the API only ever exposes the second layer.

### Layer 1 — SQL rows (where they come from)

**SQLite path** (`reasons/storage.py`, first 350 of 516 lines shown):

- The single connection is created in `Storage.__init__`:
  ```python
  self.conn = sqlite3.connect(str(self.db_path))
  self.conn.execute("PRAGMA journal_mode=WAL")
  self.conn.execute("PRAGMA foreign_keys=ON")
  ```
  No `row_factory` is ever assigned. `self.conn.execute(...).fetchall()` therefore returns **plain `tuple` rows**. The schema that supplies these rows is `SCHEMA` (top of `storage.py`), notably `justifications` (`antecedents_json`, `outlist_json`, `label`, `content_hash`) — that table is the physical source of "reason" (why a node is IN/OUT).
- Because `save()` (also in the shown lines) rewrites `justifications` via `INSERT`, the only read path that materializes them back into objects must be `Storage.load()` — which is **not included** in the 350 lines returned, so we can't cite its exact `SELECT`/`fetchall` calls, only infer them from the schema and `__init__`.

**PostgreSQL path** (`reasons/pg.py`, first 300 of 3738 lines shown):

- `from psycopg.rows import dict_row` is imported at the top, but `PgApi.__init__` does **not** pass it:
  ```python
  self.conn = psycopg.connect(conninfo, autocommit=False)
  ```
  Cursors are created as `self.conn.cursor()` with no row factory. So rows here are also default tuples. The one caveat: if a caller passes an existing connection (`_owns_conn = False`), *they* could pre-configure `row_factory=dict_row` — the class itself does not.
- Example of the tuple shape in the PG path: `add_node` ends with
  ```python
  cur.execute("SELECT COUNT(*) FROM rms_nodes ...")
  premise_count = cur.fetchone()[0]
  ```
  — indexed tuple access, confirming no dict/row object.

### Layer 2 — the actual "reason" carrier at the API boundary

Everything the API returns flows through `_with_network` in `reasons/api.py`:

```python
cached = _network_cache.get(db_path)
if cached and mtime is not None and cached[0] == mtime and not write:
    self.network = cached[1]
else:
    self.store = Storage(db_path)
    self.network = self.store.load()
```

So the object that **actually supplies reason data to callers is a `Network` (from `.network import Network`)**, cached in `_network_cache`. The reason data lives on `Network.nodes[...].justifications` (list of `Justification`, itself from `.` in `reasons/__init__.py`) and on `Node.truth_value` (`IN`/`OUT`).

### Does it expose row-state information?

**No.** None of the three layers expose anything called "row state":

| Layer | Object | State-ish attributes | Row-state attribute? |
|---|---|---|---|
| SQL (SQLite) | `sqlite3.Connection` / tuple rows | none — tuples are immutable and positional | ✗ |
| SQL (Postgres) | `psycopg.Connection` / tuple rows | none unless caller supplies `dict_row` | ✗ |
| In-memory model | `Network` / `Node` / `Justification` | `truth_value`, `reviewed_at`, `verified_at`, `retracted_at` | ✗ |

The closest things to "row state" anywhere in the observed schema are:

- `nodes.truth_value` (`IN`/`OUT`) — **belief** state, not row state.
- `nodes.reviewed_at` / `verified_at` / `retracted_at` — lifecycle timestamps.
- `proposals.status` (`pending|accepted|rejected|withdrawn|stale`) — the only enumerated state column, but on the `proposals` table, not on reason/justification rows.

### What's missing from the observations

1. **`Storage.load()`** is not in the excerpt (lines 1–350 of 516; `save()` is shown, `load()` is not). The exact `SELECT` that reconstitutes `justifications` into `Justification` objects can't be quoted.
2. **`api.py` is truncated at 300/6702 lines** — any row-level reason accessor in the API (e.g., a function that queries `justifications` directly) may exist past line 300 and is invisible here.
3. **`search_storage_definitions` returned 0 matches** even though the same file visibly contains `class Storage:`. That probe appears to have been scoped or anchored incorrectly; treat its "no matches" result as unreliable.
4. **`reasons/__init__.py`** (where `Node`, `Justification`, `Nogood` are defined) was not read at all — so the exact attribute surface of the objects that *do* carry reason data is inferred from usage, not verified.

## Topics to Explore

- [function] `reasons/storage.py:Storage.load` — The missing half of the persistence round-trip; this is where `justifications`/`nogoods` tuples become `Node`/`Justification` objects.
- [file] `reasons/__init__.py` — Defines `Node`, `Justification`, `Nogood`; the real "reason" object model with no row-state attribute.
- [function] `reasons/api.py:_with_network` — Central factory for the cached `Network`; every API call's reason data passes through here.
- [function] `reasons/pg.py:PgApi._compute_truth` — Shows whether the Postgres path ever returns structured rows (it returns tuples, so far).
- [general] `proposals-status-lifecycle` — `proposals.status` is the only enumerated state field in the schema; likely what "row state" was conflated with.

## Beliefs

- `no-row-factory-is-configured` — Neither `Storage.__init__` (`reasons/storage.py`) nor `PgApi.__init__` (`reasons/pg.py`) passes a `row_factory`, so all `execute(...).fetchall()` results are plain tuples.
- `dict-row-imported-but-not-wired` — `dict_row` is imported in `reasons/pg.py` but is not applied in the visible connection/cursor creation.
- `reason-data-comes-from-network-not-rows` — Every API-level reason answer originates from a `Network` instance returned by `_with_network`, not from row objects.
- `network-instances-are-cached-by-mtime` — `_network_cache` in `reasons/api.py` keys the `Network` object by `(mtime, Network)`, so read-only calls reuse one object until the DB file changes.
- `no-reasonrow-symbol-exists` — Searches for `ReasonRow`, `reason_rows`, `iter_reasons`, `list_reasons`, and `row_state` return zero matches across `storage.py`, `api.py`, `pg.py`, `ask.py`, and tests.
