---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# File: reasons/cli.py

# `reasons/cli.py` — Explanation

## Purpose

This is the **command-line entry point** for the Reason Maintenance System (RMS). It owns:

1. **`argparse` dispatch** — building the giant `reasons <command> [args]` CLI surface (~90 subcommands).
2. **Result formatting** — every `cmd_*` function calls one function in `reasons.api` and renders the returned dict as human-readable terminal output.
3. **Backend selection** — routing between SQLite (`--db`) and PostgreSQL (`--pg` + `--domain-id`) via `_backend_kwargs`.
4. **Capability gating** — refusing PostgreSQL for commands that haven't been ported (via `_require_sqlite` or inline checks).
5. **Process exit semantics** — CI-friendly exit code 1 on verification failures (`check-stale`, `check-quotes`, `check-integrity`) and on expected API errors.

It is deliberately thin: no business logic lives here. Every `cmd_*` handler is a ~10-line adapter of the shape:

```python
def cmd_X(args):
    try:
        result = api.X(..., **_backend_kwargs(args))
    except (KeyError, ValueError, ...) as e:
        print(f"Error: {e}", file=sys.stderr)
        sys.exit(1)
    # format result to stdout
```

---

## Key Components

### Front doors
- **`main()`** — constructs the `argparse.ArgumentParser`, registers global flags (`--db`, `--pg`, `--domain-id`, `--project-id`, `--version`), defines every subparser, then dispatches via the `commands` dict at the bottom. If `args.command` is falsy, prints help and `sys.exit(1)`.
- **`commands: dict[str, Callable]`** — the dispatch table. `commands[args.command](args)` is the single line of real "routing" logic. Adding a command requires both a subparser registration and a dict entry.

### Backend helpers
- **`_backend_kwargs(args) -> dict`** — the critical abstraction. Returns either `{"db_path": args.db}` or `{"pg_conninfo": pg, "domain_id": did}`. PG is triggered by `--pg` **or** `REASONS_PG_CONNINFO`. Domain ID resolution order: `--domain-id` → `--project-id` → `REASONS_DOMAIN_ID` → `REASONS_PROJECT_ID`. If PG is requested but no domain ID is available, prints an error and `sys.exit(1)`.
- **`_require_sqlite(args, command_name)`** — early guard for commands not yet ported to PG. Prints `Error: <cmd> is not supported with --pg` and exits 1.

### Argument parsing helpers
- **`_parse_visible_to(args)`** — splits `--visible-to TAG,TAG` into `list[str] | None`.
- **`_parse_tag_filters(args)`** — assembles `{topic: [...], origin: [...], priority: [...], stream: [...], tag: [...], status: [...]}` from repeatable argparse flags for `search` and `list`.
- **`_parse_tags(args)`** — CSV → list for `--tags` on proposal commands.

### Output helpers
- **`_warn_multi_premise(premise_count, any_mode)`** — prints a tip when an SL justification has ≥3 premises and `--any` was not used (helps users understand AND-semantics vs OR).
- **`_print_cascade(result)`** — splits `went_out` / `went_in` from an API cascade result into two labeled lists.
- **`_print_restoration_hints(hints)`** — when a multi-premise SL node goes OUT but the premises still survive, prints the exact `reasons add-justification <id> --sl <surviving> --any` command the user can run to restore it.
- **`_print_what_if_results(result, action, node_id)`** — depth-grouped, dependents-annotated renderer for `what-if` simulations, ending with `(database NOT modified)`.

### `derive` pipeline helpers
- **`_derive_one_round(args, round_num, report_state, cluster_cache, prompt_template)`** — the workhorse for `cmd_derive`. Loads network → builds prompt → invokes model → parses/validates proposals → either auto-applies (with `--auto` / `--exhaust`) or writes to file. **Return contract**: `-1` on error, `0` on saturation/dry-run/no-valid, `N>0` on additions.
- **`_write_derive_report(report_state, status)`** — writes JSON report at `report_state["report_path"]`, with `status` in `{"partial", "complete"}`.

