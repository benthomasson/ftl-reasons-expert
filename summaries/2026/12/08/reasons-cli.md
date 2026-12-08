---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# File: reasons/cli.py

# `reasons/cli.py` — Command-Line Interface for the Reason Maintenance System

## Purpose

This module is the **entire `reasons` command-line surface**. As its docstring states:

> *"Thin wrappers around reasons.api — each command calls an api function and formats the result dict for terminal output."*

Every user-facing operation of the belief-network tool (adding nodes, retracting beliefs, computing cascades, checking quote provenance, running LLM-driven derive/review/repair loops, importing/exporting networks, hashing sources, publishing to HuggingFace, etc.) is exposed here as a `cmd_<name>(args)` function. The CLI itself owns **no domain logic** — it only:
1. parses argv into an `argparse.Namespace`,
2. translates `args` into `(positional, keyword)` arguments for the matching `api.*` function (choosing SQLite vs PostgreSQL backends),
3. formats the returned dict for a human or a pipeline (`--format`, `--json`, `names-only`),
4. converts errors into `print(..., file=sys.stderr)` + `sys.exit(1)`.

## Key Components

### Backend-selection helpers (the core abstraction)

- **`_backend_kwargs(args)`** — resolves the storage backend for the call. Reads `--pg` / `REASONS_PG_CONNINFO` and `--domain-id` / `--project-id` / `REASONS_DOMAIN_ID` / `REASONS_PROJECT_ID`. If PG is configured, it **requires** a domain id (exits 1 otherwise) and returns `{"pg_conninfo": ..., "domain_id": ...}`; otherwise returns `{"db_path": args.db}`. Every `cmd_*` funnels through this.
- **`_require_sqlite(args, command_name)`** — hard-fails (stderr + `sys.exit(1)`) when `--pg` is set. Used by commands that depend on local SQLite/FTS5 or Merkle/git-side effects (`check-integrity`, `check-quotes`, `backfill-hashes`, `pin-*`, `embed`, `similar`, `derive`, `accept`, `ask`, `build-wiki`, `review-*`, `repair*`, `propose-update`, `contradictions`, `deduplicate`, `cluster-list`, `search-sources`).
- **`_parse_visible_to(args)`** — splits `--visible-to TAG,TAG` into a list (or `None`).
- **`_parse_tag_filters(args)`** — builds the `{topic: [...], status: [...], origin: [...], ...}` dict used by `search` and `list`.

### Output-shaping helpers

- **`_print_cascade(result)`** — splits `went_out` vs `went_in` from a cascade result and prints `[-]` / `[+]` lines. Called by `retract`, `assert`, `nogood`, etc.
- **`_print_restoration_hints(hints)`** — when a multi-premise SL node goes OUT but some premises survive, prints a concrete `reasons add-justification ... --any` recipe. This implements the "if any single premise is sufficient" advisory.
- **`_warn_multi_premise(premise_count, any_mode)`** — prints the tip for SLs with ≥3 premises and no `--any`.
- **`_print_what_if_results(result, action, node_id)`** — shared formatter for `retract`/`assert`/`supersede` simulations; iterates the depth-ordered `retracted`/`restored` lists.
- **`_print_out_hidden(out_hidden)`** — writes to **stderr** the count of matching OUT nodes that were suppressed (so `search`/`lookup` stdout stays machine-parseable).
- **`_write_derive_report(report_state, status)`** — writes the per-round derive JSON report to `report_state["report_path"]`.

### The `cmd_*` functions (≈90 of them)

