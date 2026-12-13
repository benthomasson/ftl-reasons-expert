---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: How `add_repo`, `list_repos`, and `_load_repos` interact through `rms_network_meta` and domain scoping.

## How the observed pieces connect

`rms_network_meta` is not a function in these observations; it is a PostgreSQL table created at `reasons/pg.py:70`. Its insert statements include `domain_id`, e.g. `INSERT INTO rms_network_meta (key, domain_id, value)` at `reasons/pg.py:157`, `reasons/pg.py:1053`, `reasons/pg.py:2255`, and `reasons/pg.py:2403`. So the table stores key/value metadata scoped by domain.

### API layer: `add_repo` and `list_repos` dispatch with `domain_id`

The public API functions are thin dispatch wrappers:

- `reasons/api.py:2590` defines `add_repo(...)`.
- `reasons/api.py:2597` calls `_pg_dispatch(pg_conninfo, domain_id, "add_repo", ...)`.
- `reasons/api.py:2604` defines `list_repos(...)`.
- `reasons/api.py:2611` calls `_pg_dispatch(pg_conninfo, domain_id, "list_repos")`.

So `domain_id` is supplied at the API boundary and passed into dispatch, while the operation name selects the backend method.

The tests show that `domain_id` is not forwarded as a method argument to the backend repo methods:

- `tests/test_pg_dispatch.py:485` asserts `mock_pg.add_repo.assert_called_once_with(name="myrepo", path="/tmp/repo")`.
- `tests/test_pg_dispatch.py:498` asserts `mock_pg.list_repos.assert_called_once_with()`.

That means domain scoping is handled by dispatch/PG context or by SQL inside the backend, not by adding a `domain_id` parameter to `add_repo(self, name, path)` or `list_repos(self)`.

### PG backend: repo methods operate on `rms_network_meta`

The PG backend methods line up with the table:

- `reasons/pg.py:1047` defines `add_repo(self, name, path)`.
- Nearby at `reasons/pg.py:1053` is an insert into `rms_network_meta (key, domain_id, value)`.
- `reasons/pg.py:1061` defines `list_repos(self)`.
- Nearby at `reasons/pg.py:1066` is `SELECT key, value FROM rms_network_meta`.

So the observed interaction is:

1. `add_repo` dispatches to PG backend, which writes repo metadata into `rms_network_meta`.
2. `list_repos` dispatches to PG backend, which reads repo metadata back from `rms_network_meta`.
3. The returned shape is `{"repos": ...}`, as reflected in tests such as `tests/test_pg_dispatch.py:493`, `tests/test_pg_dispatch.py:503`, and `tests/test_import_agent.py:490`.

The exact key naming convention for repo rows is not visible in the observations.

### Domain scoping

Domain scope is represented by the `domain_id` column in `rms_network_meta`, and insert statements at `reasons/pg.py:157`, `reasons/pg.py:1053`, `reasons/pg.py:2255`, and `reasons/pg.py:2403` include it. There is also an explicit domain-filtered read at `reasons/pg.py:1427`:

```sql
SELECT key, value FROM rms_network_meta WHERE domain_id = %s
```

However, the observed `list_repos` query at `reasons/pg.py:1066` only shows:

```sql
SELECT key, value FROM rms_network_meta
```

The snippet does not show whether that query continues with a `WHERE domain_id = ...` clause. Because `list_repos(self)` takes no `domain_id` argument, and the dispatch tests assert it is called with no arguments, the actual domain filtering must happen either inside `_pg_dispatch`/PG connection setup or in SQL not fully visible in the observations.

### `_load_repos` is not observable here

`_load_repos` has no definition in the provided observations (`locate_load_repos.count = 0`). There is also no function symbol `rms_network_meta`; it is only observed as a table name and SQL target. Therefore, the interaction between `_load_repos` and `rms_network_meta` cannot be explained from the provided data. To complete that part, we would need the actual `_load_repos` definition or its equivalent in another backend.

## Topics to Explore

- [function] `reasons/api.py:_pg_dispatch` — Shows exactly how `domain_id` is bound or routed before `add_repo` and `list_repos` backend methods are called.
- [function] `reasons/pg.py:add_repo` — Confirm the exact key/value format written into `rms_network_meta` for repo entries.
- [function] `reasons/pg.py:list_repos` — Confirm whether its `SELECT` filters by `domain_id` and how rows are transformed into the `{"repos": ...}` result.
- [file] `reasons/pg.py` — Inspect the full `rms_network_meta` schema and all insert/select sites, especially the domain-filtered query near line 1427.
- [general] `_load_repos-search` — Locate the missing `_load_repos` implementation or its equivalent in another backend to explain its role.

## Beliefs

- `api-add-repo-dispatches-with-domain-id` — `add_repo` passes `domain_id` to `_pg_dispatch` alongside the `"add_repo"` operation at `reasons/api.py:2597`.
- `api-list-repos-dispatches-with-domain-id` — `list_repos` passes `domain_id` to `_pg_dispatch` under the `"list_repos"` operation at `reasons/api.py:2611`.
- `pg-add-repo-writes-rms-network-meta` — The PG `add_repo` method at `reasons/pg.py:1047` writes repo metadata via an `INSERT INTO rms_network_meta (key, domain_id, value)` at `reasons/pg.py:1053`.
- `pg-list-repos-reads-rms-network-meta` — The PG `list_repos` method at `reasons/pg.py:1061` reads metadata via `SELECT key, value FROM rms_network_meta` at `reasons/pg.py:1066`.
- `backend-repo-methods-do-not-receive-domain-id` — Dispatch tests assert `add_repo` is called with only `name` and `path`, and `list_repos` with no arguments, so `domain_id` is handled above the backend method call.
