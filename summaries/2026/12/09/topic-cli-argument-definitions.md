---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Locate the real CLI parser and compare its project/scope options against API parameters.

# Locating the Real CLI Parser and Comparing Project/Scope Options to API Parameters

## 1. Which parser is the "real" one?

The package ships **two** `cli.py` files, but only one is real:

- `reasons_lib/cli.py` (3 lines) is a pure shim:
  ```python
  """Backwards-compatibility shim — use ``from reasons.cli`` instead."""
  from reasons.cli import *  # noqa: F401,F403
  ```
  It defines nothing — it re-exports `reasons.cli`.

- `reasons_lib/api.py` follows the same pattern for the API (`from reasons.api import *`).

The **entry point** is confirmed in `pyproject.toml` under `[project.scripts]`:

```
reasons     = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```

So `reasons.cli:main` is the real CLI, and inside that file:

- `def main():` — `reasons/cli.py:3390`
- `parser = argparse.ArgumentParser(` — `reasons/cli.py:3391`
- Subparsers are created starting at `p = sub.add_parser("init", ...)` — `reasons/cli.py:3406`, with ~98 `add_parser`/`add_argument` sites in total.

All the `cmd_*` handlers in the first ~1000 lines (`cmd_init`, `cmd_add`, `cmd_defeat_with_scope`, …) are just formatters — they delegate to `reasons/api.py` and pass `**_backend_kwargs(args)` through.

## 2. Project-related options: CLI vs. API

| CLI option | Where it lives | Scope | API counterpart |
|---|---|---|---|
| `--project-id` | `reasons/cli.py:3401` — `parser.add_argument(...)` | **Global** (attached to the top-level `ArgumentParser`, before any subparser) | No exact parameter of that name exists. The closest is `domain_id` on `api.init_db` (`def init_db(db_path=DEFAULT_DB, force=False, project_name="", pg_conninfo=None, domain_id=None)`). Presumably `_backend_kwargs` maps `--project-id` → `domain_id` for the PostgreSQL backend — **but the definition of `_backend_kwargs` is not in the returned slice**, so this mapping is inferred, not observed. |
| `--project-name` | `reasons/cli.py:3408` — `p.add_argument("--project-name", default="", help="Name for this belief network ...")` | **Subcommand-only**: attached to the `init` subparser created at `reasons/cli.py:3406` | Directly maps to `api.init_db(project_name=...)`, which is forwarded to `Storage.__init__(db_path, project_name="")` (`reasons/storage.py:149`) and, for the PG backend, `PgApi.init_db(project_name="")` (`reasons/pg.py:128`). |

The key asymmetry: `--project-id` is a **global** flag while `--project-name` is **`init`-scoped**. That matches the semantics — the PG "project"/domain identity applies to every command, whereas the SQLite DB's display name only matters at creation time.

From `cmd_init` (the first handler in `reasons/cli.py`):

```python
result = api.init_db(
    force=args.force,
    project_name=getattr(args, "project_name", "") or "",
    **_backend_kwargs(args),   # presumably injects db_path, pg_conninfo, domain_id
)
```

So the "project" surface today is:
1. `--project-name` → `api.init_db(project_name=...)` (a metadata label + default node-stem).
2. `--project-id` → back-end notion of "domain", forwarded as `domain_id` via `_backend_kwargs`.

## 3. Scope-related options: CLI vs. API

Only **one** scope option exists in the CLI grep: `--scope-file` at `reasons/cli.py:3481`, attached to the `defeat-with-scope` subparser created at `reasons/cli.py:3478`.

In `cmd_defeat_with_scope` the CLI *unpacks* the file before calling the API:

```python
scope_path = Path(args.scope_file)
...
data = json_mod.loads(scope_path.read_text())
scope_findings   = data.get("scope_findings", [])
missing_property = data.get("missing_property", "")
...
result = api.defeat_with_scope(
    args.node_id,
    args.justification_index,
    scope_findings,        # list, not a path
    missing_property,      # str, not a path
    defeater_type=...,
    defeater_id=...,
    defeat_reason_type=...,
    db_path=args.db,
)
```

