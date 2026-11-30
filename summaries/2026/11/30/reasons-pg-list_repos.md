---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Function: list_repos in reasons/pg.py

# `list_repos` — Explanation

## Purpose

`list_repos` is a **read-only accessor** on the `PgApi` PostgreSQL backend. It returns every repo registered for the current tenant (identified by `self.domain_id`) so callers can resolve source paths, export metadata, or check staleness. Repos are stored as key/value rows in the `rms_network_meta` table under keys of the form `repo:<name>`; the paired writer is `add_repo`.

Its sole job is to turn those rows back into a plain `{name: path}` mapping and wrap it in a `{"repos": ...}` envelope, matching the dict-shaped return convention every other API method in this file follows.

---

## Contract

**Preconditions**
- `self.conn` is a live psycopg connection (established in `__init__`), and `init_db` has been called so `rms_network_meta` and its `(key, domain_id)` primary key exist.
- Rows in `rms_network_meta` with key matching `repo:%` were written by `add_repo` (or an importer using the same prefix). No other convention exists for distinguishing repo rows.

**Postconditions**
- Returns a fresh `dict` of the shape `{"repos": {<name>: <path>, ...}}`.
- Does **not** mutate the connection (no commit, no rollback, no writes).
- Does **not** verify the returned paths exist on disk.

**Invariants**
- Per-tenant isolation is guaranteed by the `domain_id = %s` filter.
- Because `(key, domain_id)` is the primary key on `rms_network_meta`, `name` values are unique within a tenant (assuming faithful use of `add_repo`).
- The `repo:` prefix is removed from every returned key, so callers never see it.

---

## Parameters

- `self` — an instance of `PgApi`. Its `domain_id` attribute (stringified UUID set in `__init__`) is read as `pid` and bound into the WHERE clause.

There are **no** user-supplied parameters. This is a zero-arg "list everything" call.

Edge cases:
- No repos registered → returns `{"repos": {}}`.
- Repo names containing additional colons (e.g. `repo:foo:bar`) → returned name is `foo:bar` (only the `repo:` prefix, exactly five chars, is sliced off).
- Repo names that happen to look like non-namespace chars (`repo:../etc/passwd`) → returned as-is; **no sanitization** is performed either here or in `add_repo`.

---

## Return Value

```python
{"repos": {"<name>": "<path>", ...}}
```

- A dict with exactly one key, `"repos"`, whose value is a dict mapping stripped repo names to their stored path strings.
- Insertion order is undefined (no `ORDER BY` in the SQL), so iteration order is not guaranteed and callers must not rely on it.
- Values are whatever the writer stored — the column is `TEXT`, so the code assumes they are filesystem paths but does not enforce it.
- Never returns `None`; the empty case is `{"repos": {}}`.

Callers should handle:
- Possibly empty dict.
- Values that no longer point to an existing path (this function does not validate them).
- Non-deterministic ordering.

---

## Algorithm

1. Snapshot `self.domain_id` into `pid` to avoid re-reading an attribute that could change between statements (defensive consistency).
2. Open a cursor with a context manager (`with self.conn.cursor() as cur:`), which auto-closes on exit even on exception.
3. Execute a parameterized SELECT:
   ```sql
   SELECT key, value FROM rms_network_meta
   WHERE domain_id = %s AND key LIKE 'repo:%%'
   ```
   - `%s` is a bound parameter for `pid`.
   - `'repo:%%'` — the doubled `%` is required because psycopg's parameter substitution treats `%` as introducing a placeholder. Without doubling, this would raise a "placeholder / parameters count" error. In the wire query it becomes the LIKE pattern `'repo:%'`, i.e. "starts with `repo:` followed by anything".
4. Fetch all rows (no `LIMIT`, no pagination). Fetches are `(key, value)` tuples because no `row_factory` is set on this cursor.
5. Close the cursor via the context manager.
6. Build the result with a dict comprehension: `key[5:]` strips the constant-length `"repo:"` prefix (5 characters) from each key, leaving the repo name; value is passed through verbatim.
7. Wrap in `{"repos": repos}` and return.

Note the absence of `self.conn.commit()` — intentional, since nothing was written. Because the connection is opened with `autocommit=False`, this SELECT begins an open transaction that will be finalized by whatever the caller does next (a subsequent method typically commits or rolls back, or `__exit__` rolls back), which is consistent with the rest of the file.

---

## Side Effects

- Opens and closes a cursor on `self.conn`.
- Executes one SELECT against `rms_network_meta`.
- With `autocommit=False`, starts/reuses an open transaction on the connection. **This function does not commit or roll back.** Any long-lived connection that calls only read-only methods and never commits will accumulate an open read transaction — a subtle property that matters if callers reuse a `PgApi` for long periods without intervening writes.
- No I/O beyond the database query; no filesystem touches; no logging.

---

