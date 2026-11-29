---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# File: reasons/cli.py

# `reasons/cli.py` — Explanation

## Purpose

`reasons/cli.py` is the **single terminal entry point** for the Reason Maintenance System (`reasons`). It is a deliberately *thin* adapter: every subcommand (`add`, `retract`, `derive`, `check-stale`, …) parses arguments, hands them to `reasons.api.*`, and formats the returned dict for a human. It owns:

- Argument parsing (argparse + subparsers) for all ~70 commands.
- Backend routing (SQLite vs Postgres) via `_backend_kwargs`.
- Consistent user-facing output formatting (cascade lists, what-if previews, stale reports, LLM cost lines).
- Small ergonomic helpers (tips, name-only output modes, report-file scaffolding).

It does **not** implement any belief-network logic — that lives in `reasons/api.py` and downstream modules (`storage.py`, `derive.py`, `llm.py`, etc.). Business invariants mostly live below this file; `cli.py` mainly enforces *CLI-level* invariants (mutually-exclusive flags, PG-unsupported commands, required `--domain-id`).

---

## Key Components

### Entry point and dispatch

- **`main()`** (last ~430 lines): builds the top-level parser, top-level flags (`--db`, `--pg`, `--domain-id`, `--project-id`, `--version`), registers every subparser, parses, and dispatches:
  ```python
  args = parser.parse_args()
  if not args.command:
      parser.print_help(); sys.exit(1)
  commands[args.command](args)
  ```
- **`commands` dict**: explicit string→handler map. Notably `"research": cmd_repair` (alias) and `"pull": cmd_pull` (which just calls `cmd_import_hf`). **A subparser name must exist as a dict key** or dispatch raises `KeyError`.

### Backend routing helpers

- **`_backend_kwargs(args)`** → dict. This is the *single* place backend choice is made:
  - Reads `--pg` / `$REASONS_PG_CONNINFO` → if set, requires `--domain-id` / `--project-id` / `$REASONS_DOMAIN_ID` / `$REASONS_PROJECT_ID`, else prints an error to `stderr` and `sys.exit(1)`.
  - Returns `{"pg_conninfo": pg, "domain_id": did}` or `{"db_path": args.db}`.
- **`_require_sqlite(args, command_name)`**: guard that errors out (exit 1) if PG is configured. Used by every command that has no `PgApi` implementation: `check-integrity`, `backfill-hashes`, `pin-sources`, `pin-update`, `pin-lines`, `ask`, `cluster-list`, `deduplicate`, `derive`, `accept`, `build-wiki`, `review-*`, `repair-*`, `propose-update`, `contradictions`.
- **`_parse_visible_to(args)`** → `list[str] | None`. Splits `--visible-to TAG,TAG` into stripped tags; `None` when absent.
- **`_parse_tag_filters(args)`** → `dict | None`. Collects repeatable `--topic/--origin/--priority/--stream/--tag` and `--workflow-status` (mapped to `status`) into a dict for filtered list/search commands.
- **`_parse_tags(args)`** → `list[str] | None` for the proposal commands.

### Output helpers

- **`_print_cascade(result)`**: splits `went_out` / `went_in` and prints `[-]` / `[+]` markers.
- **`_print_restoration_hints(hints)`**: prints the "restore with `reasons add-justification … --any`" tip when a multi-premise SL fails.
- **`_warn_multi_premise(premise_count, any_mode)`**: prints a tip when `premise_count >= 3` and `--any` was *not* used (subtle OR/AND misuse guard for `add`/`add-justification`).
- **`_print_what_if_results(result, action, node_id)`**: depth-grouped preview of retracted/restored sets for `what-if`.
- **`_write_derive_report(state, status)`**: serializes `derive` run state (rounds, filters, totals) to `reviews/derive-<ts>.json`.

### Command handlers

~70 functions named `cmd_*`, each shaped like:
```python
def cmd_x(args):
    try:
        result = api.x(..., **_backend_kwargs(args))
    except (KeyError, ValueError, FileNotFoundError, ...) as e:
        print(f"Error: {e}", file=sys.stderr); sys.exit(1)
    print(...)                       # format result dict
    if result.get("changed"): ...
```
They all rely on `getattr(args, "<flag>", default)` because argparse populates only the *active* subparser's namespace — flag lookups from other subparsers would otherwise `AttributeError`.