The API `defeat_with_scope` therefore has **no** `scope_file` parameter — it takes `scope_findings: list` and `missing_property: str`. So:

- **`--scope-file` is not a 1:1 CLI mirror of any single API parameter** — it is a file-based convenience wrapper over two structured arguments (`scope_findings` and `missing_property`), with implicit validation (`"scope_findings is empty"` / `"missing_property is empty"` errors occur in the CLI, not the API).

There is **no** `--scope` flag and no `scope=` keyword parameter anywhere in `reasons/api.py`'s visible signatures — the only "scope" concept that touches the API is the pair of `defeat_with_scope` args above.

## 4. What the observations *don't* settle

To finish the comparison you'd need:

- The definition of `_backend_kwargs(args)` — it is used by every `cmd_*` handler (`cmd_add`, `cmd_retract`, `cmd_status`, …, all in `reasons/cli.py`) but does not appear in the returned first 1000 lines. Without it we can only *guess* that `--project-id` → `domain_id`. That is almost certainly the intent, given `api.init_db(..., domain_id=None)` and `PgApi(conninfo, domain_id)`, but it is not proven from the slice.
- The full body of the `init` subparser (~lines 3406–3410) and the `defeat-with-scope` subparser (~lines 3478–3492) — the grep shows only some `add_argument` calls (there may be `--db`, `--force`, `--type`, `--defeater-id`, etc. hidden between them).
- Whether any *other* handler reads `args.project_id` directly (in the visible handlers, none do; all pass through `**_backend_kwargs(args)`).

---

## Topics to Explore

- [function] `reasons/cli.py:_backend_kwargs` — The bridge that turns `--project-id`, `--pg`, `--db`, and `--domain-id` into API kwargs; needed to confirm `--project-id → domain_id`.
- [file] `reasons/storage.py` — `Storage.__init__(db_path, project_name="")` at line 149 defines how `project_name` actually materializes as a node stem / metadata.
- [file] `reasons/pg.py` — `PgApi.init_db(project_name="")` at line 128 shows the PG-side project abstraction; compare to storage for parities and divergences.
- [function] `reasons/api.py:defeat_with_scope` — Confirms the exact parameter names (`scope_findings`, `missing_property`) that `--scope-file` decomposes into.
- [general] `cli-vs-api-parameter-parity` — Audit whether other `add_argument` names (`--pg`, `--db`, `--domain-id`, `--visible-to`) map cleanly to `api.*` kwargs, or whether (like `--scope-file`) they require CLI-side preprocessing.

## Beliefs

- `real-cli-entry-is-reasons-cli-main` — The `reasons` console script declared in `pyproject.toml` under `[project.scripts]` resolves to `reasons.cli:main`; `reasons_lib/cli.py` contains only `from reasons.cli import *`.
- `argparse-parser-is-constructed-in-reasons-cli-main` — The single active `argparse.ArgumentParser` is built in `reasons/cli.py:main` at lines 3390–3391, with subparsers starting from `add_parser("init", ...)` at line 3406.
- `cli--project-name-maps-to-api-init_db-project_name` — `--project-name` (line 3408) is attached only to the `init` subparser and flows through `cmd_init` into `api.init_db(project_name=...)`, which is then forwarded to `Storage.__init__` (storage.py:149) and `PgApi.init_db` (pg.py:128).
- `cli--scope-file-maps-to-two-api-parameters` — `--scope-file` (line 3481) is a file-based wrapper: `cmd_defeat_with_scope` parses the JSON and passes `scope_findings` (list) and `missing_property` (str) as two separate positional arguments to `api.defeat_with_scope`.
- `cli--project-id-has-no-matching-project_id-api-parameter` — `--project-id` (line 3401) is a global parser argument with no visible `project_id=` keyword in any `reasons/api.py` signature; the closest API concept is `domain_id` on `api.init_db`, and the actual translation (if any) happens inside `_backend_kwargs`, which is not in the returned slice.
