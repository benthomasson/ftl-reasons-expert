---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Function: cmd_derive in reasons/cli.py

# `cmd_derive`

## Purpose

`cmd_derive` is the CLI dispatcher for the `reasons derive` command. It reads a belief network, asks an LLM to propose new derived beliefs from it, and either writes those proposals to a reviewable file or immediately applies them to the database. It also supports an `--exhaust` mode that repeats the LLM round until either the network is saturated (a round produces zero proposals) or a maximum round count is hit. It wraps each invocation in a JSON audit report and a cost-accounting summary.

It exists as a separate function from `_derive_one_round` because the CLI must own the cross-cutting concerns (argument validation, prompt-file loading, one-time cluster model initialization, report lifecycle, cost tracker reset/format) while leaving the per-round mechanics to a helper that can be called repeatedly.

## Contract

Preconditions:
- `args` is an `argparse.Namespace` produced by the `derive` subparser in `main()`. Every attribute read (`args.prompt_file`, `args.cluster`, `args.intra_cluster`, `args.sample`, `args.embedding_model`, `args.no_report`, `args.report_dir`, `args.model`, `args.timeout`, `args.exhaust`, `args.max_rounds`, `args.domain`, `args.topic`, `args.min_depth`, `args.max_depth`, `args.premises`, `args.has_dependents`, `args.budget`, `args.n_clusters`, plus the attributes forwarded to `_derive_one_round` such as `args.seed`, `args.dry_run`, `args.auto`, `args.output`, `args.db`) must be present. A hand-built `Namespace` missing any of these will raise `AttributeError`.
- The process must not be using PostgreSQL (`--pg` / `REASONS_PG_CONNINFO`). This is enforced by `_require_sqlite`.
- If `--prompt-file` is given, the file must exist.
- `--cluster`/`--intra-cluster` and `--sample` are mutually exclusive; `--cluster` and `--intra-cluster` are mutually exclusive.

Postconditions:
- If `args.exhaust` is false: exactly one round is executed via `_derive_one_round`, which either writes a proposals file (`args.output`) or adds accepted proposals to the DB (if `args.auto`).
- If `args.exhaust` is true: rounds run until `_derive_one_round` returns 0 or `args.max_rounds` is reached; every successful round adds its results to `report_state["rounds"]`.
- Unless `--no-report` was passed, a JSON report is written to `report_dir / "derive-<ts>.json"` with `status: "complete"`.
- The final LLM cost summary (if `llm.py` tracked any) is printed to stderr.

Invariant: the cost tracker is reset at entry, so the printed summary reflects only work done inside this invocation.

## Parameters

- `args.prompt_file: str | None` — path to a custom prompt template; if absent, the built-in `DERIVE_PROMPT` is used by `_derive_one_round`. Missing file → `sys.exit(1)`.
- `args.cluster: bool` / `args.intra_cluster: bool` — select semantic-clustering-based sampling; `intra` additionally rotates a focus cluster per round in exhaust mode (handled inside `_derive_one_round`). Both build the same `ClusterCache` here.
- `args.sample: bool` — random sampling (vs. alphabetical truncation), mutually exclusive with clustering.
- `args.embedding_model: str | None` — defaults to `"all-MiniLM-L6-v2"` when constructing `ClusterCache`.
- `args.no_report: bool` — when true, `report_state` stays `None` and no report is written.
- `args.report_dir: str` — directory for the JSON report; created with `parents=True, exist_ok=True` (default `reviews/`).
- `args.model: str | None` — defaults to `"claude"` for the report dict and passed downstream for invocation.
- `args.timeout: int` — seconds, recorded in the report; forwarded to `invoke_model`.
- `args.exhaust: bool` — switch to multi-round mode; help text states it "implies `--auto`", which `_derive_one_round` honors via `if args.auto or args.exhaust`.
- `args.max_rounds: int` — hard cap on rounds in exhaust mode (default 10).
- Other filter attrs (`domain`, `topic`, `min_depth`, `max_depth`, `premises`, `has_dependents`, `budget`, `n_clusters`) — captured into `report_state["filters"]` and forwarded to `build_prompt` inside `_derive_one_round`.