Standout handlers:
- **`cmd_derive`** + **`_derive_one_round`**: the most complex. `_derive_one_round` returns `int` — `-1` for load/model errors, `0` for saturation/dry-run, or `len(added)` / `len(proposed)` on success. In `--exhaust` mode `cmd_derive` loops `range(1, max_rounds+1)` with a **`for…else`** to detect hitting the cap. Filters are validated (`--cluster`/`--intra-cluster` vs `--sample` are mutually exclusive). Writes a JSON report via `_write_derive_report` after each round.
- **`cmd_check_stale`**: **exits with status 1 if any stale items exist** — CI-friendly. Splits `truncated_hash` (warning) from real staleness and prints `fresh/checked` footer.
- **`cmd_check_integrity`**: exits 1 if text/chain mutations are found.
- **`cmd_ask`**: `_require_sqlite` guarded, spins up `McpBridge` instances from `--mcp` commands, and **always closes them in a `finally`**.
- **`cmd_review_beliefs` / `cmd_review_premises` / `cmd_propose_update`**: define an inner `_build_report`/`_write_report` closure and pass a `on_batch` / `on_result` callback to the API so the JSON report is written incrementally ("partial" status) during long LLM runs, then again at "complete".
- **`cmd_supersede` / `cmd_what_if`**: enforce the `--text` vs positional `new_id` exclusivity, `sys.exit(1)` if neither/both provided.

---

## Patterns

1. **Thin-adapter / command-dispatch**: classic argparse + `dict[str, Callable]`. No `set_defaults(func=…)`; the mapping lives at the bottom of `main()`.
2. **`**kwargs` forwarding**: every call to `api.*` ends with `**_backend_kwargs(args)` — backend selection is centrally abstracted, and downstream `api` functions accept either `db_path` *or* `pg_conninfo`+`domain_id`.
3. **Lazy imports inside commands**: heavy optional deps (`.ask`, `.mcp_client`, `.derive`, `.llm.invoke_model`, `.cluster.ClusterCache`, `.propose_update.format_proposals_file`) are imported *inside* the handler, so cheap commands (`show`, `list`, `status`) don't pay LLM/embedding import cost.
4. **`reset_cost_tracker()` / `format_cost_summary()` pairing**: LLM-invoking commands reset the tracker at start and emit `format_cost_summary()` to **stderr** at the end.
5. **Partial-report callbacks**: long-running review loops get `on_batch`/`on_result` closures so a crash mid-run still leaves a `"partial"` JSON report on disk.
6. **`getattr(args, "flag", default)` everywhere**: essential because subparsers share one namespace object.
7. **Exit-code conventions**: `sys.exit(1)` for errors *and* for "findings" commands (`check-stale`, `check-integrity`) — the latter doubles as a non-zero CI gate.
8. **`format="names-only"` alternates**: most listing commands produce a machine-friendly single-column output for piping.

---

## Dependencies

**Imports (top of file):** `argparse`, `json`, `os`, `sys`, `pathlib.Path`, `importlib.metadata.version`.

**Primary in-repo import:** `from . import api` — the *only* top-level repo module. Everything else is imported lazily.

**Lazy imports by area:**
- `reasons/ask.py` (`ask`, `search_source_chunks`)
- `reasons/mcp_client.py` (`McpBridge`)
- `reasons/derive.py` (`build_prompt`, `parse_proposals`, `validate_proposals`, `apply_proposals`, `write_proposals_file`)
- `reasons/llm.py` (`invoke_model`, `reset_cost_tracker`, `format_cost_summary`)
- `reasons/cluster.py` (`ClusterCache`)
- `reasons/propose_update.py` (`format_proposals_file`)

**Depended on by:** `reasons/mcp_client.py`, `reasons_lib/*` (mirror tree), and ~20 tests including `tests/test_cli.py`, `tests/test_derive.py`, `tests/test_ask.py`, `tests/test_hf_default_org.py`, `tests/test_pg_dispatch.py`, `tests/test_roundtrip.py`.

---

## Flow

1. `reasons` → `pyproject` entrypoint → **`main()`**.
2. `argparse` fills `args` with the chosen subparser's namespace **plus** global flags (`db`, `pg`, `domain_id`, `project_id`).
3. `main()` dispatches via `commands[args.command](args)`.
4. Handler builds kwargs:
   - `**_backend_kwargs(args)` (SQLite `db_path` *or* PG `pg_conninfo`+`domain_id`),
   - `visible_to=_parse_visible_to(args)` when access tags apply,
   - `tag=_parse_tag_filters(args)` for search/list,
   - command-specific args.
5. Handles the API's return dict: prints result, cascade (`_print_cascade`), warnings (`_warn_multi_premise`), cost line, and optional JSON report.
6. Exits: `0` on success, `1` on handled exceptions or on findings that represent failure (`check-stale`, `check-integrity`, `derive --exhaust` errors).

Data transformation is minimal — mostly `dict` → formatted text. The heaviest transformation is `cmd_derive`'s loop: parse model output → validate → apply → accumulate `rounds` in `report_state` → write JSON.

---

## Invariants

