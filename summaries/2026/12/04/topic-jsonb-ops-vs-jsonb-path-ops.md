---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Compare the default `jsonb_ops` (supports `@>`) against `jsonb_path_ops` (smaller, but only supports `@>`); the code currently relies on the default.

# jsonb_ops vs jsonb_path_ops in this codebase

## What the code actually does

Two GIN indexes on JSONB columns are created in `reasons/pg.py:85-86` (inside the `INDEXES` block executed by `PgApi.init_db`):

```sql
CREATE INDEX IF NOT EXISTS idx_rms_justifications_antecedents
    ON rms_justifications USING gin(antecedents);
CREATE INDEX IF NOT EXISTS idx_rms_justifications_outlist
    ON rms_justifications USING gin(outlist);
```

No operator class is named, so PostgreSQL uses its **default jsonb GIN opclass, `jsonb_ops`**. The codebase has **zero** occurrences of `jsonb_path_ops` (confirmed by `search_jsonb_ops_definitions` returning `total_count: 0`).

Containment (`@>`) is the only JSONB query pattern this backend actually issues against those two columns:

- `reasons/pg.py:1676` — `... AND NOT outlist @> %s::jsonb` (idempotent append)
- `reasons/pg.py:3270` — `... AND (antecedents @> %s::jsonb OR outlist @> %s::jsonb)` (used at `3263` with the comment *"Use JSONB containment: antecedents @> '[\"node_id\"]'"*)

There is also a `<@` at `reasons/pg.py:1205` (`n.metadata->'access_tags' <@ %s::jsonb`), but `metadata` has no GIN index and the expression is on the left-hand side, so it is irrelevant to this comparison (see below).

## The two opclasses

| | `jsonb_ops` (default) | `jsonb_path_ops` |
|---|---|---|
| Who uses it when you write `USING gin(col)` | **You**, today at `pg.py:85-86` | — |
| Supports `@>` on the whole doc / array | ✅ | ✅ |
| Supports `?`, `?\|`, `?&` (key/existence) | ✅ | ❌ |
| Supports JSONPath `@?`, `@@` | ✅ | ⚠️ only with older/specific paths |
| Supports `<@` in the `column <@ const` shape | ❌ | ❌ |
| Index size | baseline | typically ~40–50 % smaller |
| `@>` lookup speed | baseline | generally faster (fewer hashed keys per row) |

The key nuance vs. the question's framing: **both opclasses support `@>`**. `jsonb_path_ops` is described as "only supports `@>`" because it *loses* the existence operators (`?`, `?|`, `?&`) that `jsonb_ops` gives you. Since this code only ever runs `@>` against `antecedents` and `outlist`, `jsonb_path_ops` is a legitimate drop-in optimization for those two indexes.

## Is `jsonb_path_ops` safe here?

Checked against the actual predicates:

1. **No existence operators.** `search_containment_queries` searched for `@>|\?\||\?&|jsonb_path_query|jsonb_path_exists` and returned only `@>` hits — no `?`, `?|`, `?&`, or JSONPath calls anywhere in `reasons/pg.py`. So `jsonb_path_ops` will not break any current query.
2. **`<@` at `pg.py:1205` is a red herring.** It targets `n.metadata->'access_tags'` which has no GIN index in `INDEXES` (`pg.py:79-86`), so it was never served by either opclass. Leaving it unchanged is fine.
3. **`antecedents`/`outlist` are JSONB arrays of strings**; `@> '["node_id"]'` is exactly the shape `jsonb_path_ops` is optimized for.

So the only reason to keep the default today is "no reason to change"; the correctness reason doesn't apply.

## The migration trap

`CREATE INDEX IF NOT EXISTS` (used at `pg.py:85-86`) matches **by name only**. Editing the string to say `USING gin(antecedents jsonb_path_ops)` will *not* affect databases that already ran `init_db()`; the existing index with the same name is left alone. A safe rollout requires one of:

- `DROP INDEX idx_rms_justifications_antecedents;` then `CREATE INDEX CONCURRENTLY ... USING gin(antecedents jsonb_path_ops);`
- Or create a *new* index name (e.g. `idx_rms_justifications_antecedents_v2`), backfill, then drop the old one.
- `REINDEX INDEX CONCURRENTLY` **will not work** — REINDEX preserves the opclass unless you use `REINDEX (opclass)`? No: plain `REINDEX` keeps the existing class. You must drop/recreate (or use `ALTER INDEX ... SET (?)` — which doesn't exist). So drop/recreate is required.

Note also that `init_db` is executed as a plain `cur.execute(INDEXES)` in a transaction (`pg.py:117-119`); `CREATE INDEX CONCURRENTLY` cannot run inside a transaction, so the migration script must be handled outside `init_db` or broken into its own autocommit path.

## Verdict

For this codebase, `jsonb_path_ops` on the two indexes (`pg.py:85-86`) would be a safe size/latency win for the `@>`-only access pattern at `pg.py:1676` and `pg.py:3270`. The current default `jsonb_ops` costs a bit of storage and doesn't buy anything because no query uses the extra operators it enables. The main work is the migration path, not the code change.

## Topics to Explore

- [file] `reasons/pg.py` — Source of the `INDEXES` constant (lines 78-87) and all three `@>` call sites; the whole optimization hinges on this file
- [function] `reasons/pg.py:init_db` — Where `INDEXES` is executed; the `IF NOT EXISTS` semantics here are what make an opclass migration non-trivial
- [general] `jsonb-opclass-migration` — Design the `DROP INDEX` + `CREATE INDEX CONCURRENTLY` rollout (and how it interacts with `init_db`'s transaction) before shipping a switch to `jsonb_path_ops`
- [file] `tests/test_pg.py` — Tests that exercise the `@>` paths at `pg.py:1676` and `pg.py:3270`; use them to benchmark query plans before/after
- [general] `jsonb-access-tags-query` — The `<@` at `pg.py:1205` on `metadata->'access_tags'` is unindexed; consider whether a `jsonb_ops` expression index (or `jsonb_path_ops` if rewriteable as `@>`) is warranted

## Beliefs

- `gin-jsonb-indexes-default-to-jsonb-ops` — `reasons/pg.py:85-86` creates GIN indexes on `antecedents` and `outlist` with no opclass, so PostgreSQL uses `jsonb_ops`.
- `jsonb-path-ops-enables-smaller-gin-index` — `jsonb_path_ops` is a drop-in replacement for `jsonb_ops` on these two columns because only the `@>` operator is used (per `pg.py:1676` and `pg.py:3270`).
- `no-jsonb-existence-operators-are-used` — A search for `?`, `?|`, `?&`, `jsonb_path_query`, and `jsonb_path_exists` returns zero matches in `reasons/pg.py`, so `jsonb_ops`-only features are unused.
- `jsonb-path-ops-is-not-referenced` — `jsonb_path_ops` appears nowhere in the codebase (`search_jsonb_ops_definitions` returns `total_count: 0`).
- `if-not-exists-prevents-opclass-migration` — `CREATE INDEX IF NOT EXISTS` at `pg.py:85-86` will not alter a pre-existing index, so switching opclasses requires an explicit `DROP INDEX` / `CREATE INDEX CONCURRENTLY` outside `init_db`.
