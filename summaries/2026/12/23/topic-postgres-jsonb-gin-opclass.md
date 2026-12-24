---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Understand default `jsonb_ops` GIN behavior and which JSONB operators are indexable versus which force sequential scans.

# `jsonb_ops` GIN behavior and indexable JSONB operators

## What the observations tell us — and what they can't

The scan came back essentially empty for this topic. Every pattern search returned `total_count: 0`:

- JSONB identifiers (`jsonb|JSONB|Jsonb`) — 0 matches
- GIN/opclass DDL (`jsonb_ops|jsonb_path_ops|CREATE INDEX|USING gin`) — 0 matches
- Indexable operators (`@>`, `?&`, `?|`, `@?`, `@@`, `?`) — 0 matches
- Extraction operators (`->`, `->>`, `#>`, `#>>`, `jsonb_extract_path`, `jsonb_path_query`, `jsonb_path_match`) — 0 matches
- Documentation mentions and scan-behavior comments (`sequential`, `recheck`, `EXPLAIN`, …) — 0 matches

The only files surfaced are two 3-line re-export shims, each with a single meaningful line:

- `reasons_lib/storage.py:1` — `from reasons.storage import *  # noqa: F401,F403`
- `reasons_lib/pg.py:1` — `from reasons.pg import *  # noqa: F401,F403`

So within the scanned surface, **this codebase contains zero JSONB usage** — no jsonb columns, no operators, no GIN DDL, no `EXPLAIN` commentary. Two possible readings:

1. The project genuinely doesn't use JSONB (e.g., `reasons.pg` builds plain relational queries), or
2. The JSONB code lives where the scan didn't reach.

**What's missing to decide:** the actual implementations behind the shims (`reasons/storage.py` and `reasons/pg.py`, or the package `__init__.py`s if they're packages), any `*.sql`/migration files where `CREATE INDEX` would live, and any ORM schema definitions. Note also that the zero-match result doesn't distinguish "no JSONB" from "JSONB behind the import boundary" — the shims at `reasons_lib/storage.py:1` and `reasons_lib/pg.py:1` guarantee that everything interesting is one import hop away.

Until we can read those modules, here's the mental model to carry in.

## What `USING gin (col)` actually gives you

```sql
CREATE INDEX idx_events_payload ON events USING gin (payload);
```

No opclass named → PostgreSQL uses the default GIN opclass for `jsonb`: **`jsonb_ops`**.

What it indexes: every **key** and every **scalar value** (string, number, boolean, null) in every document, each as an independent index entry. Crucially, **structure is discarded** — the index knows a document contains the entries `a`, `b`, and `1`, but not that `1` sits at path `a.b`.

Consequences:

- **Size:** one entry per key + value per document → large indexes on wide JSON.
- **Lossy scans:** `payload @> '{"a": {"b": 1}}'` decomposes into "must contain entries `a`, `b`, `1`". A row like `{"a": "x", "b": 1}` satisfies the entry requirement but not real containment, so GIN returns a **superset** and the executor re-verifies each candidate heap tuple:

  ```
  Bitmap Heap Scan on events
    Recheck Cond: (payload @> '{"status":"open"}'::jsonb)
    ->  Bitmap Index Scan on idx_events_payload
          Index Cond: (payload @> '{"status":"open"}'::jsonb)
  ```

  No false negatives — correctness holds; you pay the recheck.
- The `?` family has the mirror-image problem: `?` matches only **top-level** keys and array elements, but the index contains keys at *all* depths (and string values), so nested keys generate candidates that fail recheck.

## Operators the GIN index can use

With default `jsonb_ops`:

- `@>` — containment
- `?` — string exists as a top-level key or array element
- `?|` — any of the strings exist
- `?&` — all of the strings exist
- `@?` — jsonpath designates at least one value (PG 12+)
- `@@` — jsonpath predicate evaluates true (PG 12+)

The opt-in `jsonb_path_ops` (`USING gin (payload jsonb_path_ops)`) stores hashes of each **(path, value) pair** instead of bare keys/values: much smaller index, typically faster `@>`, but it supports only `@>`, `@?`, and `@@` — no `?` family.

Important subtlety: **operators are indexable; their function equivalents are not**. `payload @@ '$.a < 3'::jsonpath` can use the GIN index; `jsonb_path_match(payload, '$.a < 3'::jsonpath)` cannot, because GIN support hangs off operator strategies, not function calls. Same for `jsonb_path_exists` vs `@?`, and `jsonb_extract_path(_text)` vs `#>`/`#>>`.