Organised by domain:
| Domain | Functions |
|---|---|
| Schema | `cmd_init` |
| Justifications | `cmd_add`, `cmd_add_justification`, `cmd_remove_justification`, `cmd_defeat_justification`, `cmd_defeat_with_scope` |
| Retraction/assertion | `cmd_retract`, `cmd_assert`, `cmd_mark_duplicate`, `cmd_mark_superseded`, `cmd_supersede`, `cmd_convert_to_premise` |
| Simulation | `cmd_what_if` (retract/assert/supersede, never writes) |
| Inspection | `cmd_status`, `cmd_stats`, `cmd_show`, `cmd_explain`, `cmd_trace`, `cmd_trace_access_tags`, `cmd_list`, `cmd_list_gated`, `cmd_list_nogoods`, `cmd_list_negative`, `cmd_log`, `cmd_namespaces`, `cmd_topics` |
| Tags / sources / metadata | `cmd_tag`, `cmd_untag`, `cmd_tags`, `cmd_add_source`, `cmd_set_metadata`, `cmd_get_metadata` |
| Challenge/defend | `cmd_challenge`, `cmd_defend`, `cmd_nogood` |
| Import/export | `cmd_import_agent`, `cmd_sync_agent`, `cmd_import_beliefs`, `cmd_import_json`, `cmd_import_hf`, `cmd_pull`, `cmd_publish`, `cmd_import_api`, `cmd_export_api`, `cmd_export`, `cmd_export_markdown`, `cmd_export_card` |
| Provenance / hashing | `cmd_hash_sources`, `cmd_check_stale`, `cmd_check_quotes`, `cmd_check_integrity`, `cmd_backfill_hashes`, `cmd_pin_sources`, `cmd_pin_update`, `cmd_pin_lines` |
| Search / embeddings | `cmd_search`, `cmd_lookup`, `cmd_similar`, `cmd_embed`, `cmd_ask`, `cmd_search_sources`, `cmd_compact` |
| Clustering | `cmd_cluster_list`, `cmd_deduplicate` |
| Derive / review / repair | `cmd_derive`, `cmd_accept`, `cmd_review_beliefs`, `cmd_review_justifications`, `cmd_review_premises`, `cmd_repair_premises`, `cmd_propose_update`, `cmd_repair_smuggled`, `cmd_repair` (aliased as `research`), `cmd_contradictions` |
| Proposal lifecycle | `cmd_propose_retract`, `cmd_propose_supersede`, `cmd_propose_add`, `cmd_propose_nogood`, `cmd_proposals`, `cmd_proposal`, `cmd_accept_proposal`, `cmd_reject_proposal`, `cmd_withdraw_proposal` |
| Reports | `cmd_report_gated`, `cmd_report`, `cmd_verify`, `cmd_build_wiki` |
| Merge / sync | `cmd_merge`, `cmd_sync_status` |

### `cmd_derive` — the one non-thin command

`cmd_derive` is the only command with real orchestration. It:
- Validates mutually exclusive flags (`--cluster` vs `--intra-cluster` vs `--sample`).
- Optionally loads a `ClusterCache` from `reasons.cluster`.
- Calls `_derive_one_round` once, or loops it up to `--max-rounds` when `--exhaust` is set, stopping early when a round returns `0` added beliefs (**saturation**).
- Writes a timestamped JSON report under `--report-dir` (default `reviews/`), streaming partial results via `_write_derive_report(..., "partial")` so a crash doesn't lose work.
- Prints an LLM cost summary via `format_cost_summary()`.

`_derive_one_round` is the primitives pipeline: reload the network → `build_prompt` → `invoke_model` → `parse_proposals` → `validate_proposals` → either `write_proposals_file` (needs user review) or `apply_proposals` (when `--auto`/`--exhaust`).

### `main()`

Builds one `argparse.ArgumentParser(prog="reasons", ...)`:
- Root options: `--version` (reads `_pkg_version("ftl-reasons")`), **`--db`**, **`--pg`**, **`--domain-id`**, `--project-id` (deprecated alias).
- One `add_subparsers()` entry per command, each registering its own positional/keyword options.
- At the end, a **dispatch table** `commands: dict[str, Callable]` maps command name → `cmd_*`. `research` is aliased to `cmd_repair`; `pull` → `cmd_pull` (which just delegates to `cmd_import_hf`).

Because `--db`/`--pg` are declared on the **root** parser (not the subparsers), they must be supplied **before** the subcommand: `reasons --db path init`, not `reasons init --db path`.

