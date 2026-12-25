---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Trace `_backend_kwargs` (~line 1399 region of `reasons/cli.py`) through to the `pg_conninfo`/`domain_id` signatures in `reasons/api.py`.

# Tracing `_backend_kwargs` → the `pg_conninfo`/`domain_id` API signatures

This trace has three legs: (1) argparse → `_backend_kwargs`, (2) `_backend_kwargs` → `api.*` call sites, and (3) the `api.*` signatures themselves. Legs 1 and 2 are fully visible in the observations. **Leg 3 hits a genuine contradiction in the evidence**, which I'll flag explicitly rather than paper over.

## Leg 1: argparse → `_backend_kwargs` (cli.py, ≈ lines 1384–1395)

In the read window starting at line 1340, `_backend_kwargs` sits about 45 lines in (≈1384). Your "~line 1399" anchor actually lands on the `pg = getattr(...)` line inside the neighboring `_require_sqlite` (≈1399), immediately below it. The function:

```python
def _backend_kwargs(args):
    pg = getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO")
    did = (getattr(args, "domain_id", None)
           or getattr(args, "project_id", None)
           or os.environ.get("REASONS_DOMAIN_ID")
           or os.environ.get("REASONS_PROJECT_ID"))
    if pg:
        if not did:
            print("Error: --domain-id is required with --pg", file=sys.stderr)
            sys.exit(1)
        return {"pg_conninfo": pg, "domain_id": did}
    return {"db_path": args.db}
```

This is a **backend selector disguised as a kwargs factory**. It collapses five configuration sources into exactly one of two mutually exclusive dicts:

| Backend | Keys | Resolution order |
|---|---|---|
| Postgres | `pg_conninfo`, `domain_id` | `--pg` → `REASONS_PG_CONNINFO`; `--domain-id` → `--project-id` → `REASONS_DOMAIN_ID` → `REASONS_PROJECT_ID` |
| SQLite | `db_path` | `args.db` (accessed **unguarded** — every subparser must define `--db`, presumably defaulting to `reasons.db`, matching `DEFAULT_DB` in api.py) |

Three behaviors worth internalizing:

1. **Validation invariant**: a pg conninfo without a domain id is a hard error — stderr message plus `sys.exit(1)` *before* any `api` call is made.
2. **Silent drop**: a resolvable domain id *without* pg is computed and then discarded — the SQLite branch returns only `db_path`. `--domain-id` alone does nothing.
3. **`--project-id`/`REASONS_PROJECT_ID` look like legacy aliases** for `--domain-id`/`REASONS_DOMAIN_ID`, kept for back-compat at the lowest precedence.

The defensive `getattr(args, ..., None)` for `pg`/`domain_id`/`project_id` (versus bare `args.db`) suggests not every subparser attaches the pg options, or the author hedged against parser drift.

## Leg 2: `_backend_kwargs` → `api.*` (75 splat sites across cli.py's 4,468 lines)

The usage grep reports **75 total matches** but lists only the first 30 (truncated by line order — the `cmd_compact` splat at ≈1359 and `cmd_search` splat at ≈1419 visible in the window read are past the cutoff). The pattern is completely uniform:

```python
result = api.retract_node(args.node_id, reason=args.reason or "", **_backend_kwargs(args))   # line 141
result = api.assert_node(args.node_id, **_backend_kwargs(args))                              # line 361
result = api.get_stats(**_backend_kwargs(args))                                               # line 517
result = api.propagate(**_backend_kwargs(args))                                               # line 873
```

So the **implied contract** on the api layer is: every one of these functions (`assert_node`, `compact`, `search`, `show_node`, `trace_assumptions`, `propagate`, `get_log`, …) accepts either `db_path=...` or `pg_conninfo=..., domain_id=...` as keyword arguments. This fits api.py's stated design — its module docstring says each function "opens the database, operates, saves, and closes," so the backend kwargs are how each call tells the api which storage to open.

The escape hatch is `_require_sqlite(args, command_name)` (≈1398–1402), which duplicates the pg resolution logic and exits for pg-incompatible commands. `cmd_embed` is the worked example: it calls `_require_sqlite(args, "embed")` and then passes `db_path=args.db` *explicitly*, bypassing `_backend_kwargs` entirely.

## Leg 3: the `api.py` signatures — the trace breaks here

This is where the observations contradict your premise. Three greps were run against `reasons/api.py`:

- `pg_conninfo` → **0 matches**
- `domain_id` → **0 matches**
- `^def ` → **0 matches**

