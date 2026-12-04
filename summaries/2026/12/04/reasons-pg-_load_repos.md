---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Function: _load_repos in reasons/pg.py

## `_load_repos` — `reasons/pg.py`

### Purpose

`_load_repos` is a small private helper on `PgApi` that reads stored repo registrations for the current domain and converts the registered path strings into `pathlib.Path` objects.

It exists so callers such as `hash_sources()` and `check_stale()` can resolve node `source` values against configured repo roots without each caller duplicating the “load `repo:*` metadata rows and convert to `Path`” logic.

Despite the name, it does **not** load or read repository contents. It only loads repo-name-to-filesystem-path mappings from `rms_network_meta`.

---

### Contract

#### Preconditions

- The `PgApi` instance must have a usable psycopg connection.
- `self.domain_id` must identify the logical domain to query.
- The `rms_network_meta` table must exist, normally created by `init_db()`.
- `self.list_repos()` must return a dict shaped like:

```python
{"repos": {"repo_name": "/stored/path", ...}}
```

or:

```python
{"repos": {}}
```

#### Postconditions

- If at least one repo is stored, returns a new dict:

```python
{"repo_name": pathlib.Path("/stored/path"), ...}
```

- If no repos are stored, returns `None`, **not** an empty dict.
- The database is not mutated.
- Returned `Path` objects are only constructed; they are not checked for existence, normalization, or absolute-path status.

#### Invariants

- Only repos for `self.domain_id` are returned, because `list_repos()` filters by `domain_id`.
- Repo keys lose their `"repo:"` prefix in `list_repos()`, so callers see repo names rather than raw metadata keys.
- Duplicate repo names are prevented by the `rms_network_meta` primary key `(key, domain_id)` plus `add_repo()`’s upsert behavior.

---

### Parameters

This method takes no explicit parameters other than `self`.

Implicit inputs:

- `self.conn`: an active psycopg connection.
- `self.domain_id`: domain scope for repo lookup.
- `self.list_repos()`: internal method used to perform the actual SQL query.

Edge cases:

- No repos registered: returns `None`.
- Repo value is an empty string: `Path("")` becomes the current directory path on POSIX systems, so callers could get a surprising repo root.
- Repo value is not path-like: `Path(v)` raises `TypeError`.
- Repo paths can be relative; this function does no `resolve()`, `expanduser()`, or `absolute()` conversion.

---

### Return Value

Returns:

```python
dict[str, pathlib.Path] | None
```

- A dict mapping repo name to `Path` if `result["repos"]` is truthy.
- `None` if `result["repos"]` is empty.

Callers must handle `None`. In practice, `hash_sources()` and `check_stale()` pass the result directly to `resolve_source_path(..., repo_paths, ...)`, so that downstream function must accept either a repo mapping or `None`.

The function never returns `{}` for “no repos”; it returns `None`.

---

### Algorithm

1. Import `Path` from `pathlib` locally.
2. Call `self.list_repos()`.
3. `list_repos()` executes a SQL query against `rms_network_meta`:

   - filters by `domain_id = self.domain_id`
   - filters keys with `key LIKE 'repo:%'`
   - strips the leading `"repo:"` prefix from each key
   - returns `{"repos": {name: stored_path_string}}`

4. If the returned `"repos"` mapping is nonempty, build a new dict:

```python
{k: Path(v) for k, v in result["repos"].items()}
```

5. Otherwise, return `None`.

---

### Side Effects

- Performs one database read through `list_repos()`.
- Opens and closes a cursor inside `list_repos()`.
- Does not write, commit, or roll back.
- Does not close the connection.
- Does not cache results.
- Does not touch the filesystem while constructing `Path` objects.

One subtle side effect: because `PgApi` creates connections with `autocommit=False`, the `SELECT` executed by `list_repos()` may start or continue a transaction. `_load_repos()` itself does not commit or roll back, so transaction management remains the caller’s responsibility.

---

### Error Handling

Errors are not caught or converted into return values.

Possible exceptions:

- Psycopg errors from `list_repos()`:
  - missing table
  - bad SQL
  - closed connection
  - permissions failure
  - domain/type adaptation failure
- `KeyError` if `list_repos()` ever stops returning a `"repos"` key.
- `TypeError` or `ValueError` if a stored repo value cannot be passed to `Path()`.
- No exception is raised merely because no repos exist.

---

### Usage Patterns

Typical usage occurs indirectly through source-resolution callers:

```python
repo_paths = None
if repos:
    repo_paths = {k: Path(v) for k, v in repos.items()}
else:
    repo_paths = self._load_repos()
```

Both `hash_sources()` and `check_stale()` follow this pattern.

Caller obligations:

- Treat `None` as “no stored repo mappings.”
- Ensure stored paths are meaningful path strings.
- Remember that `_load_repos()` is used only when the explicit `repos` argument is absent or falsy.
- Passing `repos={}` does **not** suppress stored-repo loading; it still falls back to `_load_repos()` because callers check `if repos:` rather than `if repos is not None:`.

---

### Dependencies

- `self.list_repos()` — performs the actual metadata query.
- `rms_network_meta` — persistent storage for `repo:<name>` entries.
- `psycopg` connection and cursor machinery.
- `pathlib.Path`.
- Downstream consumers:
  - `hash_sources()`
  - `check_stale()`
  - `resolve_source_path()` from `reasons.check_stale`

---

## Topics to Explore

- [function] `reasons/pg.py:list_repos` — Shows exactly how `repo:*` metadata rows are queried, filtered, and stripped of the `repo:` prefix.
- [function] `reasons/check_stale.py:resolve_source_path` — Defines how the returned repo-name-to-`Path` mapping is used and how it handles a `None` repo mapping.
- [function] `reasons/pg.py:hash_sources` — Caller that loads repos when no explicit mapping is supplied and backfills source hashes.
- [function] `reasons/pg.py:check_stale` — Caller that loads repos for staleness checks and handles deleted or changed source files.
- [general] `repo-registration-lifecycle` — How `add_repo`, `list_repos`, and `_load_repos` interact through `rms_network_meta` and domain scoping.

## Beliefs

- `load-repos-scopes-by-domain` — `_load_repos` only sees repo registrations for `self.domain_id` because `list_repos` filters `rms_network_meta` by domain.
- `load-repos-strips-repo-prefix` — The returned mapping keys are repo names with the leading `repo:` prefix removed by `list_repos`.
- `load-repos-returns-none-for-no-repos` — When no repo rows exist, `_load_repos` returns `None`, never an empty dict.
- `load-repos-does-not-validate-paths` — The function constructs `Path` objects from stored strings but does not check existence, absoluteness, or normalization.
- `load-repos-used-when-repos-arg-falsy` — `hash_sources` and `check_stale` call `_load_repos` whenever their `repos` argument is absent or otherwise falsy.
