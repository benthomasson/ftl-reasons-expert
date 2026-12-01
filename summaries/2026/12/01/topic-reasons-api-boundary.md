---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Every CLI command and MCP tool funnels into `reasons.api`; the builder, if production, must be reachable through that module.

## How the Rustbelt Fits Together

The claim has two parts. The first is fully verifiable from the observations. The second ("builder, if production, must be reachable through `reasons.api`") is a design consequence that the observations support indirectly — but they do **not** contain direct evidence of a builder module or a production mode, so I'll separate fact from inference.

---

### 1. Two end-user surfaces, both declared in `pyproject.toml`

The only entry points the package installs are:

```toml
[project.scripts]
reasons = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```

So the entire externally addressable surface is:
- the `reasons` shell command → `reasons/cli.py`
- the `reasons-mcp` stdio MCP server → `reasons/mcp_server.py`

There is no third console script. `reasons_lib` is published as a package, but its `api.py` is explicitly a shim (`reasons_lib/api.py:1-2`) that just does `from reasons.api import *`. So the shim already funnels to `reasons.api`, not anywhere else.

---

### 2. The CLI is a thin adapter over `reasons.api`

`reasons/cli.py` opens with:

> "Thin wrappers around reasons.api — each command calls an api function and formats the result dict for terminal output." — `reasons/cli.py:3`

The imports confirm it (from `imports_in_reasons_cli`): only `argparse`, `json`, `os`, `sys`, `pathlib.Path`, `importlib.metadata.version`, and `from . import api` (`reasons/cli.py:15`). No storage, network, or builder imports.

Every visible `cmd_*` handler delegates immediately, e.g.:

- `cmd_init` → `api.init_db(...)`
- `cmd_add` → `api.add_node(...)`
- `cmd_add_justification` → `api.add_justification(...)`
- `cmd_remove_justification` → `api.remove_justification(...)`
- `cmd_retract` → `api.retract_node(...)`
- `cmd_mark_duplicate` → `api.mark_duplicate(...)`
- `cmd_mark_superseded` → `api.mark_superseded(...)`
- `cmd_defeat_justification` → `api.defeat_justification(...)`
- `cmd_defeat_with_scope` → `api.defeat_with_scope(...)`
- `cmd_migrate_defeaters` → `api.migrate_retract_to_defeaters(...)`
- `cmd_classify_defeaters` → `api.classify_defeat_reason_types(...)`
- `cmd_assert` → `api.assert_node(...)`

The argparse subparsers are wired (visible at `reasons/cli.py:3461`, `3600`, `3790`, `3882`), so each subcommand maps 1:1 onto one of these `cmd_*` functions, and thus onto a single `api.*` call. Post-processing is only formatting: e.g. `_print_cascade` (`reasons/cli.py`), `_print_restoration_hints`, `_warn_multi_premise`. No business logic lives in `cli.py`.

One important nuance: some commands deliberately guard against the PostgreSQL backend (e.g. `cmd_mark_duplicate` exits with "not supported with --pg"), but that guard is still implemented *in the CLI*, not by bypassing `api`. The backend selection is also a pass-through: `**_backend_kwargs(args)` forwards `pg_conninfo`/`domain_id` into `api.*`, and `api` re-dispatches to `reasons.pg.PgApi` via `_pg_dispatch` (`reasons/api.py`). So even the Postgres path goes through `reasons.api`.

---

### 3. The MCP server is a thin adapter over `reasons.api`

`reasons/mcp_server.py` imports only `json`, `os`, and `from reasons import api` (`reasons/mcp_server.py:23`). No direct storage or network imports.

Every `@mcp.tool()` function body delegates to an `api.*` function:

- `search` → `api.search(...)`
- `show` → `api.show_node(...)`
- `explain` → `api.explain_node(...)`
- `list_beliefs` → `api.list_nodes(...)`
- `add` → `api.add_node(...)`
- `retract` → `api.retract_node(...)`
- `assert_belief` → `api.assert_node(...)`
- `what_if` → `api.what_if_assert` / `api.what_if_supersede` / `api.what_if_retract`
- `add_justification` → `api.add_justification(...)`
- `nogood` → `api.add_nogood(...)`
- `trace` → `api.trace_assumptions(...)`
- `compact` → `api.compact(...)`
- `propose_update` → `api.propose_update(...)` + `api.store_llm_proposals(...)`
- `propose_retract` → `api.propose_retraction(...)`
- `propose_supersede` → `api.propose_supersession(...)`
- `propose_add` → `api.propose_addition(...)` (surfaced in the truncated content)

The only logic in the server is packaging/formatting: `json.dumps(..., indent=2)`, converting `KeyError` to `{"error": ...}`, `_find_db`/`_get_db` for lazy database path discovery (`reasons/mcp_server.py`). Absolutely no TMS operations in the adapter.

---

### 4. `reasons.api` is the shared hub

Two facts make `reasons.api` the explicit design center:

1. **Its own docstring** (`reasons/api.py:1-8`):
   > "This module provides standalone functions that any Python caller can use (CLI, LangGraph tools, scripts) without dealing with Storage lifecycle or argparse."

