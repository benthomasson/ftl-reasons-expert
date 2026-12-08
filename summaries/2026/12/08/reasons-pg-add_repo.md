---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Function: add_repo in reasons/pg.py

## `reasons/pg.py:add_repo`

### 1. Purpose

`add_repo` registers a `(name → path)` mapping in the `rms_network_meta` table so that later staleness / hashing operations (`hash_sources`, `check_stale`) can resolve a node's `source` field against a known repo root. It is a small, domain-scoped **upsert** into a key/value metadata table — not a filesystem operation. The name it registers is later read back by `list_repos` and turned into a `Path` dict by `_load_repos`.

### 2. Contract

- **Precondition**: `init_db()` (or equivalent DDL) has already created `rms_network_meta`. `self.conn` is a live, non-autocommit psycopg connection. `self.domain_id` is a string representation of a valid UUID matching the `domain_id UUID` column.
- **Postcondition**: A row `(key = "repo:{name}", domain_id = <pid>, value = path)` exists in `rms_network_meta`. If a row with the same `(key, domain_id)` already existed, its `value` is replaced. The transaction is committed before returning.
- **Invariants**:
  - The persisted key always begins with `repo:`. This namespacing keeps repo entries disjoint from other metadata keys (`schema_version`, `project_name`, `created_at`, `updated_at`) written by `init_db`.
  - Repo registrations are **per domain** — the `(key, domain_id)` composite PK scopes them, so different tenants cannot see or overwrite each other's repos.

### 3. Parameters

| Param | Type | Meaning | Edge cases |
|-------|------|---------|------------|
| `name` | `str` | Logical repo name (a "nickname"). Used to build the DB key `repo:{name}`. | Not validated, so an empty string or name containing `:` is accepted. `name="repo:foo"` produces `repo:repo:foo`. Names are case-sensitive. |
| `path` | `str` | Filesystem path or anything else the caller wants to associate. Stored verbatim as `TEXT`. | Not normalized, not resolved, not checked for existence. Windows paths, relative paths, and URLs all pass through unchanged. |

Nothing enforces that `name` is unique *as a concept* beyond string equality; there is no reserved-name guard. There is no validation that `path` points to a real directory.

### 4. Return Value

Returns a dict echoing the inputs:

```python
{"name": name, "path": path}
```

It **does not** return the persisted key (`"repo:" + name`), nor does it read the row back. Callers who need the canonical key should construct `f"repo:{name}"` themselves or go through `list_repos`. Callers who need to distinguish insert-vs-update cannot tell from the return value — the upsert path is silent.

No exceptions are converted into error returns; every failure mode is raised.

### 5. Algorithm

1. Read `self.domain_id` into local `pid`.
2. Compute `key = f"repo:{name}"`.
3. Open a cursor (`with self.conn.cursor() as cur:`).
4. Execute an upsert:
   ```sql
   INSERT INTO rms_network_meta (key, domain_id, value)
   VALUES (%s, %s, %s)
   ON CONFLICT (key, domain_id) DO UPDATE SET value = EXCLUDED.value
   ```
   - If no `(key, domain_id)` row exists → insert.
   - If a row already exists → overwrite only the `value` column. `key` and `domain_id` remain untouched (they are part of the conflict target anyway).
5. Commit the transaction: `self.conn.commit()`.
6. Return the echo dict.

Because the statement uses `%s` placeholders (not f-string interpolation), `name` and `path` are safely parameterized at the driver level — SQL injection is not a concern here.

### 6. Side Effects

- **Writes** to the `rms_network_meta` table (INSERT or UPDATE).
- **Commits** the current transaction. This is significant: any *pending* writes already queued on `self.conn` by the caller will also be committed as a side effect. Callers must not call this mid-transaction expecting rollback isolation.
- Cursor is opened/closed via context manager (no rows fetched; the cursor is empty on exit).
- No logging through `_log` and no truth-value propagation — repo metadata is orthogonal to the belief graph.

### 7. Error Handling

- **No try/except.** Every DB error propagates to the caller as a `psycopg` exception.
- Likely raised exceptions:
  - `psycopg.errors.UndefinedTable` if `init_db()` was never run.
  - `psycopg.errors.InvalidTextRepresentation` (or similar) if `self.domain_id` is not UUID-shaped, because the column is `UUID` while the value is passed as a string.
  - `psycopg.OperationalError` if the connection is dead.
  - `psycopg.DatabaseError` on commit failure.
