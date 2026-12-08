---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Why `'repo:%%'` is required with psycopg v3 parameter binding and what breaks if it's "fixed" to a single `%`.

## Why `'repo:%%'` is required

`reasons/pg.py` uses psycopg v3 (`reasons/pg.py:6`, import at `reasons/pg.py:16`, `_require_psycopg` at `reasons/pg.py:90`, `psycopg.connect` at `reasons/pg.py:107`). Psycopg v3 uses `%s`-style parameter placeholders. When `Cursor.execute(sql, params)` receives parameters, psycopg parses the SQL string for placeholders before sending the query to PostgreSQL. Any literal `%` that should reach PostgreSQL must therefore be written as `%%`; psycopg collapses it to one `%`.

At `reasons/pg.py:1067` the query is:

```sql
WHERE domain_id = %s AND key LIKE 'repo:%%'
```

Because the query also has `domain_id = %s`, it is a parameterized query. Psycopg sees:

- `%s` as the placeholder for `domain_id`
- `%%` as an escaped literal `%`

So the SQL that effectively reaches PostgreSQL is:

```sql
WHERE domain_id = $1 AND key LIKE 'repo:%'
```

That is the intended LIKE prefix match: keys beginning with `repo:`.

If someone “fixes” it to a single `%`:

```sql
WHERE domain_id = %s AND key LIKE 'repo:%'
```

psycopg v3 will treat the `%` before the closing quote as the start of an invalid placeholder. It will raise a `psycopg.ProgrammingError` before the query reaches PostgreSQL, typically with an error like `invalid placeholder in string` depending on the psycopg version. The method containing `reasons/pg.py:1067` would fail instead of returning repo-like keys. The observations do not show the enclosing method or its exception handling, so the exact user-facing symptom is not visible, but the database call itself breaks.

A cleaner alternative, if you want to avoid `%%`, is to parameterize the LIKE pattern itself:

```sql
WHERE domain_id = %s AND key LIKE %s
```

with parameters like `(domain_id, "repo:%")`. In that form, the `%` is inside the parameter value, so psycopg does not parse it as a placeholder.

## Topics to Explore

- [file] `reasons/pg.py` — Inspect the method around line 1067 and its actual `execute(...)` call to confirm parameters and error handling.
- [general] `psycopg3-placeholder-escaping` — Confirm the installed psycopg v3 version’s exact `%s` / `%%` rules and error message for unescaped `%`.
- [function] `reasons/pg.py:_require_psycopg` — Shows psycopg is optional and documents the required psycopg v3 dependency.
- [general] `parameterized-like-pattern` — Evaluate changing to `key LIKE %s` with `"repo:%"` as a parameter to avoid escaping.
- [file] `reasons_lib/pg.py` — This is only a compatibility shim re-exporting `reasons.pg`, so query logic belongs in `reasons/pg.py`.

## Beliefs

- `psycopg-v3-requires-escaped-percent-with-params` — When `Cursor.execute` is called with parameters, literal `%` in SQL text must be written as `%%`; psycopg converts it to `%` before execution.
- `reasons-pg-line-1067-escapes-like-percent` — `reasons/pg.py:1067` contains `key LIKE 'repo:%%'`, which becomes the server-side pattern `key LIKE 'repo:%'`.
- `single-percent-at-line-1067-causes-psycopg-placeholder-error` — Changing line 1067 to `'repo:%'` while still passing `domain_id` as a parameter causes psycopg to raise a placeholder-parsing error before PostgreSQL receives the query.
- `reasons-pg-uses-psycopg-v3` — `reasons/pg.py` imports `psycopg` and `dict_row` at lines 16–17 and connects via `psycopg.connect` at line 107.
- `reasons-lib-pg-re-exports-reasons-pg` — `reasons_lib/pg.py` is a backward-compatibility shim containing only `from reasons.pg import *`; it has no query logic of its own.