## Patterns

1. **Dispatch table / `cmd_*` convention.** Adding a command is two lines: `sub.add_parser("foo", ...)` in `main()`, and `"foo": cmd_foo` in the `commands` dict.
2. **Result-dict contract with `api`.** Every `api.*` call returns a dict with well-known keys (`changed`, `went_out`, `went_in`, `removed`, `old_truth_value`/`new_truth_value`, `node_id`, `truth_value`, `total`, `nodes`, …). The CLI never recomputes these values; it only renders them.
3. **Lazy submodule imports.** Heavy or optional dependencies (`reasons.llm`, `reasons.derive`, `reasons.embeddings`, `reasons.ask`, `reasons.cluster`, `reasons.mcp_client`, `reasons.propose_update`, `subprocess`, `datetime`) are imported *inside* the `cmd_*` that needs them, keeping base startup fast and letting users install only what a given command needs.
4. **Backend polymorphism behind a single façade.** All `cmd_*` accept the same args shape; `_backend_kwargs` decides whether the eventual call gets `db_path=...` or `pg_conninfo=...` + `domain_id=...`. `_require_sqlite` opts a command out of the PG path.
5. **stderr for status, stdout for data.** Progress ("Deriving with …", cost summaries, "nodes would go OUT", the `_print_out_hidden` note) goes to stderr; query results, JSON dumps, and formatted reports go to stdout — so `reasons search q | jq` works.
6. **Format modes.** Many commands accept `--format {full,names-only,markdown,json,minimal,compact}` and short-circuit printing accordingly (e.g. `status`, `explain`, `list`, `search`, `cluster-list`).
7. **Cost tracking envelope.** LLM commands begin with `reset_cost_tracker()` and end with `format_cost_summary()` print to stderr (`derive`, `review-*`, `repair*`, `propose-update`, `verify`, `contradictions`).
8. **CI-friendly exit codes.** `check-stale`, `check-quotes`, `check-integrity` call `sys.exit(1)` when they find issues, so they can gate a pull request.

## Dependencies

**Imports (top of file):** `argparse`, `json`, `os`, `sys`, `pathlib.Path`, `importlib.metadata.version`, `subprocess`. The one non-lazy import is `from . import api`.

**Lazy imports inside functions:** `.embeddings` (`EmbeddingError`, `format_similar`), `.ask` (`search_source_chunks`, `ask`), `.mcp_client` (`McpBridge`), `.derive` (`build_prompt`, `parse_proposals`, `validate_proposals`, `apply_proposals`, `write_proposals_file`), `.llm` (`invoke_model`, `reset_cost_tracker`, `format_cost_summary`), `.cluster` (`ClusterCache`), `.propose_update` (`format_proposals_file`).

**Imported by:** `reasons/mcp_client.py` (surprisingly—likely for `_pkg_version` or shared constants), `reasons_lib/cli.py` (a mirror copy), and essentially the entire test suite — `test_cli`, `test_ask`, `test_derive`, `test_contradictions`, `test_repair*`, `test_review*`, `test_verify`, `test_build_wiki`, `test_check_stale_pinned_lines`, `test_roundtrip`, `test_pg_dispatch`, etc. So `cli.py` is a **public contract** for tests: renaming a `cmd_*`, removing a `--flag`, or changing output layout is a breaking change.

## Flow

```
argv
 └─ main()
     ├─ argparse builds Namespace(args.command, args.db, args.pg, ...)
     ├─ if no command: print_help(); exit(1)
     └─ commands[args.command](args)
          └─ cmd_<name>(args)
              ├─ (optional) _require_sqlite(args, name)  → exit 1 on --pg
              ├─ (optional) manual arg checks → sys.exit(1)
              ├─ kwargs = _backend_kwargs(args)         → {"db_path":...} | {"pg_conninfo":..., "domain_id":...}
              ├─ try: result = api.<op>(..., **kwargs)
              │   except KeyError/ValueError/IndexError/FileNotFoundError/PermissionError/RuntimeError/EmbeddingError:
              │       print(f"Error: {e}", file=sys.stderr); sys.exit(1)
              └─ format result dict to stdout, notes to stderr
```