The third result is provably wrong: the head read of api.py (lines 1–150) shows `def _is_visible`, `def _get_node_tags`, `def _filter_by_tags`, `def _resolve_namespace`, and `def _with_network` at column 0. **At least one grep against this file is broken, which means the 0-match results for `pg_conninfo`/`domain_id` are not trustworthy evidence of absence** — the grep tool and the file-read tool appear to be seeing different things (stale index, different worktree state, or a tooling failure on this 6,704-line file).

Meanwhile, what the *visible* head of api.py shows is aggressively file/SQLite-shaped:

- `import sqlite3`; `_get_node_tags` and `_filter_by_tags` call `sqlite3.connect(db_path)` **directly**, bypassing `Storage`.
- `_with_network(db_path: str)` constructs `Storage(db_path)` and validates its `_network_cache` with `os.path.getmtime(db_path)` — an mtime check only makes sense for a filesystem path, not a conninfo string.
- `pubsub.has_subscribers(db_path)` is likewise keyed by file path.

So one of two things is true, and the observations can't distinguish them:

1. **The greps failed**, and deeper in api.py's 6,704 lines the `pg_conninfo`/`domain_id` parameters exist (your premise), with the Postgres code paths living past line 150 — but note that even then, the visible helpers (`_get_node_tags`, `_with_network`'s mtime cache) would be SQLite-only bottlenecks a pg path must route around.
2. **The greps are accurate and there's version/module skew** — cli.py is pg-aware but this api.py isn't, in which case every pg-mode command would raise `TypeError` on the unexpected `pg_conninfo` kwarg. (We also never observed cli.py's `import` of `api`, so we can't even confirm `api` resolves to `reasons/api.py`.)

## What's missing to complete the trace

- cli.py's import statement for `api` (which module `api.` actually resolves to).
- The real signatures of representative endpoints (`assert_node`, `compact`, `search`) read directly from api.py, not via grep.
- `reasons/storage.py`'s `Storage.__init__` — whether it branches on `pg_conninfo`/`domain_id` or a Postgres sibling class exists.
- The argparse wiring in cli.py that defines `--db`, `--pg`, `--domain-id`, `--project-id` (likely a shared parent parser).
- A reliable repo-wide search for the literal `pg_conninfo` outside cli.py.

## Topics to Explore

- [function] `reasons/api.py:assert_node` — cli.py line 361 splats `**_backend_kwargs(args)` into it; reading its actual signature directly (grep on api.py proved unreliable) settles whether `pg_conninfo`/`domain_id` parameters exist.
- [file] `reasons/storage.py` — `Storage(db_path)` is the only storage constructor visible in api.py; its `__init__` (or a Postgres sibling) is where backend selection must ultimately land.
- [general] `pg-conninfo-consumers` — A repo-wide search for the literal `pg_conninfo` outside `reasons/cli.py` would locate the real consuming signatures, since the api.py greps returned provably false results.
- [file] `reasons/cli.py` — The argparse wiring (likely a shared parent parser) defining `--db`, `--pg`, `--domain-id`, and `--project-id`; explains why `_backend_kwargs` uses defensive `getattr` everywhere except bare `args.db`.
- [general] `project-id-legacy-alias` — `--project-id` and `REASONS_PROJECT_ID` appear to be deprecated aliases for `--domain-id`/`REASONS_DOMAIN_ID`; git history or deprecation warnings would confirm.

## Beliefs

- `backend-kwargs-returns-either-pg-pair-or-db-path` — `_backend_kwargs` returns exactly `{"pg_conninfo", "domain_id"}` or exactly `{"db_path"}` — never both key sets, never a mix.
- `pg-requires-domain-id` — A pg conninfo (from `--pg` or `REASONS_PG_CONNINFO`) without a resolvable domain id makes `_backend_kwargs` print to stderr and `sys.exit(1)` before any `api` call executes.
- `domain-id-without-pg-is-silently-dropped` — A domain id resolved without a pg conninfo is discarded; the SQLite branch returns only `db_path`.
- `cli-flags-override-env-in-backend-selection` — `--pg` beats `REASONS_PG_CONNINFO`, and `--domain-id` > `--project-id` > `REASONS_DOMAIN_ID` > `REASONS_PROJECT_ID`.
- `tag-filtering-is-sqlite-coupled` — `_get_node_tags`/`_filter_by_tags` in api.py open `sqlite3.connect(db_path)` directly rather than going through `Storage`, so tag filtering is hard-coupled to a SQLite file path regardless of backend kwargs.
