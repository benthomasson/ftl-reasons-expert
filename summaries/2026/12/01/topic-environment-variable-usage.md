---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Audit all `os.environ` reads, especially `REASONS_PG_CONNINFO`, to separate active configuration from removed legacy variables.

# Environment Variable Audit — Active Config vs. Removed Legacy

## 1. Scope and method

The gathered matches cover every `os.environ` / `os.getenv` / `environ.get` / `getenv(` occurrence across production code (`reasons/*.py`) and tests (`tests/*.py`). The legacy-marker search (`legacy|obsolete|deprecated|removed|no longer`) returned **zero matches**, which means *no variable has been explicitly flagged as legacy inside the code itself*. Two secondary signals fill that gap: the `REASONS_PG_CONNINFO` cluster (15 references) and the `REASONS_*` prefix scan (32 references).

## 2. Active production environment reads

### 2.1 External service credentials / configuration

| Variable | File:line | Role |
|---|---|---|
| `HF_TOKEN` | `reasons/hf.py:18` | HuggingFace token — active |
| `REASONS_HF_ORG` | `reasons/hf.py:45` | Default HF org, falls back to `DEFAULT_HF_ORG`; documented in the module docstring at `reasons/hf.py:35` |
| `LANGFUSE_PUBLIC_KEY` | `reasons/llm.py:164` | Gates Langfuse tracing |
| `MIND_SERVICE_URL` / `MIND_AGENT_ID` / `MIND_API_KEY` | `reasons/mind_service.py:15-17` | Mind-service endpoints; all default to `""` |

### 2.2 Google Cloud

- `GOOGLE_CLOUD_PROJECT` — `reasons/llm.py:219`
- `GOOGLE_CLOUD_REGION` — `reasons/llm.py:225`, default `"us-east5"`

### 2.3 Environment sanitization (not config)

`os.environ.items()` at `reasons/llm.py:300` builds a filtered child-process env that strips `CLAUDECODE`. This is a *mutation* read, not a config read — worth classifying separately so it isn't accidentally refactored as configuration.

### 2.4 Persistence selector

- `REASONS_DB` — `reasons/mcp_server.py:32-33` (MCP server sqlite path; documented in module docstring lines 5 and 9). Note the double read at lines 32 and 33 (`get` then `[]`) — a benign race but worth noting.
- `REASONS_PG_CONNINFO` — see §3.
- `REASONS_DOMAIN_ID` — `reasons/cli.py:1309`
- `REASONS_PROJECT_ID` — `reasons/cli.py:1310`

### 2.5 Test-only

`DATABASE_URL` — `tests/conftest.py:13` (availability probe) and `tests/conftest.py:25` (connection string). Not read by any production module. It is *not* an application env var; it belongs to the test harness, not the app.

## 3. `REASONS_PG_CONNINFO` deep dive

### 3.1 All 15 references

**Production reads (8):**
- **Six dispatch guards** — `reasons/cli.py:156, 178, 200, 231, 286, 323`, all shaped `if getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO"):`. Each is a *gate* for a SQLite-only code path.
- **Two backend resolutions** — `reasons/cli.py:1306` and `reasons/cli.py:1320`:
  ```python
  pg = getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO")
  ```

**Help text (1):** `reasons/cli.py:3207` — `"PostgreSQL connection string (or set REASONS_PG_CONNINFO)"`.

**Tests (6):** `tests/test_pg_dispatch.py:44, 60, 67, 75, 86, 97`. Lines 44/60/86 *filter* the var out of the ambient environment (hermeticity); lines 67/75/97 *inject* it via `patch.dict` to prove the fallback path.

### 3.2 Precedence chain

From `reasons/cli.py:1306-1310`:

```
--pg  >  REASONS_PG_CONNINFO
--domain-id  >  REASONS_DOMAIN_ID  >  REASONS_PROJECT_ID
```

`test_env_var_fallback` and `test_cli_overrides_env` in `tests/test_pg_dispatch.py` confirm this precedence for `pg`, but *only* for `pg` — there's no equivalent test pinning the `REASONS_DOMAIN_ID` vs. `REASONS_PROJECT_ID` order.

### 3.3 The backend is parametrized — no env reads in `reasons/pg.py`

`reasons/pg.py` (3736 lines) declares `PgApi.__init__(self, conninfo, domain_id)` and never touches `os.environ`. The read is confined to the CLI boundary. `reasons_lib/pg.py` is a 3-line re-export shim and likewise contains no env reads. This is the right separation: **env → CLI → API** rather than **env → backend**.

## 4. Separating active config from removed legacy

Since there are **no** `deprecated`/`legacy`/`removed` markers, we cannot rely on code annotations to draw the line. The strongest signals to distinguish them:

1. **Documented + read in production → active.** `REASONS_HF_ORG`, `REASONS_DB`, `REASONS_DOMAIN_ID`, `REASONS_PG_CONNINFO` all appear in help strings or module docstrings (`reasons/hf.py:35`, `reasons/mcp_server.py:5/9`, `reasons/cli.py:3207/3209`).
2. **Read in production but *not* documented → candidate legacy alias.** `REASONS_PROJECT_ID` (read at `reasons/cli.py:1310`, *not* mentioned in help text at `reasons/cli.py:3209`, which advertises only `REASONS_DOMAIN_ID`) fits this pattern. It survives only as a tertiary fallback. This is the single best candidate for "removed-but-still-honored legacy variable."
3. **Read only in tests → test infrastructure, not app config.** `DATABASE_URL` (`tests/conftest.py:13,25`) is evidence of the test harness, not the application.

