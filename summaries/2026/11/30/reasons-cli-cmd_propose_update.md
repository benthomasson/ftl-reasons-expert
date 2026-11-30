---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Function: cmd_propose_update in reasons/cli.py

## Overview

`cmd_propose_update` is the CLI handler for the `reasons propose-update` subcommand. It orchestrates an LLM-driven review pass over beliefs (optionally filtered by ID, namespace, sample size, or stale flag), collects structured update proposals (typically retract/supersede/rewrite candidates), prints them to the terminal, writes either a markdown or JSON "proposals" file, streams incremental JSON progress to a report file, and optionally persists the proposals into the `proposals` table for downstream lifecycle handling.

It's a **thin CLI wrapper** around `api.propose_update` — the actual LLM orchestration lives in the API layer; this function is responsible for option parsing, output formatting, batch-progress persistence, and the optional DB write.

## Purpose

- Give operators a one-command entry point for LLM-suggested updates to a belief network.
- Produce a human-readable reviewable artifact (markdown, default) or a machine-consumable JSON, usable with `reasons accept`-style downstream flows.
- Provide resilience for long LLM runs by writing a **partial** JSON report on each `on_batch` callback.
- Optionally push proposed updates into the `proposals` table (via `--store`) so they can be triaged with `proposals` / `proposal` / `accept-proposal` / `reject-proposal`.
- Emit a cost summary to stderr so operators can monitor LLM spend.

## Contract

**Preconditions**
- Must be running against a SQLite backend. `_require_sqlite(args, "propose-update")` calls `sys.exit(1)` with an error if `--pg` / `REASONS_PG_CONNINFO` is set.
- `args` must be the argparse namespace produced by the `propose-update` subparser (`ids: list[str]`, `model: str|None`, `timeout: int`, `stale_only: bool`, `namespace: str|None`, `sample: int|None`, `output: str|None`, `format: "markdown"|"json"`, `report_dir: str`, `no_report: bool`, `store: bool`, `proposer: str`, `db: str`).
- The DB at `args.db` must be a valid `reasons` database; `api.propose_update` will fail otherwise.

**Postconditions (happy path)**
- Proposals are printed to stdout, one line per proposal.
- An output file (markdown or JSON based on `--format`) is written to `args.output` or a default path.
- If reports are enabled, a `reviews/propose-update-<ts>.json` file ends up with `"status": "complete"` and the full result.
- If `--store` and there were proposals, `api.store_llm_proposals` has been invoked and per-item stored/skipped output is printed.
- Cost summary (if any) is printed to stderr.

**Postconditions (empty-proposals path)**
- Prints `"No updates proposed."` and returns **without** writing the output file, **without** finalizing the report to `"complete"`, and **without** printing the cost summary. This is a distinguishable behavioral branch — see "Error Handling / edge cases" below.

**Invariants**
- `report_path` is only created when `write_report` is true; `on_batch` only writes when `report_path is not None`.
- `cascades` is treated as optional (`result.get("cascades", {})`); formatted output tolerates its absence.
- Markdown rendering additionally requires a fresh `api.export_network` snapshot so node text can be shown in context; JSON rendering does not.

## Parameters

Parsed by the `propose-update` subparser (see `main()` in the same file):

| Parameter | Meaning | Edge cases |
|---|---|---|
| `args.ids` | Positional list of belief IDs to evaluate. `nargs="*"` → empty list when omitted. | Passed as `args.ids or None` to the API, so `[]` becomes "all IN beliefs". |
| `args.model` | LLM model string. Defaults from the CLI to `None`; function falls back to `"claude"`. | `--model` may be `"ollama:..."`, `"api:..."`, etc. — forwarded verbatim. |
| `args.timeout` | LLM timeout seconds (default 600). | Passed through; API decides how to enforce. |
| `args.stale_only` | Restrict to beliefs flagged stale. | Only meaningful if staleness has been computed elsewhere. |
| `args.namespace` | Namespace filter (default `None`); empty string deliberately means "local only". | Passed as-is so `""` is a distinct value from `None`. |
| `args.sample` | Randomly sample N beliefs. `None` means no sampling. | Mutually controlling with `ids`/`namespace` is delegated to the API. |
| `args.output` | Output file path (`-o`). `None` triggers `proposed-updates.{md,json}`. | Overwritten without prompting. |
| `args.format` | `"markdown"` (default) or `"json"` — chooses renderer and default filename. | argparse-restricted, so any other value is unreachable via CLI. |
| `args.report_dir` | Directory for streaming JSON reports (default `reviews`). | `mkdir(parents=True, exist_ok=True)`. |
| `args.no_report` | Boolean toggle to skip the streaming report. | When set, `report_path` is `None` and `on_batch` is a no-op. |
| `args.store` | If truthy and proposals exist, persist via `api.store_llm_proposals`. | Uses `getattr(args, "store", False)` — safe if the parser ever changes. |
| `args.proposer` | Identity to store on proposals (default `"llm"`). | Only used in the `--store` branch. |
| `args.db` | SQLite DB path. | Passed directly to `api.propose_update` (and `api.export_network` / `api.store_llm_proposals`). |