1. **Backend is chosen in exactly one place** (`_backend_kwargs`). For PG, `--domain-id` (or `REASONS_DOMAIN_ID`) is mandatory — otherwise `sys.exit(1)` with an error to `stderr`.
2. **PG-unsupported commands must call `_require_sqlite` first** (or inline-check `--pg` / `REASONS_PG_CONNINFO`), so they never accidentally hit an SQLite-only API.
3. **Every subparser name must have an entry in `commands`** or the CLI will crash at dispatch with `KeyError`. Adding a subparser without adding a handler is a bug.
4. **`--cluster`/`--intra-cluster` / `--sample` are mutually exclusive** in `derive` (`sys.exit(1)` if violated). Same for `--text` vs positional `new_id` in `supersede`; `--text` required for `what-if supersede`.
5. **`_derive_one_round` return-value contract**: `-1` = error, `0` = saturated / dry-run / no proposals, `>0` = proposals found. `cmd_derive` relies on it to decide whether to keep looping or abort.
6. **Finding commands signal failure via exit code 1** — `cmd_check_stale` (stale items), `cmd_check_integrity` (mutations). CI scripts depend on this.
7. **`format_cost_summary()` output is stderr-only** — stdout is reserved for command results.
8. **`reset_cost_tracker()` is called at the start of any command that will invoke an LLM**, so the cost line reflects only the current invocation.

---

## Error Handling

- **Handled exception classes** wrapped in `try/except` around the API call, typically `(KeyError, ValueError, IndexError)`, sometimes `FileNotFoundError`, `FileExistsError`, `RuntimeError`, `PermissionError`. Each prints `"Error: …"` (or `"Access denied: …"`) to `stderr` and calls `sys.exit(1)`.
- **CLI-level validation errors** (missing `--text`, both `--text` and `new_id`, bad `--pg` + missing `--domain-id`, `--cluster` vs `--sample`, missing `--review-file` and `ids` in `repair*`, empty `scope_findings`) are printed to `stderr` and exit 1 *before* calling the API.
- **`_derive_one_round` swallows internal errors** — returns `-1`; the caller decides the exit.
- **Long-running review commands** report partial progress via `on_batch`, so a mid-run failure still leaves a usable JSON report; individual per-node failures (e.g. `auto_retract`, `auto_defeat`) are caught and reported per item without aborting the loop.
- **`cmd_ask` uses try/finally** to guarantee `McpBridge.close()` for every server it connected — no leaked subprocesses on error.
- **PG path** is fail-fast: unsupported commands never fall through to SQLite; they emit an explicit error and exit.

---

## Topics to Explore

- [file] `reasons/api.py` — The single module every CLI handler delegates to; understanding the API's return-dict shapes is the key to extending or debugging CLI output.
- [function] `reasons/cli.py:_backend_kwargs` — Central backend-selection logic; any new command needing Postgres support must route through this and its `domain_id` fallback chain.
- [file] `reasons/derive.py` — Implements `build_prompt`/`parse_proposals`/`validate_proposals`/`apply_proposals` that `_derive_one_round` orchestrates; examine to understand the proposal format.
- [file] `reasons/llm.py` — `invoke_model`, `reset_cost_tracker`, `format_cost_summary` underpin every LLM command's cost reporting path.
- [general] `pg-vs-sqlite-parity` — Why some commands are PG-unsupported (`defeat-justification`, `mark-duplicate`, `derive`, etc.); mapping which API functions have `PgApi` implementations reveals the migration surface.

## Beliefs

- `backend-selection-centralized-in-backend-kwargs` — All backend routing (SQLite `db_path` vs Postgres `pg_conninfo`+`domain_id`) is performed exclusively by `_backend_kwargs(args)` and forwarded as `**kwargs` to every `api.*` call.
- `pg-backend-requires-domain-id` — When `--pg` or `REASONS_PG_CONNINFO` is set, `_backend_kwargs` requires `--domain-id` / `--project-id` / `REASONS_DOMAIN_ID` / `REASONS_PROJECT_ID`, otherwise the CLI prints an error to stderr and exits 1.
- `pg-unsupported-commands-guarded-by-require-sqlite` — Commands like `ask`, `derive`, `check-integrity`, `build-wiki`, and `deduplicate` call `_require_sqlite(args, name)` first and exit 1 if a PG backend is configured.
- `subparser-name-must-match-commands-dict-key` — `main()` dispatches by `commands[args.command](args)`; adding a subparser without a matching dict entry causes a `KeyError` at runtime.
- `check-stale-exits-nonzero-on-findings` — `cmd_check_stale` calls `sys.exit(1)` when any non-`truncated_hash` stale node is reported, making the command a CI gate.
- `derive-one-round-return-contract` — `_derive_one_round` returns `-1` on error, `0` when saturated/dry-run/no proposals, and `>0` on success; `cmd_derive`'s exhaust loop relies on this to decide whether to stop.