### 4.1 A concrete hermeticity gap

`tests/test_pg_dispatch.py:44` and `:60` scrub the environment like this:

```python
env = {k: v for k, v in os.environ.items()
       if k not in ("REASONS_PG_CONNINFO", "REASONS_PROJECT_ID")}
```

But production code at `reasons/cli.py:1309` also reads `REASONS_DOMAIN_ID`. If a developer has that variable exported, `test_sqlite_default` / `test_pg_missing_domain_id_exits` will leak. This is a real deficiency that the audit surfaces:

- **No completion of the env blocklist** — the tests scrub two of the three env vars the CLI actually consults.
- **No `REASONS_DOMAIN_ID` overload test** — no test verifies that CLI `--domain-id` beats `REASONS_DOMAIN_ID` beats `REASONS_PROJECT_ID`.

## 5. What the observations do *not* cover

- The full body of `reasons/cli.py:1304-1330` — I can infer the shape from the pattern match but not confirm the two blocks at 1306 and 1320 are equivalent.
- Non-Python env usage: Dockerfiles, shell scripts, `.env.sample`, CI YAML, `Makefile` — the audit only indexed `*.py`.
- Whether `REASONS_PROJECT_ID` ever appears in release notes / `CHANGELOG` — that would settle whether it is an intentional alias or a forgotten legacy name.

## Summary

- **Active PG config:** `REASONS_PG_CONNINFO` (8 prod reads, 6 of which are dispatch guards) + `REASONS_DOMAIN_ID` (1 read) + `REASONS_PROJECT_ID` (1 read, undocumented, likely legacy hedge).
- **Active non-PG config:** `HF_TOKEN`, `REASONS_HF_ORG`, `LANGFUSE_PUBLIC_KEY`, `GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_REGION`, `MIND_*`, `REASONS_DB`.
- **Test-only:** `DATABASE_URL`.
- **Removed legacy variables:** none are *marked* removed, but `REASONS_PROJECT_ID` is the only variable that survives with neither documentation nor a dedicated test — the strongest candidate for a de facto legacy alias.
- **Architectural invariant confirmed:** `reasons/pg.py` never reads `os.environ`; PG selection is entirely a `reasons/cli.py` concern.

## Topics to Explore

- [file] `reasons/cli.py` — Lines 1304-1330 contain the only production `REASONS_PG_CONNINFO` / `REASONS_DOMAIN_ID` / `REASONS_PROJECT_ID` precedence chain; the surrounding dispatch guards at 156/178/200/231/286/323 depend on it.
- [function] `reasons/cli.py:_backend_kwargs` — This is the single function that consumes the PG selector env vars and converts them to `pg_conninfo`/`domain_id` kwargs; audit any future change here for env-var drift.
- [file] `tests/test_pg_dispatch.py` — Contains the only tests that assert `REASONS_PG_CONNINFO` precedence; also contains the hermeticity gaps around `REASONS_DOMAIN_ID`.
- [general] `repository-wide-env-inventory` — Verify whether Dockerfiles, CI YAML, `.env.example`, or shell scripts set any `REASONS_*` variables that the Python audit did not observe.
- [file] `reasons/pg.py` — Confirm at scale that the backend remains parametrized (no `os.environ` calls) across the 3736 lines; the observation only returned the first 200.

## Beliefs

- `reasons-cli-has-8-pg-conninfo-production-reads` — `REASONS_PG_CONNINFO` is read in production at eight sites in `reasons/cli.py`: dispatch guards at lines 156, 178, 200, 231, 286, 323 and backend resolutions at lines 1306 and 1320.
- `cli-pg-flag-precedes-pg-conninfo-env` — At `reasons/cli.py:1306` and `1320`, `args.pg` is evaluated before `REASONS_PG_CONNINFO`, so the CLI flag always wins over the env var.
- `reasons-domain-id-has-two-env-fallbacks` — `reasons/cli.py:1309-1310` falls back from `REASONS_DOMAIN_ID` to `REASONS_PROJECT_ID`, making `REASONS_PROJECT_ID` an undocumented secondary alias for domain ID.
- `reasons-pg-backend-does-not-read-env` — The `PgApi.__init__` in `reasons/pg.py` accepts `conninfo` as a constructor argument and never calls `os.environ`; PG env resolution happens exclusively in `reasons/cli.py`.
- `database-url-is-test-only` — `DATABASE_URL` is read only in `tests/conftest.py` (lines 13, 25) and by no production module, so it is test-harness configuration rather than application configuration.
- `no-explicit-legacy-markers-exist` — The repository contains zero occurrences of the strings `legacy`, `obsolete`, `deprecated`, `removed`, or `no longer`, so no variable is formally annotated as legacy within the code.
- `test-env-hermeticity-misses-reasons-domain-id` — `tests/test_pg_dispatch.py:44` and `:60` scrub only `REASONS_PG_CONNINFO` and `REASONS_PROJECT_ID` from the environment even though production code also reads `REASONS_DOMAIN_ID` at `reasons/cli.py:1309`.
