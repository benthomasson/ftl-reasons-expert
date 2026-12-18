---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Explains why PostgreSQL commands require a domain ID and how environment-variable fallback works.

## Why PostgreSQL commands require a domain ID

`reasons/pg.py` is a PostgreSQL-native, multi-tenant store. The domain ID is the tenant/project partition key: it is required because the database schema is explicitly scoped by it.

Evidence from `reasons/pg.py`:

- `rms_nodes` declares `domain_id UUID NOT NULL` and uses `PRIMARY KEY (id, domain_id)`.
- `rms_justifications`, `rms_nogoods`, `rms_propagation_log`, and `rms_network_meta` all declare `domain_id UUID NOT NULL`.
- `rms_justifications` has `FOREIGN KEY (node_id, domain_id) REFERENCES rms_nodes(id, domain_id)`.
- Indexes are domain-scoped, e.g. `idx_rms_nodes_domain ON rms_nodes(domain_id)` and `idx_rms_nodes_status ON rms_nodes(domain_id, truth_value)`.

This means the same logical node ID can exist in different domains, and every query/mutation must identify the domain. `PgApi.__init__(conninfo, domain_id)` stores `self.domain_id = str(domain_id)`, and its methods use that value throughout. For example:

- `_add_node_raw` inserts `(node_id, pid, ...)` into `rms_nodes`.
- `add_node` checks existence with `WHERE id = %s AND domain_id = %s`.
- `retract_node` updates with `WHERE id = %s AND domain_id = %s`.
- `add_justification`, `_validate_refs`, and propagation logic similarly use `pid = self.domain_id`.

At the API layer, `reasons/api.py:_pg_dispatch` at line 184 accepts `pg_conninfo` and `domain_id`, and at line 187 constructs `PgApi(pg_conninfo, domain_id)`. Public API functions pass `domain_id` through to dispatch, e.g. `init_db` at lines 193–204, `add_node` at lines 293–315, `add_justification` at lines 415–434, and `retract_node` at lines 474–485. So the PG path cannot be correctly executed without a domain ID.

## How environment-variable fallback works

The fallback is implemented at the CLI/backend-selection layer, not inside `reasons/pg.py`. The observations show no `getenv`/`environ`/fallback handling in `reasons/pg.py`, so env resolution happens before `PgApi` or API dispatch is called.

The tests in `tests/test_pg_dispatch.py:TestBackendKwargs` define the expected behavior of `_backend_kwargs` in `reasons/cli.py`:

- `test_env_var_fallback` expects `REASONS_PG_CONNINFO` and `REASONS_PROJECT_ID` to provide `pg_conninfo` and `domain_id` when CLI args are absent.
- `test_cli_overrides_env` expects CLI `--pg` and `--domain-id` values to take precedence over those env vars.
- `test_pg_missing_domain_id_exits` expects a `SystemExit` when PG is selected but no domain ID is available from CLI or env.
- `test_sqlite_default` expects SQLite mode when neither PG CLI arg nor PG env var is set.

`tests/test_pg_dispatch.py:TestRequireSqlite` also shows that `REASONS_PG_CONNINFO` affects command gating: `test_env_pg_exits` expects SQLite-only commands to exit when PG is configured through the env var.

So the effective flow is:

1. CLI args are checked first.
2. If `--pg` is absent, `REASONS_PG_CONNINFO` can select PostgreSQL.
3. If `--domain-id` is absent, `REASONS_PROJECT_ID` can supply the domain ID.
4. If PostgreSQL is selected and no domain ID resolves, the CLI exits rather than calling `PgApi` with no domain.
5. If no PG is selected, the backend falls back to SQLite.

The exact implementation of `_backend_kwargs` in `reasons/cli.py` is not shown in the observations, so exact line numbers and internal precedence details beyond these tests are missing. Also, the `search_domain_id_in_pg` result showing zero matches appears inconsistent with the actual `reasons/pg.py` content, which clearly contains `domain_id` throughout.

## Topics to Explore

- [file] `reasons/cli.py` — Contains `_backend_kwargs` and `_require_sqlite`; the tests define their behavior, but the implementation is not shown.
- [function] `reasons/cli.py:_backend_kwargs` — Resolves CLI arguments versus `REASONS_PG_CONNINFO` and `REASONS_PROJECT_ID`.
- [function] `reasons/api.py:_pg_dispatch` — Builds `PgApi(pg_conninfo, domain_id)` and routes API calls to PostgreSQL.
- [file] `reasons/pg.py` — Defines the domain-scoped schema and all SQL that depends on `self.domain_id`.
- [file] `tests/test_pg_dispatch.py` — Captures the expected env fallback, CLI override, and missing-domain behavior.

## Beliefs

- `postgresql-schema-requires-domain-id` — All core PostgreSQL tables declare `domain_id UUID NOT NULL`, and several use composite keys including `domain_id`.
- `pgapi-requires-domain-id` — `PgApi.__init__(conninfo, domain_id)` requires a domain ID and stores it as `self.domain_id`.
- `domain-id-scopes-pg-sql` — `PgApi` methods include `domain_id` in SQL inserts, updates, selects, and existence checks.
- `api-dispatch-passes-domain-id-to-pgapi` — `reasons/api.py:_pg_dispatch` calls `PgApi(pg_conninfo, domain_id)` at line 187.
- `env-fallback-uses-reasons-pg-conninfo-and-reasons-project-id` — Tests expect `REASONS_PG_CONNINFO` and `REASONS_PROJECT_ID` to supply PG connection and domain values when CLI args are absent.
