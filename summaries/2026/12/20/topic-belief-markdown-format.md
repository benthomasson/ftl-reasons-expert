---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: The implicit column-0, closed-set contract this function relies on.

# The Implicit Column-0, Closed-Set Contract in `reasons/pg.py`

## First, a caveat about "this function"

The observations never capture a complete function body. The only "column" hits anywhere in the codebase are four string-literal lines in `reasons/pg.py` (135–136 and 142–143), which reconstruct to two schema-guard queries:

```python
# ~line 135: hardcoded check
"SELECT column_name FROM information_schema.columns "
"WHERE table_name = 'rms_nodes' AND column_name = 'source_url'"

# ~line 142: parameterized check
"SELECT column_name FROM information_schema.columns "
"WHERE table_name = 'rms_nodes' AND column_name = %s",
```

These are almost certainly the bodies of column-existence guards — a hardcoded `source_url` check and a generic `_column_exists(name)`-style helper — used to make schema migrations idempotent ("`ALTER TABLE ... ADD COLUMN` only if absent"). Everything below is the contract those queries *imply*; the function's signature, callers, and result-handling code were not captured, so parts of this are reconstruction, flagged as such.

## Contract 1: Column-0 (positional result access)

Each query selects **exactly one column**, so the result set is either empty or a single 1-tuple. The caller almost certainly does one of:

```python
row = cur.fetchone()
exists = row is not None          # row-presence check
# or
exists = bool(row and row[0])     # index-0 value check
```

Both forms rely on unstated mechanics:

- **Row shape.** The driver must return positionally-indexed tuples. The `%s` placeholder at line 143 indicates a DB-API paramstyle like psycopg2's (Postgres) — sqlite3 uses `?`. The "value lives at index 0" assumption is a silent coupling between query text and consumer, with no named binding and no compiler help. Anyone editing the SELECT list (adding a leading column, aliasing) silently changes what `row[0]` means.
- **A tautology hazard.** Because the `WHERE` clause already pins `column_name = <name>`, the value at index 0 is the queried name echoed back — known *a priori*. `row[0]` carries zero information beyond row existence. Code that inspects it works, but only vacuously; the real signal is row presence. Mixing the two check styles is a latent bug class (a NULL/empty value at column 0 would make `row[0]` falsy while the column still exists).

## Contract 2: The closed set (enumerated columns and schema states)

The `WHERE` clauses enumerate a **closed universe**:

- **One table**: `'rms_nodes'`, hardcoded. Note the legacy `rms_` prefix — CLAUDE.md documents the rename *rms → reasons*, but the physical schema kept the old name, and this query bakes that in.
- **A fixed list of columns**: the `'source_url'` literal (line 136) plus whatever feeds the `%s` on line 143. There is no `SELECT *`, no dynamic schema discovery — the function can only answer questions about columns someone explicitly listed.

Consequences:

1. Columns present in the DB but absent from the closed set are **invisible** — no guard fires for them.
2. Adding a required column means extending the closed set *in code* and shipping a new guard; an old binary simply cannot know about new columns.
3. The **set of possible schema states** is also implicitly closed. The guards implement version-detection-by-column-presence, which can only distinguish the historical states the developers anticipated. A database in an unanticipated state (manually altered, forked schema) collapses into the nearest recognized state and may be mis-migrated.

## How the two contracts interlock

The guards exist to make schema evolution **append-only and idempotent**: check membership in the closed set of expected columns, `ADD COLUMN` if missing. `ADD COLUMN` appends to the *end* of the table — which is exactly what keeps any downstream positional access (e.g., a `SELECT *` consumer treating `row[0]` as the node ID) stable. In other words, the closed-set check at pg.py:135–143 is likely what *protects* a column-0 positional contract elsewhere (probably `reasons/storage.py`). Break the idempotency — run the `ALTER` twice (error) or skip it (missing column at the expected index) — and both contracts fail together. Note this downstream half is inference: `storage.py`'s row-handling code was not captured.