### Notable per-command specifics
- **`cmd_derive`** — supports `--exhaust` (loops `_derive_one_round` up to `--max-rounds`, breaks on 0 added), `--cluster`/`--intra-cluster` (mutually exclusive; also mutually exclusive with `--sample`), `--dry-run` (shows prompt only), and cumulative cost tracking via `llm.reset_cost_tracker()`/`format_cost_summary()`.
- **`cmd_accept`** — inverse of `derive`: reads a proposals file, validates against the current network, applies. **Skips anything already in the network** (as reported by `validate_proposals`).
- **`cmd_supersede`** — dual-mode: `new_id` positional OR `--text` (with optional `--id`). Explicitly rejects specifying both.
- **`cmd_what_if`** — 3 actions (`retract`/`assert`/`supersede`), with `already_out`/`already_in` short-circuits, and optional `--text`/`--new-id` for supersede.
- **`cmd_list`** — `--by-impact` overrides `--sort` to `"impact"`; `--never-reviewed` makes `--not-reviewed-since` a no-op with a warning.
- **`cmd_check_stale`** — separates `reason == "truncated_hash"` from actual staleness, and calls `sys.exit(1)` at the end if any real staleness was found (CI enforcement).
- **`cmd_check_quotes`** — `--strict` promotes UNRESOLVED to a failure; `MISSING` always fails.
- **`cmd_check_integrity`** — exits 1 on any mutation detected by Merkle-hash verification.
- **`cmd_pull`** — trivial alias forwarding to `cmd_import_hf`.
- **`cmd_repair`** — also registered under `"research"` as a deprecated alias.
- **Multi-result LLM commands** (`review-beliefs`, `review-premises`, `repair`, `repair-premises`, `propose-update`, `contradictions`) — all follow the same pattern: reset cost tracker, optionally write JSON report to `reviews/…`, format per-item findings, optionally `--auto-retract`/`--auto-defeat`/`--auto-apply`, print cost summary.

---

## Patterns

### 1. Thin-adapter pattern
Every `cmd_*` wraps a single `api.*` call. Business logic lives in `reasons.api.*` (see `reasons_lib/api.py`); this file only does `argparse` + formatting + `sys.exit`.

### 2. `**_backend_kwargs(args)` for polymorphism
Backend choice is fully isolated in one helper. `cmd_*` functions that support both backends pass `**_backend_kwargs(args)`. Commands that don't support PG either call `_require_sqlite(...)` at the top or repeat the inline `if getattr(args, "pg", None) or os.environ.get(...)` check (older style — `mark-duplicate`, `mark-superseded`, `defeat-justification`, `defeat-with-scope`, `migrate-defeaters`, `classify-defeaters`).

### 3. Deferred imports for heavy modules
`llm`, `derive`, `ask`, `mcp_client`, `cluster`, `propose_update` are imported *inside* `cmd_*` bodies, not at module top. This keeps `reasons --help` fast and avoids pulling in `sentence-transformers` / model clients for commands that don't need them.

### 4. Naming convention: `cmd_<underscored_name>`
Subcommand `defeat-justification` → `cmd_defeat_justification`, `mark-duplicate` → `cmd_mark_duplicate`. The dispatch dict maps hyphenated CLI names to these functions.

### 5. stdout / stderr split
- **stdout**: data output (cascade lists, node listings, JSON, reports).
- **stderr**: warnings, "deriving with…", cost summaries, tips, and all `Error:` messages.
The distinction matters for piping: `reasons export --output=-` must not contaminate stdout.

### 6. CI-friendly exit codes
- Verification-style commands (`check-stale`, `check-quotes`, `check-integrity`) `sys.exit(1)` when they find problems — this lets GitHub Actions fail on stale sources.
- Every `cmd_*` catches expected API exceptions and exits 1 with a `Error: {e}` line.

### 7. Optional-dict field introspection
Many output paths use `result.get("foo")` or `if result.get("foo"):` rather than assuming a schema. Handlers avoid crashing if a backend returns a minimal dict.

---

## Dependencies

### Imports (this file → others)
| Import | Purpose |
|---|---|
| `from . import api` | The entire API surface; every command delegates here |
| `from .ask import ask, search_source_chunks` | `cmd_ask`, `cmd_search_sources` |
| `from .mcp_client import McpBridge` | `cmd_ask --mcp` bridges |
| `from .derive import build_prompt, parse_proposals, validate_proposals, apply_proposals, write_proposals_file` | `_derive_one_round`, `cmd_accept` |
| `from .llm import invoke_model, reset_cost_tracker, format_cost_summary` | Every LLM-driven command |
| `from .cluster import ClusterCache` | `cmd_derive --cluster/--intra-cluster` |
| `from .propose_update import format_proposals_file` | `cmd_propose_update --format markdown` |
| `from importlib.metadata import version as _pkg_version` | `--version` pulls the distribution name `ftl-reasons` |
| `argparse, json, os, sys, pathlib.Path, datetime` | Stdlib |

### Imported by
- `reasons/mcp_client.py` and `reasons_lib/mcp_client.py` — likely for `--version` or CLI metadata (note: this file *also* imports `McpBridge` lazily inside `cmd_ask`, so the reverse dependency is safe — no circular import at load time).
- `reasons_lib/cli.py` — mirror/duplicate; the repo ships both `reasons/` and `reasons_lib/`, likely a `.py`-source vs. library-package split.
- `tests/test_cli.py`, `tests/test_pg_dispatch.py`, plus nearly every end-to-end test (round-trip, derive, review, verify, etc.) drives the CLI through this module.