Notable control-flow specifics:

- **`cmd_ask`** opens one `McpBridge` per `--mcp` argument, calls `ask(...)`, then **closes all bridges in a `finally` block** so a failed query doesn't leak subprocesses.
- **`cmd_derive --exhaust`** uses a `for round_num in range(1, max_rounds+1)` loop; the `else` clause (no `break`) reports "hit max rounds", while a `break` reports "saturated after N rounds". A negative return from `_derive_one_round` is treated as a fatal error.
- **`cmd_what_if`** dispatches to one of three api functions based on `args.action`, handling `already_out`/`already_in` as no-ops.
- **`cmd_check_stale`** splits `stale` into `truncated_hash` vs real stale, prints `MOVED` items separately with a `reasons pin-lines X START END` suggestion, and exits 1 if any real stale entries remain.

## Invariants

1. **PG requires a domain id.** `_backend_kwargs` refuses to call the api with `--pg` unless `--domain-id` / `--project-id` / `REASONS_DOMAIN_ID` / `REASONS_PROJECT_ID` is set.
2. **SQLite-only commands must call `_require_sqlite`.** A new command that depends on local files/git/FTS should invoke it or the same code path will silently produce wrong results on PG.
3. **Every dispatch entry must exist in `commands`.** `argparse` will happily parse a `sub.add_parser("foo")` that is not registered, then `commands[args.command]` raises `KeyError` in `main()`.
4. **`supersede` requires exactly one of `new_id` or `--text`.** `cmd_supersede` exits 1 if both or neither are given (`Error: cannot specify both new_id and --text` / `Error: either new_id or --text is required`).
5. **`derive --cluster`/`--intra-cluster` and `--sample` are mutually exclusive; `--cluster` and `--intra-cluster` are too.**
6. **`what-if supersede` requires `--text`.**
7. **`repair*` / `repair-smuggled` / `repair-premises` require either positional IDs or `--review-file`** (note: `cmd_repair_premises` prints the error and `return`s without `sys.exit(1)`, unlike its siblings — a small inconsistency).
8. **`defeat-justification`, `defeat-with-scope`, `mark-duplicate`, `mark-superseded`, `migrate-defeaters`, `classify-defeaters` explicitly refuse `--pg`** (rather than relying on `_require_sqlite`), printing a bespoke message.
9. **`_parse_visible_to` returns `None` (unrestricted) when `--visible-to` is absent**, an empty list when it is `""` — that empty list means "show only untagged nodes".

## Error Handling

- **Predictable domain errors → exit code 1.** Each `cmd_*` catches the specific exception types the underlying api is documented to raise:
  - `KeyError` — unknown node/proposal id
  - `ValueError` — bad arguments, invalid state transitions
  - `IndexError` — justification index out of range (`remove-justification`, `defeat-justification`, `defeat-with-scope`)
  - `FileNotFoundError` — missing import file / prompt file / scope file
  - `PermissionError` — `--visible-to` violation in `show`, `explain`, `trace`, `trace-access-tags`, `check-quotes`
  - `RuntimeError` — network/HF/api transport failures (`import_hf`, `publish`, `import_api`, `export_api`)
  - `EmbeddingError` — embedding endpoint failures (`embed`, `similar`)
  - `FileExistsError` — `init`/`import-hf` when the DB already exists; `cmd_init` additionally prints `"Use --force to reinitialize."`
- **Generic exception in `_derive_one_round`** → returns `-1`, which `cmd_derive` turns into `sys.exit(1)`.
- **Fail-soft where appropriate.** `report-gated`, `report`, `verify`, `propose-update` etc. print the LLM cost summary and exit 0 even with warnings; `verify` writes `retract_failed` / `stamp_failed` to stderr but does not roll back.
- **`check-stale`, `check-quotes`, `check-integrity` deliberately exit 1** when they find problems (stale source, missing quotation, Merkle mismatch) — intended for CI.
- **stderr/stdout discipline** — errors are always printed to `sys.stderr`; the output of the command always goes to `sys.stdout`. `_print_out_hidden` and `search`/`lookup` rely on this so a downstream pipe doesn't see the "N matching nodes are OUT" note.