Edge cases:
- When both `--cluster` and `--intra-cluster` are set, the process exits (the check is in this function before `ClusterCache` is built).
- When `--intra-cluster` alone is passed without `--cluster`, the code does *not* reject it; both branches trigger the same cluster-cache construction. `intra_cluster` is only meaningfully consumed in `build_prompt`/round rotation when clustering is active.
- Report filename uses second-resolution timestamp with colons stripped (`derive-YYYYMMDDTHHMMSS.json`); two invocations in the same directory within the same second would collide.

## Return Value

Returns `None`. Success/failure is signalled via process exit code (`sys.exit(1)` on validation or round failure) and via stdout/stderr. Callers should not inspect a return value.

## Algorithm

1. `_require_sqlite(args, "derive")` — refuses `--pg`.
2. Lazily import `datetime` and `llm` helpers.
3. `reset_cost_tracker()` — zero the LLM accounting for this run.
4. Load `prompt_template` if `--prompt-file` given (existence check → read text).
5. Validate filter combinations (`cluster/intra-cluster` vs `sample`, `cluster` vs `intra-cluster`) with `sys.exit(1)` on conflict.
6. If `cluster` or `intra_cluster`, import `ClusterCache`, print "Loading embedding model..." to stderr, and instantiate it. Only `ImportError` is caught (missing optional dependency); other init failures propagate.
7. Unless `--no-report`, build the `report_state` dict with `report_path`, `ts`, `model`, `timeout`, `exhaust`, a `filters` snapshot, and empty `rounds: []`.
8. If `args.exhaust`:
   - Loop `round_num` from 1 to `max_rounds`. Emit a round banner to stderr.
   - Call `_derive_one_round(args, round_num=..., report_state=..., cluster_cache=..., prompt_template=...)`.
   - If result `< 0`: an error occurred; print stop message; `sys.exit(1)`.
   - If result `== 0`: saturation; print "saturated after N rounds, total added X"; `break`.
   - Otherwise accumulate `total_added`.
   - The `for/else` clause runs *only* if the loop finished without `break`, meaning `max_rounds` was reached before saturation; prints the hit-max message.
9. Else: call `_derive_one_round` once (no `round_num`); `< 0` → `sys.exit(1)`.
10. If `report_state`: write report with status `"complete"`, print path to stdout.
11. `format_cost_summary()`; print to stderr if non-empty.

## Side Effects

- Filesystem: creates `report_dir`; writes the JSON report (also rewritten with `status: "partial"` inside `_derive_one_round` after each round); may write a proposals Markdown file (`args.output`) via `_derive_one_round` when not in auto/exhaust mode.
- Database: in `--auto` or `--exhaust` mode, `_derive_one_round` calls `api.apply_proposals` to insert derived beliefs. In `--dry-run`, nothing is added.
- External process: `_derive_one_round` invokes the LLM subprocess via `llm.invoke_model`; no shell is spawned here directly.
- Global state: `reset_cost_tracker()` and `format_cost_summary()` operate on module-level accounting in `reasons/llm.py`. If `_derive_one_round` raises an uncaught exception or `sys.exit(1)` fires, `format_cost_summary()` never runs — but the tracker global retains its accumulated state until the next reset.
- Stdout/stderr: progress messages to stderr; the report path and (in non-auto mode) the proposals file path to stdout (`_derive_one_round` prints file path); "Added"/"SKIP"/"FAIL" lines to stdout/stderr.

## Error Handling

- `_require_sqlite` → `sys.exit(1)` if `--pg` or `REASONS_PG_CONNINFO`.
- Missing `--prompt-file` → `sys.exit(1)` with message.
- Filter combination conflicts → `sys.exit(1)`.
- `ImportError` from `from .cluster import ClusterCache` (missing sentence-transformers) → printed, `sys.exit(1)`. Other exceptions (e.g., model download failure inside `ClusterCache.__init__`) propagate uncaught.
- `_derive_one_round` returns `-1` to signal errors it caught internally (network load failure, missing LLM CLI, subprocess timeout, generic model exception). `cmd_derive` translates that into `sys.exit(1)` and skips final report write and cost summary.
- Exceptions raised inside `_derive_one_round` *outside* its own try blocks (e.g., from `build_prompt`, `apply_proposals`, `write_proposals_file`) are not caught anywhere in `cmd_derive` — they surface as uncaught tracebacks.