## Operators that force sequential scans

No GIN strategy exists for:

- `->` and `->>` — key/index extraction
- `#>` and `#>>` — path extraction
- `@<` — contained-by. GIN can't search it directly, but `col @< const` ≡ `const @> col`, which *is* searchable — rewrite it yourself; the planner won't.
- `=` — jsonb equality is served by the separate btree/hash opclasses, not GIN
- The extraction/path-query functions: `jsonb_extract_path`, `jsonb_extract_path_text`, `jsonb_path_query`, `jsonb_path_query_first`, `jsonb_path_query_array`

The classic trap:

```sql
-- Seq scan: ->> has no GIN support
SELECT * FROM events WHERE payload->>'status' = 'open';

-- Can use the GIN index:
SELECT * FROM events WHERE payload @> '{"status": "open"}'::jsonb;

-- Or needs its own expression index (btree):
CREATE INDEX ON events ((payload->>'status'));
-- (or a STORED generated column + btree, PG 12+)
```

Caveat on the rewrite: they are *not* perfectly equivalent. Array containment semantics mean `payload @> '{"status": "open"}'` also matches `{"status": ["open", "x"]}`, while `payload->>'status' = 'open'` doesn't.

Two final planner realities: (1) *indexable* ≠ *used* — small tables and low-selectivity predicates still seq-scan, and `EXPLAIN (ANALYZE, BUFFERS)` is the only arbiter; (2) a GIN index never helps `->>` in the SELECT list or `ORDER BY` — only filter/join predicates using the supported operators. (Naming trap: the default **btree** opclass for jsonb is also called `jsonb_ops` — same name, different opclass, supports `=`/ordering.)

## When we read the real modules

- Grep `reasons/pg.py`, `reasons/storage.py`, and migrations for `->>`, `@>`, `CREATE INDEX`, `gin`.
- Any dynamically built `WHERE col->>'k' = ...` is a latent seq scan on a large table — rewrite to `@>` or add an expression index.
- Any `USING gin` without an explicit opclass is `jsonb_ops` by default — check whether that matches the query mix (`?`-heavy queries need `jsonb_ops`; `@>`-only workloads may prefer `jsonb_path_ops`).

## Topics to Explore

- [repo] `reasons` — The package both shims re-export; the real storage and PostgreSQL code lives here, so it's the only place JSONB columns, GIN DDL, or operator usage could hide.
- [file] `reasons/pg.py` — The PostgreSQL-specific module behind `reasons_lib/pg.py:1`; inspect how queries are constructed and whether WHERE predicates use `->>` versus `@>`.
- [file] `reasons/storage.py` — The storage abstraction behind `reasons_lib/storage.py:1`; schema/model definitions here would reveal any jsonb columns and index declarations.
- [general] `operator-indexability-matrix` — Run `EXPLAIN ANALYZE` for each jsonb operator against a scratch table to see Index Scan + Recheck Cond versus Seq Scan empirically rather than from memory.
- [general] `containment-rewrite-vs-expression-index` — Weigh `col @> '{"k":"v"}'` rewrites against btree expression indexes on `(col->>'k')`, including the array-containment false-match caveat.

## Beliefs

- `reasons-lib-shims-re-export-reasons-packages` — `reasons_lib/storage.py:1` and `reasons_lib/pg.py:1` each contain only a star-import re-export (`from reasons.storage import *` / `from reasons.pg import *`); no query or index logic lives in the shims.
- `scanned-surface-has-zero-jsonb-references` — Every pattern search for jsonb types, GIN opclasses/DDL, indexable operators, extraction operators, and scan-behavior comments returned zero matches in the scanned files.
- `gin-default-opclass-for-jsonb-is-jsonb-ops` — `CREATE INDEX ... USING gin` on a jsonb column without an opclass uses `jsonb_ops`, which indexes every key and scalar value separately and records no structure, making `@>` scans lossy (superset + `Recheck Cond` in EXPLAIN).
- `jsonb-ops-supports-six-search-operators` — jsonb_ops supports `@>`, `?`, `?|`, `?&`, `@?`, and `@@`; jsonb_path_ops supports only `@>`, `@?`, and `@@`.
- `extraction-operators-lack-gin-support-strategies` — `->`, `->>`, `#>`, `#>>`, and the extraction/path-query functions (`jsonb_extract_path`, `jsonb_path_query`, `jsonb_path_match`) cannot use a jsonb GIN index, so predicates on them require a rewrite to `@>` (or a separate expression index) to avoid sequential scans.