### Minor inconsistencies worth knowing

- `_print_what_if_results` is called with `action="supersede"` too, but its local verbs only distinguish `"retract"` from *everything else*, so a supersede simulation prints "What if 'X' were asserted?" *in addition to* the correct outer header — cosmetic, but a gotcha during refactors.
- `cmd_supersede` calls `api.supersede_with_text(..., db_path=args.db, ...)` directly (bypassing `_backend_kwargs`) while the non-`--text` branch uses `**(_backend_kwargs(args))` — the `--text` path therefore does not work with `--pg`.
- `cmd_repair_premises` returns on missing-args where its peers `sys.exit(1)`.
- Root-level `--db`/`--pg` must precede the subcommand on the command line.

## Topics to Explore

- [file] `reasons/api.py` — The façade that `cli.py` wraps; every `cmd_*` depends on the result-dict contract defined here.
- [file] `reasons/llm.py` — `invoke_model`, `reset_cost_tracker`, `format_cost_summary` are the LLM envelope used by `derive`, `review-*`, `repair*`, `verify`, `contradictions`.
- [file] `reasons/derive.py` — The primitives (`build_prompt`, `parse_proposals`, `validate_proposals`, `apply_proposals`) that `_derive_one_round` sequences; the `--exhaust` saturation loop is driven by this contract.
- [function] `reasons/api.py:init_db` — The two-backend (SQLite vs PG domain) unification that `cmd_init` relies on for its `"db_path"` vs `"domain_id"` branching.
- [file] `reasons_lib/cli.py` — A mirrored copy of this file; worth diffing to see which side is canonical and which changes have diverged.
- [general] `pg-vs-sqlite-backend-dispatch` — How `_backend_kwargs` + `_require_sqlite` split the command surface between the two storage engines, and which commands are still SQLite-only.

## Beliefs

- `cli-requires-domain-id-with-pg` — When `--pg`/`REASONS_PG_CONNINFO` is set, `_backend_kwargs` exits 1 unless a domain id (`--domain-id`, `--project-id`, `REASONS_DOMAIN_ID`, or `REASONS_PROJECT_ID`) is also provided.
- `every-command-requires-a-dispatch-entry` — Each `add_parser("name", ...)` in `main()` must have a matching `name: cmd_<name>` in the `commands` dict or `main()` raises `KeyError` at dispatch time.
- `api-returns-dicts-and-cli-only-formats` — Every `api.*` call in a `cmd_*` returns a dict, and the CLI formats it without recomputing truth values.
- `derive-exhaust-loops-until-saturated` — `cmd_derive --exhaust` repeatedly calls `_derive_one_round` until it returns 0 added beliefs or `--max-rounds` is reached, writing a partial JSON report after each round.
- `check-stale-exits-1-on-stale-sources` — `cmd_check_stale` exits with status 1 when any node has a stale source (excluding truncated-hash and moved-only cases) so it can gate CI.
- `ask-closes-mcp-bridges-in-finally` — `cmd_ask` connects one `McpBridge` per `--mcp` and closes them in a `finally` block even when the underlying `ask` call raises.
- `llm-cost-tracking-wraps-llm-commands` — LLM-driven commands (`derive`, `review-*`, `repair*`, `propose-update`, `verify`, `contradictions`, `report`, `report-gated`, `build-wiki`) bracket their run with `reset_cost_tracker()` / `format_cost_summary()` and print the summary to stderr.
- `search-lookup-send-out-hint-to-stderr` — `cmd_search` and `cmd_lookup` print the "N matching node(s) are OUT; add --show-out" hint to stderr, keeping stdout machine-parseable.