## Error Handling

- No `try/except` — every failure propagates.
- Can raise:
  - `psycopg.OperationalError` if the connection is closed or broken.
  - `psycopg.errors.UndefinedTable` if `init_db` was never called.
  - `psycopg.errors.ProgrammingError` if the escaping of `%%` were ever broken (e.g. a future edit fixing the `%%` to `%` would silently cause a `%s` parameter-count mismatch).
  - `psycopg.errors.InFailedSqlTransaction` if a previous operation on the same connection left the transaction in a failed state (typical psycopg behavior).
- The method itself raises **no** Python-level `ValueError`/`KeyError` — a missing table or empty result set is not distinguished from "no repos."
- Missing `psycopg` is caught earlier by the `__init__` → `_require_psycopg()` guard; this method assumes it is already available.

---

## Usage Patterns

Called from two places in this file:

1. `_load_repos` — converts the returned `{"repos": {...}}` into a `{name: Path}` dict for `resolve_source_path`, returning `None` if empty so `check_stale`/`hash_sources` can fall back to defaults.
2. `export_network` — embeds the raw string mapping directly under the `"repos"` key of the exported network JSON.

Typical caller pattern:

```python
repos = api.list_repos()["repos"]
if repos:
    ...  # use paths
```

Caller obligations:
- Do not mutate the returned dict assuming it will reflect future `add_repo` calls — it's a snapshot.
- Do not rely on order.
- Do not assume path strings are valid — pass through `resolve_source_path`/`Path()` if you need real files.
- If the connection is transactional and you later write on it, a commit will complete this read transaction; if you only read, expect an open transaction until the connection closes.

---

## Dependencies

- **`psycopg` v3** — cursor API, parameter binding, the `%%` escape convention.
- **`rms_network_meta` table** defined in `SCHEMA` (this file), with primary key `(key, domain_id)`.
- **`add_repo`** (same class) — the only writer that maintains the `repo:<name>` key convention this function relies on.
- **`PgApi.domain_id`** — set from the constructor argument; scoping relies on it being a valid UUID string matching rows in the table.

---

## Assumptions Not Enforced by the Type System

- **Key format.** The `key[5:]` slice assumes every matched key begins with exactly `"repo:"`. That contract is upheld by `add_repo` and the LIKE pattern. A key like `"repo:"` alone would yield an empty-string name; a key like `"repository:x"` would not match the LIKE but would be silently missed.
- **Value semantics.** `value` is `TEXT`; the function treats it as a path string without validating. Nothing prevents `add_repo` from storing arbitrary text.
- **Uniqueness.** Relies on the DB primary key rather than checking for duplicates client-side; if `SCHEMA` were ever changed to drop the composite PK, this dict comprehension would silently keep the last value.
- **Column type of `domain_id`.** `__init__` does `str(domain_id)`, so callers must pass something whose `str()` matches the stored `UUID` text form; there is no cast on the SQL side.
- **Query-parameter escaping.** The `%%` is psycopg-specific. Any port to a different driver (e.g., `asyncpg` with `$1` placeholders) would require reworking this string.

---

## Topics to Explore

- [function] `reasons/pg.py:add_repo` — The writer half of the pair; shows the exact `repo:<name>` key contract and the `ON CONFLICT` upsert it uses.
- [function] `reasons/pg.py:_load_repos` — How the returned dict is converted to `Path` objects and used by staleness/hashing.
- [function] `reasons/pg.py:export_network` — Where `repos` is embedded into the exported JSON; shows the round-trip with `import_json`.
- [general] `psycopg-percent-escaping` — Why `'repo:%%'` is required with psycopg v3 parameter binding and what breaks if it's "fixed" to a single `%`.
- [file] `tests/test_pg.py` — Concrete expectations for `list_repos`, `add_repo`, and multi-tenant scoping.

---

## Beliefs

- `list-repos-returns-repos-envelope` — `list_repos` always returns a dict shaped `{"repos": {...}}`, never `None`, with an empty `{}` for the no-repos case.
- `repos-are-scoped-by-domain-id` — Every repo row is filtered by `self.domain_id`, so two tenants on the same table never see each other's repos.
- `repo-prefix-stripped-by-fixed-slice` — Repo names are derived via `key[5:]`, which hard-codes the length of the `"repo:"` prefix rather than using `removeprefix`.
- `list-repos-is-read-only-no-commit` — The method performs no commit or rollback; on an `autocommit=False` connection it leaves an open read transaction for the caller to finalize.
- `add-repo-requires-list-repos-prefix-convention` — `list_repos` depends on `add_repo` (and any importer) writing keys with the exact `repo:` prefix, since only that prefix is stripped.
- `list-repos-requires-psycopg-percent-doubling` — The `'repo:%%'` literal is psycopg-specific escaping; changing it to a single `%` would break parameter binding.
