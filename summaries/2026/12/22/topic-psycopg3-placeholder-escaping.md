---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Confirm the installed psycopg v3 version’s exact `%s` / `%%` rules and error message for unescaped `%`.

# Confirming the installed psycopg 3's `%s` / `%%` rules and the unescaped-`%` error

## Verdict up front

Split this into two questions, because the observations answer them differently:

1. **The placeholder *rules*** — confirmable from the repo. `pyproject.toml` pins `psycopg[binary]>=3.1` (the `pg` extra at line 16 and `test-pg` at line 17), which puts every possible installed copy in the psycopg 3.1+ line, and the `%s`/`%%` grammar has been stable across 3.x. The codebase already *demonstrates* the rules at `reasons/pg.py:1067` and `reasons/pg.py:2208`.
2. **The exact installed version and exact error *text*** — **not confirmable from these observations.** There is no lockfile, no `pip freeze`, and no `psycopg.__version__` check anywhere in the code. Worse, the grep for error strings (`unsupported format|unescaped|not enough arguments|placeholder`) returned **zero matches** — nothing in the repo catches, tests, or documents the error message. Both must be captured empirically (recipes below).

## What the codebase establishes

- **A floor, not a lock.** `pg = ["psycopg[binary]>=3.1"]` and `test-pg = ["psycopg[binary]>=3.1", ...]` in `pyproject.toml:16–17` — no upper bound, no lockfile. The docstring at `reasons/pg.py:6` and the `ImportError` message in `_require_psycopg()` (`reasons/pg.py:90–95`) restate the same floor. The runtime guard checks **importability only** — a hand-installed psycopg 3.0.x would pass `_require_psycopg()` silently. (Everything is re-exported through the 3-line shim `reasons_lib/pg.py`, so all behavior lives in `reasons/pg.py`.)
- **The escaping convention lives in exactly two lines.** The repo-wide `%%` search found only:
  - `reasons/pg.py:1067` — `"WHERE domain_id = %s AND key LIKE 'repo:%%'"`
  - `reasons/pg.py:2208` — `"WHERE domain_id = %s AND id LIKE '%%:active'"`

  Both are `LIKE` wildcards that must reach PostgreSQL as a single `%`, doubled because parameters are passed in the same `execute()` call. Unescape either one and the character after the `%` (`'` and `:` respectively) forms an invalid `%`-sequence that fails **client-side**.
- **Everything else is plain positional `%s`**: `init_db`'s upsert (`VALUES (%s, %s, %s) ON CONFLICT ... DO NOTHING`), the `information_schema` lookups (`WHERE table_name = %s` with `(col,)`), `_add_node_raw`'s 10-placeholder INSERT. Note `init_db` correctly uses `%s` only for *values* and f-string interpolation for the *identifier* (`ADD COLUMN {col}`) — placeholders can never substitute identifiers.
- **No safety net.** Zero error-handling matches, zero psycopg mentions in docs, and no `%%` in `tests/test_pg.py` — so any placeholder exception propagates raw out of `PgApi` methods to callers, and the convention is tribal knowledge encoded in two lines.

## The rules that govern `reasons/pg.py` (psycopg ≥ 3.1)