## Return Value

Returns `None`. All user-visible output goes to stdout/stderr, and all artifacts go to files or the DB. The caller (`main()`) simply invokes `commands[args.command](args)` and does not inspect a return value, so this function is a self-contained side-effecting command.

## Algorithm

1. `_require_sqlite(args, "propose-update")` — bail out for Postgres deployments.
2. Import locally-required modules/helpers: `_json`, `datetime`, `reset_cost_tracker`, `format_cost_summary`, and `format_proposals_file` from `.propose_update`. Importing `format_proposals_file` inside the function avoids importing the heavier module on every CLI invocation.
3. `reset_cost_tracker()` — zero out the per-invocation LLM cost accumulator.
4. Resolve `model` (fallback `"claude"`), `ts` (second resolution ISO timestamp), `write_report` (`not --no-report`), and `output_format` (`--format` or `"markdown"`).
5. If `write_report`: `mkdir -p` the report dir and construct `report_path = report_dir / f"propose-update-{ts.replace(':', '')}.json"`. The `:`-stripping is for Windows/quoted-path safety.
6. Define `on_batch(results)`: writes `{timestamp, status: "partial", model, proposals: results}` to `report_path`. Fires each time the API hands back a batch.
7. Call `api.propose_update(belief_ids=..., model=..., timeout=..., stale_only=..., namespace=..., sample=..., on_batch=..., db_path=...)`. The API returns a dict with `proposals`, `reviewed`, and possibly `cascades`.
8. Extract `proposals` and `cascades` (default `{}`).
9. **Early return** if `not proposals`: print `"No updates proposed."` and return. Note this bypasses output-file writing, final report status, `--store`, and the cost summary.
10. For each proposal: print `[ACTION] id (failure_mode, basis)` and, if present, the comment indented on a second line. Action is uppercased; `failure_mode` / `basis` are printed even if empty.
11. Print `"Reviewed N beliefs, M update(s) proposed"`.
12. **Markdown branch** (`output_format == "markdown"`):
    - Snapshot the whole network with `api.export_network(db_path=args.db)` so `format_proposals_file` can render each proposal's affected node text.
    - Choose `output_file = args.output or "proposed-updates.md"`.
    - Write `format_proposals_file(proposals, nodes=nodes, cascades=cascades)`.
    - Print `"Wrote proposals to <file>"`.
13. **JSON branch**:
    - Choose `output_file = args.output or "proposed-updates.json"`.
    - Dump `{timestamp, model, reviewed, proposals, cascades}` with `indent=2`.
14. If `write_report`, overwrite `report_path` with `{timestamp, status: "complete", model, reviewed, proposals}` and print `"  Report: <path>"`.
15. If `--store` and proposals exist: call `api.store_llm_proposals(result, proposer=..., db_path=...)`, print count and per-item `stored` / `skipped` lines. Note: the raw `result` dict (from `api.propose_update`) is what gets stored — so `store_llm_proposals` must accept the same shape.
16. Print `format_cost_summary()` to stderr if the tracker accumulated anything.

## Side Effects

- **Filesystem writes**:
  - Report file: partial updates on each batch; final `"complete"` write at the end (only if proposals existed).
  - Output file: markdown or JSON (`args.output` or default).
- **DB writes**: only via `api.store_llm_proposals` in the `--store` branch.
- **Network / LLM**: `api.propose_update` will invoke the configured model one or more times.
- **stdout/stderr**: proposal list, summary line, output-file path, report path, store results on stdout; cost summary on stderr.
- **Global state**: resets the process-wide LLM cost tracker (`reset_cost_tracker`) — safe because it's per-invocation.

## Error Handling

- **PG backend**: `_require_sqlite` prints `Error: propose-update is not supported with --pg` and calls `sys.exit(1)`.
- **Missing prompt file / network**: not relevant here — no prompt file in this command.
- **API exceptions**: unlike sibling commands (`cmd_propose_retract`, `cmd_propose_supersede`, `cmd_propose_add`, `cmd_propose_nogood`), **this function does not wrap `api.propose_update` in a `try/except`.** Any `KeyError` / `ValueError` / `FileNotFoundError` / LLM-related exception will traceback. That's a deliberate or accidental inconsistency to be aware of.
- **Empty proposals**: handled gracefully by early return, but leaves any partial report in `"partition"` status and skips cost output — this is a subtle contract the caller may need to know about when consuming `reviews/*.json`.
- **Missing proposal fields**: the print loop assumes `p["action"]`, `p["id"]` are always present; `failure_mode` and `basis` default to `""`; `comment` is checked via `.get`. If `action` or `id` is missing, a `KeyError` will surface here (unwrapped).
- **`export_network` failures** in markdown mode (e.g., DB got wiped mid-run) would raise; again unwrapped.