## Usage Patterns

Called as `reasons derive [options]` from `main()` through the `"derive"` entry of the command dispatch table, after `argparse` has fully populated `args` from the `derive` subparser. Not designed to be called programmatically with a partial namespace — it assumes exhaustive argparse attributes. Callers rely on process exit code to detect failure, on stderr for progress, and on the generated JSON report for structured post-hoc analysis. Running again after `--exhaust` saturated is safe (produces zero new proposals); running concurrently in the same `--report-dir` is risky for filename collisions.

## Dependencies

Internal:
- `reasons.api` (imported at module level; `_derive_one_round` calls `api.export_network`).
- `reasons.llm` (`reset_cost_tracker`, `format_cost_summary`; `invoke_model` via `_derive_one_round`).
- `reasons.cluster.ClusterCache` (only when clustering).
- `reasons.derive` (`build_prompt`, `parse_proposals`, `validate_proposals`, `apply_proposals`, `write_proposals_file` — all imported inside `_derive_one_round`).
- `_require_sqlite` and `_derive_one_round`/`_write_derive_report` helpers in this module.

External:
- Python stdlib `datetime`, `pathlib.Path`, `sys`, `argparse`.
- LLM CLI binaries (`claude`, `ollama:`, `api:`, `vertex:` prefixes routed by `reasons.llm`).
- `sentence-transformers` (transitively, via `ClusterCache`).

## Assumptions Not Enforced by the Type System

- `args.intra_cluster` without `args.cluster` is accepted; whether it has any effect depends entirely on `build_prompt`/round-rotation logic downstream.
- `args.exhaust` is documented to imply `--auto` but is not set to `True` on the namespace; the implication is resolved in `_derive_one_round`'s `if args.auto or args.exhaust` branch.
- Report filename uniqueness relies on second-resolution wall clock and working directory; nothing prevents overwriting a previous run's report.
- The cost tracker is a module-level global in `reasons/llm.py`; concurrent calls to `cmd_derive` in the same interpreter would share/reset it.
- `_derive_one_round` is expected to append an `"added"` key to each round dict because `_write_derive_report` does `sum(r["added"] for r in report_state["rounds"])` with no `.get`.

## Topics to Explore

- [function] `reasons/cli.py:_derive_one_round` — The per-round engine that `exhaust` repeatedly invokes; contains the actual prompt-building, LLM invocation, and proposal application pipeline.
- [file] `reasons/derive.py` — `build_prompt`, `parse_proposals`, `validate_proposals`, `apply_proposals`, and `write_proposals_file`; determines exactly what the LLM sees and how its output is interpreted.
- [file] `reasons/cluster.py` — `ClusterCache` construction, embedding-model usage, and inter/intra-cluster sampling semantics.
- [file] `reasons/llm.py` — `reset_cost_tracker`, `format_cost_summary`, and `invoke_model`; explains how cost accounting and model dispatch work.
- [general] `exhaust-saturation-rotation` — The interaction between `--exhaust` and `--intra-cluster`: how round numbers rotate the focus cluster via `round_num`/`intra_cluster` passed to `build_prompt`.

## Beliefs

- `cmd_derive-requires-sqlite` — `cmd_derive` calls `_require_sqlite(args, "derive")` first, so any `--pg` / `REASONS_PG_CONNINFO` invocation exits with status 1 before doing any work.
- `exhaust-mode-implies-auto-apply` — `args.exhaust` does not set `args.auto`; instead `_derive_one_round` applies proposals when `args.auto or args.exhaust` is true.
- `cmd_derive-writes-report-per-round` — `_derive_one_round` re-writes the JSON report with `status: "partial"` after each round, and `cmd_derive` writes the final `status: "complete"` report at the end unless `--no-report` is set.
- `max-rounds-message-is-a-for-else-branch` — The "hit max rounds" message in exhaust mode is emitted by a `for/else` clause that only runs when the loop never broke on saturation.
- `cost-tracker-is-module-global` — `reset_cost_tracker` and `format_cost_summary` operate on module-level state in `reasons/llm.py`; an uncaught error that bypasses `format_cost_summary` leaves the accumulated totals in place.