---

## Flow

```
$ reasons <cmd> [opts]
       │
       ▼
  argparse parses argv → args.command
       │
       ▼
  if not args.command: print help; exit 1
       │
       ▼
  commands[args.command](args)
       │
       ▼
  cmd_X(args):
       │
       ├── [optional] _require_sqlite(args, "<name>")  ──── pgsql? → exit 1
       ├── [optional] deferred import (llm / derive / ask / ...)
       ├── [optional] _parse_visible_to / _parse_tag_filters / _parse_tags
       ├── [optional] manual arg validation (e.g. supersede new_id vs --text)
       │
       ▼
  try:
      result = api.X(..., **_backend_kwargs(args))
  except (KeyError, ValueError, FileNotFoundError, PermissionError, IndexError) as e:
      print(f"Error: {e}", file=sys.stderr); sys.exit(1)
       │
       ▼
  format result → stdout
  [optional] sys.exit(1) if verification found problems
```

The `--exhaust` mode of `cmd_derive` is the only multi-round loop:

```
cmd_derive --exhaust
    ├── build report_state (rounds list)
    ├── for round_num in 1..max_rounds:
    │     added = _derive_one_round(...)
    │     if added < 0:   sys.exit(1)
    │     if added == 0:  break (saturated)
    │     total_added += added
    └── _write_derive_report(report_state, "complete")
```

`_derive_one_round` internally:
1. `api.export_network(db_path=args.db)` — always SQLite for derive.
2. `derive.build_prompt(...)` with filters (domain, topic, depth, cluster, sample).
3. `llm.invoke_model(prompt, model, timeout)`.
4. `derive.parse_proposals(response)` → `derive.validate_proposals(proposals, nodes)`.
5. If `--auto`/`--exhaust`: `apply_proposals(valid, db_path)`; otherwise write `args.output`.
6. Append a round record to `report_state` and (optionally) rewrite the report.

---

## Invariants

1. **`_backend_kwargs` is the single source of DB connection info.** A `cmd_*` function must pass `**_backend_kwargs(args)` — never `db_path=args.db` directly unless it has also verified SQLite-only mode.
2. **`--pg` requires `--domain-id`** (or one of `--project-id` / `REASONS_DOMAIN_ID` / `REASONS_PROJECT_ID`). Enforced inside `_backend_kwargs`; commands calling it will exit 1 without a domain identifier.
3. **`_require_sqlite` must be called before any DB access** in SQLite-only commands. Placement is convention, not enforced by the framework — a new command must remember to add the guard.
4. **`cmd_ask`, `cmd_derive`, `cmd_accept`, `cmd_cluster_list`, `cmd_deduplicate`, `cmd_build_wiki`, `cmd_review_beliefs`, `cmd_review_justifications`, `cmd_review_premises`, `cmd_repair_premises`, `cmd_repair_smuggled`, `cmd_repair`, `cmd_propose_update`, `cmd_contradictions`, and the pin/check family are SQLite-only.** (`mark-duplicate`, `mark-superseded`, `defeat-justification`, `defeat-with-scope`, `migrate-defeaters`, `classify-defeaters` enforce the same rule inline.)
5. **`cmd_supersede` requires exactly one of `new_id` or `--text`.** Both → error; neither → error.
6. **`cmd_derive` requires `--cluster` XOR `--intra-cluster`; and neither may be combined with `--sample`.**
7. **`--format names-only` is honored by `status`, `explain`, `trace`, `list`, `list-gated`, `lookup`, `compact`, `cluster-list`.** Contracts differ slightly per command, but all suppress per-item bodies in favor of one ID per line.
8. **Verification commands exit 1 on failure.** `check-stale` on stale nodes; `check-quotes` on MISSING (always) and UNRESOLVED (only with `--strict`); `check-integrity` on any mutation. This is the CI contract.
9. **`_derive_one_round`'s return value is `-1` for error, `0` for stop, `>0` for additions.** Callers must check `< 0` before continuing the exhaust loop.
10. **The dispatch table is exhaustive**: any subparser registered without a `commands` dict entry will raise `KeyError` at dispatch time (undetected until that command is run). No introspection check enforces this.
11. **stdout is for data; stderr is for diagnostics and errors.** Piping `reasons export -o -` must remain clean.

---

## Error Handling