## Usage Patterns

```
reasons propose-update                       # judge all IN beliefs, markdown out
reasons propose-update --format json         # same, JSON out
reasons propose-update --stale-only --store  # only stale, persist into proposals table
reasons propose-update b1 b2 b3 -m claude --sample 50 --no-report
```

Typical workflow (with `--store`):
1. `reasons propose-update --store`
2. `reasons proposals --status pending`
3. `reasons proposal <id>` (inspect, see impact)
4. `reasons accept-proposal <id>` or `reasons reject-proposal <id>`

Without `--store`, the markdown/JSON artifact is the handoff to a human reviewer; there is no automatic importer back into `reasons` for that file (unlike `reasons accept` for derive outputs).

## Dependencies

- **Local helpers**: `_require_sqlite` (from this module) — guards against the PG backend.
- **LLM cost tracking**: `reasons.llm.reset_cost_tracker`, `reasons.llm.format_cost_summary`.
- **Proposal formatting**: `reasons.propose_update.format_proposals_file`.
- **API surface**: `reasons.api.propose_update`, `reasons.api.export_network` (markdown branch), `reasons.api.store_llm_proposals` (`--store` branch).
- **Python stdlib**: `json` (aliased `_json`), `datetime`, `pathlib.Path`.
- **CLI wiring**: registered as `"propose-update": cmd_propose_update` in `main()`'s `commands` dict; argument schema defined in the `propose-update` block of `main()`.

## Assumptions the code makes that types don't enforce

- `api.propose_update` returns a dict with at least `proposals: list` and `reviewed: int`. `cascades` is optional; anything else (e.g. `store_result` keys) is only assumed to exist inside `store_llm_proposals`.
- Each proposal dict contains `"action"` and `"id"`; may contain `"failure_mode"`, `"basis"`, `"comment"`.
- The batch argument handed to `on_batch` is JSON-serializable with the shape `{timestamp, status, model, proposals}`.
- `api.store_llm_proposals` returns a dict with `count`, `stored: [{proposal_id, action, node_id}]`, `skipped: [{node_id, reason}]`.
- The markdown renderer (`format_proposals_file`) tolerates cascades keyed by something that iterates as `(k, v)` and tolerates an empty `nodes` dict if `export_network` returns nothing.
- `args.format` is constrained to `"markdown" | "json"` — anything else falls into the JSON else-branch.

## Topics to Explore

- [function] `reasons/propose_update.py:format_proposals_file` — How proposals are rendered as a reviewable markdown document and how `nodes`/`cascades` supply context for each proposal ID.
- [function] `reasons/api.py:propose_update` — The LLM batching loop behind the `on_batch` callback, including how belief selection, prompt batching, and cascade prediction work.
- [function] `reasons/api.py:store_llm_proposals` — How LLM proposals become rows in the `proposals` table, including what fields are persisted for later accept/reject.
- [function] `reasons/llm.py:format_cost_summary` — The accumulator semantics behind the stderr cost line, and why the empty-proposals path skips it.
- [general] `proposal-lifecycle` — How `propose-update --store` interoperates with `proposals` / `proposal` / `accept-proposal` / `reject-proposal`, and whether the markdown/JSON artifact is consumed by any importer.

## Beliefs

- `propose-update-requires-sqlite` — `_require_sqlite` terminates the process with exit code 1 if `--pg` or `REASONS_PG_CONNINFO` is set, so this command cannot run against Postgres.
- `propose-update-writes-partial-report-on-each-batch` — When `--no-report` is not set, the `on_batch` callback overwrites the report file with `"status": "partial"` for every batch, and the final state is written as `"status": "complete"` at the end.
- `propose-update-returns-early-on-empty-proposals` — If `api.propose_update` returns zero proposals, the command prints `"No updates proposed."` and skips the output file, `"complete"` report write, `--store` invocation, and cost summary.
- `propose-update-does-not-catch-api-errors` — Unlike `cmd_propose_retract`/`cmd_propose_supersede`/`cmd_propose_add`/`cmd_propose_nogood`, this handler does not wrap `api.propose_update` or `api.export_network` in `try/except`; exceptions surface as tracebacks.
- `propose-update-emits-cost-summary-to-stderr` — On the non-empty-proposals path, `format_cost_summary()` is printed to stderr so stdout stays clean for the proposal listing and file path.
