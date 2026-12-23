---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Evaluate changing to `key LIKE %s` with `"repo:%"` as a parameter to avoid escaping.

# Evaluation: Parameterizing the `repo:%` LIKE pattern (`reasons/pg.py:1067`)

## What's there today

```python
# reasons/pg.py:1067
"WHERE domain_id = %s AND key LIKE 'repo:%%'",
```

This module requires **psycopg v3** (module docstring and the `import psycopg` guard at the top of `reasons/pg.py`), and psycopg parses the *entire* query template for `%s`-style placeholders — including inside quoted SQL string literals. So a literal `%` in the template must be doubled to `%%`, and the server ultimately receives `key LIKE 'repo:%'` (a prefix match). The table being filtered is almost certainly `rms_network_meta` — it's the only table in `SCHEMA` with both `key` and `domain_id` columns — meaning the PG backend stores the repo registry as `repo:`-prefixed meta rows, unlike the SQLite backend, which has a dedicated `repos` table (see `reasons/storage.py` `SCHEMA` and the `SELECT name, path FROM repos` in `Storage.load`).

## The proposed change

```python
# Before (line 1067)
cur.execute(
    "... WHERE domain_id = %s AND key LIKE 'repo:%%'",
    (pid,),
)

# After
cur.execute(
    "... WHERE domain_id = %s AND key LIKE %s",
    (pid, "repo:%"),
)
```

**This is semantically identical**, for three reasons:

1. **Bind values bypass placeholder parsing.** psycopg only scans the *template* for `%` markers; parameter values are sent as bind parameters and never parsed. A single `%` in `"repo:%"` passes through untouched. Lines 2222 and 2704 already prove this idiom works in this exact file.
2. **No NULL edge case.** `key` is `NOT NULL` in `rms_network_meta`, so `LIKE` can't silently miss rows.
3. **No ESCAPE semantics to preserve.** The grep found zero `ESCAPE` clauses in `pg.py`, so both forms use default wildcard behavior. The pattern contains no `_` (the other wildcard), and it's a hardcoded constant, so wildcard-injection isn't a concern here.

## Consistency argument (the strongest reason to do it)

Of the seven `LIKE`/`ILIKE` sites in `reasons/pg.py`, **five already bind the pattern as a parameter** (lines 747, 756, 1189, 2222, 2704). Only **1067 and 2208** (`'%%:active'`) inline escaped literals. Converting both would:

- Align the outliers with the file's dominant idiom.
- Leave **zero `%%` sequences** in the module (the grep confirms these are the only two), eliminating a classic foot-gun — a lone `%` in a template raises a psycopg formatting error, and a stray `%s` inside a literal silently consumes a parameter.
- Make the pattern read literally in Python source (`"repo:%"`) instead of requiring the reader to mentally un-double it.

## Caveats worth weighing

- **Query planning:** PostgreSQL can derive a B-tree prefix range for `LIKE 'repo:%'` only when the pattern is a plan-time constant *and* the index supports it. `rms_network_meta`'s PK is `(key, domain_id)` with the default text opclass, which supports LIKE prefix scans only under C collation — so neither form gets that optimization in typical deployments. The table is metadata-scale anyway. This concern only matters if the idiom were applied to a large table like `rms_nodes` with a `text_pattern_ops` index.
- **Scope:** Changing 1067 alone leaves 2208 (`'%%:active'`) as a mixed idiom. Do both, or note why not.
- **Future dynamic patterns:** parameters prevent SQL injection but do **not** neutralize `%`/`_` wildcards. Fine for this constant; a caution for the user-facing sites at 1189/2222/2704.

## What the observations don't show

The `read_pg_module` result only covers lines 0–499 of 3738, so the **enclosing function of line 1067, the full SQL statement, and its callers are not visible** — likewise for the context around 2208. Before editing, read `reasons/pg.py` around lines ~1050–1080 and ~2195–2230, and confirm test coverage for the repo-listing path (the SQLite counterpart is `Storage.load`'s repos block).

## Verdict

**Recommended.** Safe, behavior-preserving, more consistent with the 5-of-7 majority pattern in the same file, and it retires the `%%` escaping idiom entirely from the module. Apply it to line 2208 in the same pass.

---

## Topics to Explore

- [file] `reasons/pg.py` — Read lines ~1050–1080 and ~2195–2230 to see the full statements and enclosing methods at the two `%%` sites (1067, 2208); the returned content stopped at line 500.
- [function] `reasons/storage.py:Storage.load` — Compare the SQLite repo-loading path (`SELECT name, path FROM repos`) to understand why the PG backend encodes repos as `repo:`-prefixed `rms_network_meta` rows instead of a dedicated table.
- [general] `psycopg3-server-side-binding` — How psycopg3 converts `%s` to `$n` placeholders and why `%%` escaping applies even inside quoted SQL literals, for both server-side and client-side cursors.
- [general] `like-prefix-index-strategies` — When PostgreSQL can use a B-tree index for `LIKE 'prefix%'` (C collation, `text_pattern_ops`, `pg_trgm`), and how bind parameters change the plan — relevant if this idiom migrates to large tables like `rms_nodes`.
- [general] `like-wildcard-injection` — Bound parameters prevent SQL injection but not `%`/`_` wildcard semantics; audit whether the patterns bound at pg.py:1189, 2222, and 2704 are ever user-supplied.

## Beliefs

- `psycopg-template-parsing-spans-sql-literals` — psycopg3 scans the entire query template for `%` placeholders, including inside quoted SQL string literals, which is why `reasons/pg.py:1067` writes the LIKE wildcard as `%%`.
- `pg-parameterizes-five-of-seven-like-patterns` — Five of the seven `LIKE`/`ILIKE` sites in `reasons/pg.py` bind their pattern via `%s` (lines 747, 756, 1189, 2222, 2704); only 1067 and 2208 inline escaped literals.
- `bound-repo-percent-yields-identical-matches` — `key LIKE %s` with the value `"repo:%"` returns exactly the same rows as the current `key LIKE 'repo:%%'`, because bind values bypass placeholder parsing and no `ESCAPE` clause alters wildcard semantics.
- `pg-encodes-repos-as-meta-rows` — `reasons/pg.py:1067` filters `rms_network_meta` (the only table in the module with both `key` and `domain_id` columns), so the PG backend stores repos as `repo:`-prefixed meta rows rather than in a dedicated table like SQLite's `repos`.
- `pg-contains-exactly-two-double-percent-sites` — `reasons/pg.py` contains exactly two `%%` sequences (lines 1067 and 2208); converting both to bound parameters would leave the module with none.