**Expected API exceptions** (`KeyError`, `ValueError`, `FileNotFoundError`, `PermissionError`, `IndexError`, occasionally `RuntimeError` from HF/API integrations) are caught **inside each `cmd_*`**, printed as `Error: {e}` to **stderr**, and turned into `sys.exit(1)`. Not every command catches every exception — the typical per-command list reflects what the underlying `api.*` function is documented to raise:

- `cmd_add`/`cmd_add_justification` — `ValueError` (invalid premise IDs, namespace issues).
- `cmd_retract`/`cmd_assert` — `KeyError` only (unknown node ID).
- `cmd_show`/`cmd_explain`/`cmd_trace`/`cmd_trace_access_tags` — `KeyError` and `PermissionError` (access tags).
- `cmd_import_hf`/`cmd_import_api`/`cmd_publish`/`cmd_export_api` — `RuntimeError` (network/auth) and `FileExistsError` (init needed).
- `cmd_supersede`, `cmd_challenge`, `cmd_defend`, `cmd_nogood`, `cmd_propose_*` — `KeyError`/`ValueError` (validation).

**Unexpected exceptions propagate.** The file does *not* install a global `sys.excepthook`; `TypeError`, `RuntimeError` not on a command's catch list, etc. surface as tracebacks. This is intentional in test/CI contexts so failures are loud.

**Explicit user-error paths** (before any API call) use `print(..., file=sys.stderr); sys.exit(1)`:
- `_backend_kwargs` when PG requested without domain ID.
- `_require_sqlite` when a SQLite-only command is invoked with `--pg`.
- `cmd_supersede` on `new_id` + `--text` conflict, or neither supplied.
- `cmd_defeat_with_scope` when the scope file is missing / empty / missing `missing_property`.
- `cmd_derive` on mutually exclusive clustering/sampling flags or missing prompt file.
- `cmd_what_if supersede` without `--text`.

**Soft warnings** (do not exit) go to stderr:
- `_warn_multi_premise` tip.
- `cmd_list` when `--never-reviewed` obsoletes `--not-reviewed-since`.
- `cmd_check_stale` when truncated hashes are found.
- Deprecation warning for `research`.
- PG-specific warnings when a command refuses `--pg` but no other error applies.

**Report writing is best-effort in `--exhaust` mode.** `_write_derive_report` is called after every round with `status="partial"`; if the final `_write_derive_report(..., "complete")` fails (disk error, etc.), the report still contains the most recent partial state trivially — but note there is no `try/except` around the write itself, so a `PermissionError` would crash `cmd_derive` after all the LLM work was done. This is a maintenance risk worth knowing about.

---

## Topics to Explore

- [file] `reasons/api.py` — The actual implementation of every `api.X()` call this CLI delegates to; also where `_backend_kwargs`'s returned dicts are actually consumed to dispatch SQLite vs PG.
- [function] `reasons/cli.py:_backend_kwargs` — The polymorphic backend-resolver whose implicit contract (return shape, env-var fallbacks) every other command depends on.
- [function] `reasons/cli.py:cmd_derive` — Largest command; illustrates the `_derive_one_round`/`_write_derive_report`/`--exhaust` pattern and how LLM cost tracking plugs in.
- [diff] `reasons_lib/cli.py` vs `reasons/cli.py` — The repo ships both trees; understand whether they're kept in sync manually or one is generated / one is a packaged shim.
- [general] `pg-backend-coverage` — The list of SQLite-only commands (via `_require_sqlite` or inline checks) reveals an incomplete PostgreSQL port; tracking which commands are still SQLite-only is the natural entry point for extending PG support.

## Beliefs

- `_backend-kwargs-requires-domain-id-with-pg` — Calling `_backend_kwargs(args)` with `args.pg` set but no `--domain-id`/`--project-id`/environment fallback prints an error and exits 1 without calling `api.*`.
- `cli-requires-sqlite-for-llm-commands` — Every LLM-driven command (`ask`, `derive`, `accept`, `cluster-list`, `deduplicate`, `build-wiki`, `review-*`, `repair-*`, `propose-update`, `contradictions`) calls `_require_sqlite` (or an inline pg check) before any `api.*` invocation, rejecting `--pg`.
- `cli-dispatches-via-commands-dict` — Subcommand routing is a flat `commands: dict[str, Callable]` in `main()`; adding a new subparser without a matching dict entry will only fail at invocation time (no import-time enforcement).
- `check-stale-exits-1-on-stale-nodes` — `cmd_check_stale` calls `sys.exit(1)` whenever any non-truncated-hash stale node is found, enabling CI failure on source-file drift.
- `cmd-ask-defers-mcpbridge-import` — `McpBridge` is imported inside `cmd_ask`'s body, not at module top, avoiding a circular import with `reasons/mcp_client.py` (which imports this CLI module); `cmd_ask` always closes bridges in a `finally` block.