2. **It loads, operates, saves, and closes** the DB internally. `_with_network(db_path, write=False)` in `reasons/api.py` is a context manager that loads `Storage(...).load()`, applies operations, calls `store.save(...)` and `store.close()` on exit, and caches read-only snapshots by mtime. So neither the CLI nor the MCP server needs to know about `Storage` — the API does.

3. **Even the Postgres backend reaches back into `reasons.api`** for shared constants and helpers: `reasons/pg.py:943`, `1085`, `1324` import `_STOP_WORDS`, `NEGATIVE_TERMS`, `NEGATIVE_CLASSIFY_PROMPT`, `NEGATIVE_BATCH_SIZE`, `_TOPIC_STOP_WORDS` from `reasons.api`. That is consistent with `api` being the authoritative module for shared behavior across backends — `_pg_dispatch` (`reasons/api.py`) calls `PgApi` methods, which in turn import `reasons.api` symbols.

Other internal callers (`reasons/ask.py:14`, `reasons/derive.py:18`, `reasons/repair.py:303`, `370`, `513`, `reasons/contradictions.py:117`) also import through `reasons.api`, which is the intended pattern: any *user-facing* feature must be exported there.

---

### 5. The "builder, if production, must be reachable through `reasons.api`" claim

The observation set does **not** expose a module named `builder`, nor a "production" mode. The `find_builder_and_production_mentions` search returned 41 matches, but every reviewed match is incidental:

- "produced by export" in `api.py:2178` and `cli.py:3461`, `3600` — serialization wording, not a build system
- "production-ready" in test fixture text (`tests/test_derive.py:196`)
- `deploy-prod` test fixture in `tests/test_build_wiki.py:106-114`
- "reproducible sampling/clustering" seeds (`cli.py:3461`, `3790`, `3882`)

So there is **no direct evidence that a `builder` module or a "production" tier exists**. The claim therefore has to be read as a *design constraint*, not an observed component:

> **Because the CLI and MCP server import only `reasons.api`** (`reasons/cli.py:15`, `reasons/mcp_server.py:23`) and delegate every command/tool to an `api.*` function, any capability that is meant to be reachable from a `reasons` CLI invocation or a `reasons-mcp` tool call **must be implemented in, or re-exported from, `reasons.api`.** A builder that is "production" (i.e. exposed to end users) cannot be reachable via some other internal module — it has to be surfaced on `reasons.api`, or the adapters would need to be changed.

Equivalently: `reasons.api` is the *single choke point* through which all production functionality flows. If a builder is added but not exported by `reasons.api`, it is unreachable from the two installed console scripts and from the backwards-compat shim.

---

### 6. What is missing / caveats

- Only the first 400 lines of `reasons/api.py` (of 6316) are visible. The builder (if present) is almost certainly defined later; its existence and whether it is exported cannot be confirmed here.
- Only the first 400 lines of `reasons/mcp_server.py` (of 600) and `reasons/cli.py` (of 4192) are visible; the lower halves (e.g. the `main()` function and full subparser registry) are not shown, so I cannot exhaustively enumerate every subcommand/tool.
- No files matching `*builder*` or `*prod*` were listed, and no direct word-boundary search on `\bbuilder\b` was run.
- `reasons/pg.py` is not fully visible, so I cannot confirm whether `PgApi` covers every CLI/MCP operation (the CLI indicates several are intentionally not supported under `--pg`).

---

## Topics to Explore

- [file] `reasons/api.py` — Read the remaining ~5900 lines to locate whether a builder/factory lives there and whether it's exported.
- [function] `reasons/cli.py:main` — Enumerate every subparser so the complete command→`api.*` mapping is explicit rather than sampled.
- [file] `reasons/pg.py` — Check whether `PgApi` covers the same surface as `reasons.api` (the CLI hints it doesn't for several commands).
- [general] `builder-module-location` — Search for `*builder*` filenames and `class .*Builder` definitions; the observations do not reveal where a builder lives.
- [file] `reasons_lib/api.py` — Confirm the shim only re-exports `reasons.api` and cannot be an alternative funnel.

## Beliefs

- `cli-imports-only-api` — `reasons/cli.py:15` imports only `from . import api` (plus stdlib), so every CLI command must route through `reasons.api`.
- `mcp-imports-only-api` — `reasons/mcp_server.py:23` imports only `from reasons import api`, so every `@mcp.tool()` delegates to an `api.*` function.
- `api-owns-storage-lifecycle` — `reasons/api.py` `_with_network` opens, loads, saves, and closes `Storage`, so adapters never touch the database directly.
- `api-dispatches-to-pg-backend` — `reasons/api.py` `_pg_dispatch` forwards Postgres calls to `reasons.pg.PgApi`, keeping the funnel through `reasons.api`.
- `builder-reachability-requires-api-export` — Any feature exposed via the installed `reasons` / `reasons-mcp` entry points must be implemented in or re-exported from `reasons.api`; no other module is imported by the adapters.
- `builder-existence-unconfirmed` — The observation set contains no `builder` module or "production" mode; the 41 matches are incidental (serialization wording, test fixtures, reproducible seeds).