- If `cur.execute` raises, the connection is left in a failed state and the caller must rollback before reusing `self.conn`. Nothing in this function performs that rollback.
- Empty strings, typos, and stale paths are silently accepted — no semantic validation.

### 8. Usage Patterns

Called from CLI / orchestration code that wants to say "here's where repo X lives, so `check_stale` can find files referenced with `source="some/repo/file.py"`". Typical flow:

1. `pg_api.init_db()` once.
2. `pg_api.add_repo("backend", "/srv/code/backend")` zero or more times.
3. `pg_api.check_stale()` or `pg_api.hash_sources()` — those internally call `_load_repos()` → `list_repos()` and pass a `{name: Path}` dict to `resolve_source_path`.

Caller obligations:
- Must have already initialized schema.
- Must accept that calling this outside of a larger explicit transaction will commit prematurely.
- Must treat the return value as an echo, not as confirmation of stored state.
- Must not pass a `domain_id` that isn't a valid UUID string (constructor's `str(domain_id)` doesn't validate shape).

### 9. Dependencies

- **`self.conn`** — a `psycopg` (`psycopg3`) connection on `rms_network_meta`; non-autocommit by default (constructor calls `psycopg.connect(conninfo, autocommit=False)`).
- **`self.domain_id`** — tenant identifier consumed by every query in this class.
- **`rms_network_meta` table** from `SCHEMA` in the same module:
  ```sql
  CREATE TABLE rms_network_meta (
      key TEXT NOT NULL,
      domain_id UUID NOT NULL,
      value TEXT NOT NULL,
      PRIMARY KEY (key, domain_id)
  );
  ```
- Symmetric readers: `list_repos` (strips `repo:` prefix with `key[5:]`), `_load_repos` (wraps in `Path`), consumed by `hash_sources` and `check_stale` via `resolve_source_path`.

### Assumptions not enforced by the type system

- `self.domain_id` is a valid UUID string, not just any `str`. Passing a random string blows up at the driver level.
- `name` will not itself start with `"repo:"` (otherwise the readback in `list_repos` uses `key[5:]` and you would double-prefix when reading back, though the snippet is internally consistent as long as callers follow the convention).
- `path` is currently meaningful to `resolve_source_path` (a real directory on the machine running the backend).
- The connection is not in `autocommit` mode; if it were, the explicit `commit()` would still be harmless but redundant.
- Schema has been created via `init_db`.

## Topics to Explore

- [function] `reasons/pg.py:list_repos` — Read-side counterpart; shows how the `repo:` prefix is stripped and how the repo dict is shaped for callers.
- [function] `reasons/pg.py:_load_repos` — Converts `list_repos` output into `{name: Path}` for `hash_sources` / `check_stale`.
- [function] `reasons/check_stale.py:resolve_source_path` — The actual consumer that turns `(source, repo_paths, agent)` into a concrete file path; motivates why repos are registered.
- [file] `tests/test_pg.py` — Exercises `add_repo` / `list_repos` round-trips and reveals expected edge-case behaviors.
- [general] `rms-network-meta-namespacing` — How key prefixes (`repo:`, `schema_version`, `project_name`, etc.) partition the single kv table and how collisions are avoided.

## Beliefs

- `add-repo-is-an-upsert` — Calling `add_repo` twice with the same `name` and `domain_id` updates the existing value rather than raising a unique-constraint error.
- `add-repo-keys-are-prefixed` — Persisted keys always begin with `"repo:"`, keeping them disjoint from init-time metadata keys like `schema_version`.
- `add-repo-is-domain-scoped` — Repo registrations are isolated per `domain_id` via the `(key, domain_id)` primary key on `rms_network_meta`.
- `add-repo-returns-echo-not-stored-row` — The return value reflects the caller's inputs, not a re-read of the persisted row, so it cannot confirm the write succeeded beyond the lack of an exception.
- `add-repo-requires-init-db` — Calling `add_repo` before `init_db()` creates `rms_network_meta` raises a `psycopg` `UndefinedTable` error.
- `add-repo-commits-immediately` — The method calls `self.conn.commit()` unconditionally, so any other pending work on the connection is committed alongside the repo registration.