## Environmental fine print

- `information_schema.columns` is standard SQL supported by PostgreSQL — **not available in SQLite**. Yet CLAUDE.md's design decisions say "SQLite (not markdown) for ACID transactions," with storage in `reasons/storage.py` + `reasons.db`. So `pg.py` is an undocumented Postgres-specific path (it's absent from CLAUDE.md's project-structure listing, and there's no `test_pg.py` in the test listing).
- `source_url` on a nodes table smells like support for the staleness features (`check_stale.py`, `hash_sources` in CLAUDE.md) — i.e., the closed set of columns grows feature by feature.
- This codebase has a broader culture of *implicit* closed sets: the node status domain is just `{IN, OUT}` (CLAUDE.md: "No STALE status"), nogood IDs are derived from sorted node-ID sets (`tests/test_nogood_id.py`), and none of it is enforced by types or documented as a set — it's convention all the way down.

## Where the observations mislead, and what's missing

- Every `[Cc]losed` grep hit is a false positive for our purposes: quotation-mark handling (`reasons/check_quotes.py:10`, `tests/test_check_quotes.py:105–111`), an unclosed brace in a prompt template (`tests/test_derive.py:1097`), and prose ("closed last sprint", `tests/test_api.py:946`). Nothing documents a "closed set" — the contract is purely implicit in the query structure.
- `read_derive_module` read the 3-line shim `reasons_lib/derive.py`, not `reasons/derive.py` itself. If the function in question actually lives in `reasons/derive.py` (test_derive.py runs past line 1097, so it's substantial), we have essentially none of its source, and "column-0 / closed-set" might instead describe LLM-output parsing (first field of a row; node IDs constrained to the network's existing — closed — node set). Can't rule that out.

To be precise, we'd need: the full `reasons/pg.py` (names, `fetchone`/`row[0]` handling, callers); the origin of the `%s` parameter (the actual closed set of column names); `reasons/storage.py`'s DDL and row-access style for `rms_nodes`; and the real `reasons/derive.py`.

## Topics to Explore

- [file] `reasons/pg.py` — Read the full module to recover the guard function signatures, the fetchone/row[0] result handling, and the callers that feed the `%s` parameter — the actual closed set of column names lives there.
- [file] `reasons/storage.py` — Compare the SQLite schema and row-access patterns for `rms_nodes` against pg.py's Postgres guards; this reveals whether positional (column-0) access really exists downstream.
- [file] `reasons/derive.py` — The real module behind the `reasons_lib/derive.py` shim; the alternative candidate for "this function," absent from CLAUDE.md's structure listing.
- [function] `reasons/network.py:add_nogood` — The codebase's other implicit closed-set convention: content-based IDs derived from sorted node-ID sets (see `tests/test_nogood_id.py`).
- [general] `schema-migration-protocol` — How column additions are gated and versioned across the repo; whether the closed set of historical schema states is recorded anywhere (migration list, CHANGELOG).

## Beliefs

- `pg-column-guards-query-information-schema` — reasons/pg.py:135–143 issues two `information_schema.columns` existence checks against table `rms_nodes`: one hardcoded to column `source_url`, one parameterized via `%s`.
- `pg-guards-require-postgres` — `information_schema` is unavailable in SQLite, so these guards cannot run against the project's default `reasons.db` and require a PostgreSQL connection.
- `rms-nodes-retains-legacy-prefix` — The physical table name `rms_nodes` keeps the pre-rename `rms` prefix even though CLAUDE.md documents the rename from "rms" to "reasons".
- `nogood-id-maps-to-sorted-node-ids` — `add_nogood` derives content-based IDs from the sorted member node IDs joined by dashes, appending `-2` for duplicates (tests/test_nogood_id.py).
- `derive-shim-reexports-reasons-derive` — `reasons_lib/derive.py` is a 3-line backwards-compatibility shim that only re-exports `reasons.derive`.