Mental model: psycopg 3 does **client-side placeholder parsing** and **server-side parameter passing**. When `params` is passed, the query string is scanned; `%s` tokens are rewritten to `$1, $2, ...` and the values travel separately in the Bind message (values can't inject SQL). `%%` exists purely so the scanner can distinguish a literal percent from a token — PostgreSQL never sees `%%`.

| In the Python query string | What Postgres receives | Notes |
|---|---|---|
| `%s` | `$n` + separate param | params must be a sequence |
| `%(name)s` | `$n` | named; params must be a dict; can't mix with `%s` |
| `%%` | `%` | only way to emit a literal `%` when params are passed |
| any other `%…` (`%d`, `%` + quote/space, trailing `%`) | — | client-side error, query never leaves the process |
| (params omitted) | query verbatim | no scanning; a stray `%s` fails *server-side* (SQLSTATE 42601) |

Two subtleties that matter here:

- **The scanner is not SQL-literal-aware** — it scans inside `'...'` strings too, which is exactly why `LIKE 'repo:%%'` is mandatory, not a style choice. Conversely, `init_db`'s no-params `cur.execute(SCHEMA)` / `cur.execute(INDEXES)` sends text verbatim, where `%` would need no escaping.
- **The Postgres side is forgiving at these two sites**: `LIKE 'x%%'` ≡ `LIKE 'x%'` in pattern semantics, so the entire failure mode lives in psycopg's client-side scanner, not in the database.

## The unescaped-`%` error

Both failure modes fire during `execute()`, before any server round-trip:

- **Arity mismatch** (more `%s` than params): the notoriously terse `IndexError: tuple index out of range`, with no pointer at the offending query.
- **Unescaped `%`** (e.g., `LIKE 'repo:%'` with params): a client-side `ValueError` reporting the offending character and its position — the `unsupported format character 'x' (0x78) at index N` wording carried over from psycopg2. **The exact text is not a stable API** and has been revisited across 3.x minors — which is precisely why "the installed version's exact message" must be read off the environment rather than assumed, especially under a floor-only `>=3.1` pin.

## How to close the gap

```bash
# 1. The installed version (not derivable from the repo)
python -c "import psycopg; print(psycopg.__version__)"   # or: pip show psycopg
```

```python
# 2. The exact error text — same shape as reasons/pg.py:1067/:2208
import psycopg
conn = psycopg.connect(<test conninfo>)   # same DB the pg tests use
try:
    conn.cursor().execute(
        "SELECT id FROM rms_nodes WHERE id LIKE 'foo%'", ("x",)
    )
except Exception as e:
    print(type(e).__module__, type(e).__name__, e)
```

Then pin the behavior with a `pytest.raises(..., match=...)` test in `tests/test_pg.py`, which currently has zero coverage of escaping despite its 1335-line PG suite.

**Missing observations worth noting:** no lockfile/freeze output; `tests/conftest.py` internals (the `pg_api` fixture that builds the connection — the natural home for a version assertion) were never read; only the first 200 of `reasons/pg.py`'s 3738 lines were read (the `%%` grep did cover the whole file, but single-`%` literals in no-params queries were never searched).

## Topics to Explore

- [file] `tests/conftest.py` — Houses `skip_no_pg` and (per `tests/test_pg.py`) the `pg_api` fixture; its connection setup determines which psycopg build the tests exercise and is the natural home for an installed-version assertion.
- [function] `reasons/pg.py:_require_psycopg` — The only runtime gate on the psycopg dependency; extending it from an import check to a version check would make the `>=3.1` floor enforceable outside of pip install time.
- [function] `reasons/pg.py:init_db` — Exercises both placeholder regimes in one method (parameterized `%s` lookups and upsert vs. no-params `SCHEMA`/`INDEXES` execution), plus f-string identifier interpolation where `%s` cannot be used.
- [general] `psycopg3-placeholder-grammar` — The upstream psycopg 3 docs for the exact `%s`/`%(name)s`/`%%` grammar and per-version exception texts, none of which this repo documents (zero doc matches).
- [general] `dependency-pinning-policy` — Whether to cap the pin (`>=3.1,<4`) or add a lockfile so "the installed version" — and therefore exact error messages — is determinate for this repo.

## Beliefs

- `pg-extra-requires-psycopg-3-1-floor` — Both the `pg` and `test-pg` extras in `pyproject.toml` pin `psycopg[binary]>=3.1` with no upper bound or lockfile, so the installed psycopg version is determined by the environment, not the repo.
- `parametrized-like-patterns-require-escaped-percent` — `reasons/pg.py` escapes literal `%` as `%%` at exactly two sites (lines 1067 and 2208), both `LIKE` patterns executed with a `%s` domain filter, and these are the only `%%` escapes in the codebase.
- `placeholder-errors-propagate-uncaught` — No code in the repo catches or documents psycopg's placeholder exceptions (the error-string grep returned zero matches), so `IndexError`/`ValueError` from a malformed placeholder surfaces raw from `PgApi` methods.
- `psycopg-check-happens-only-at-import` — `_require_psycopg()` (`reasons/pg.py:90–95`) verifies only that `import psycopg` succeeded; the `>=3.1` floor is enforced solely by pip when installing the `pg` extra, never at runtime.
- `percent-escaping-lacks-test-coverage` — The repo-wide `%%` search matched only `reasons/pg.py:1067` and `:2208`, so no test exercises escaping behavior, despite `tests/test_pg.py` containing a full PG behavior suite gated on `skip_no_pg`.
