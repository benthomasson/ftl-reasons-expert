---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Function: cmd_repair_premises in reasons/cli.py

# `cmd_repair_premises`

## 1. Purpose

`cmd_repair_premises` is the CLI handler for the `reasons repair-premises` subcommand — the **remediation half** of a two-step pipeline. `reasons review-premises` uses an LLM to flag premises that don't match their source material; this command takes those flagged premises and asks an LLM to fix each one, either by **rewriting** the premise text to match the source or by **retracting** it outright (which cascades through the truth-maintenance system).

Consistent with the module docstring ("Thin wrappers around `reasons.api`"), this function contains no repair logic. It does four things: marshals CLI arguments, sets up a checkpointed JSON report, formats the API's result dict for the terminal, and prints LLM cost. Everything substantive happens in `api.repair_premises`.

## 2. Contract

**Preconditions**
- Must be running against the **SQLite backend**. `_require_sqlite(args, "repair-premises")` calls `sys.exit(1)` if `--pg` or `REASONS_PG_CONNINFO` is set — there is no PostgreSQL implementation.
- `args` must be a Namespace shaped by the `repair-premises` subparser: `ids`, `review_file`, `model`, `timeout`, `dry_run`, `parallel`, `report_dir`, `no_report`, `db`, plus the global `pg`.
- At least one of `--review-file` or positional `ids` must be non-empty, otherwise it prints a usage error and returns.

**Postconditions**
- Unless `--dry-run`, the database may be mutated: premise texts rewritten, premises retracted (with dependent cascades) — all via the API layer.
- A JSON report exists at `<report_dir>/repair-premises-<timestamp>.json` (default `reviews/`), unless `--no-report` or the early-return paths are hit.
- stdout holds the human-readable results; stderr holds the LLM cost summary (if any LLM was invoked).

**Invariants**
- `reset_cost_tracker()` is called *before* any LLM work, so the printed cost summary reflects **only this invocation's** token/cost usage — a global-state reset in `reasons.llm`.
- The timestamp `ts` is computed once and is used in both the report's content and its filename (colons stripped for filesystem portability).
- Return value is always `None`; the function communicates exclusively via stdout/stderr/files.

## 3. Parameters

| Input | Source | Type / Default | Notes |
|---|---|---|---|
| `args` | single parameter | argparse `Namespace` | Duck-typed — nothing validates the shape |
| `args.model` | `-m/--model` | `None` → `"claude"` | Read defensively via `getattr` |
| `args.ids` | positional, `nargs="*"` | list → normalized to `belief_ids = args.ids or None` | An **empty list becomes `None`**, so "passed nothing" is indistinguishable from "not passed" |
| `args.review_file` | `--review-file` | `None` | Path to a JSON report previously written by `cmd_review_premises` |
| `args.timeout` | `--timeout` | `int`, default 600 | Passed straight to the API (per-LLM-call timeout) |
| `args.dry_run` | `--dry-run` | `bool`, default `False` | Compute repairs without applying them |
| `args.parallel` | `--parallel` | `int`, default `0` (sequential) | Read defensively via `getattr` |
| `args.report_dir` / `args.no_report` | flags | `"reviews"` / `False` | Control report writing |
| `args.db` | global `--db` | path | Passed as `db_path` |

**Edge cases**
- Both `--review-file` and `ids` given: not rejected here; precedence semantics live in the API.
- `ids` without `--review-file`: per the argparse help text, the API *re-reviews* those premises to find inaccuracies before repairing.
- Neither given: usage error printed to stderr, **`return` (exit code 0)** — see Error Handling for why this is inconsistent.

## 4. Return Value

The function implicitly returns `None` on every path; the dispatch table in `main()` ignores the return. Callers must treat stdout/stderr/files as the only output channels. Two abnormal terminations are possible:

1. `sys.exit(1)` from `_require_sqlite` (PostgreSQL backend configured).
2. An **uncaught exception** propagating out of `api.repair_premises` — there is no try/except here, and `main()`'s dispatch has none either, so an API failure produces a traceback and a non-zero exit.

## 5. Algorithm

1. **Backend guard** — `_require_sqlite` exits 1 if PG is configured. This runs *first*, before any imports or state changes (fail fast).
2. **Lazy imports + cost reset** — `json`, `datetime`, and `reasons.llm` helpers are imported locally (the `.llm` import matters for CLI startup latency), then `reset_cost_tracker()` zeroes the global LLM cost accumulator.
3. **Setup** — resolve `model` (default `"claude"`), capture `ts` once, compute `report_path` and `mkdir(parents=True, exist_ok=True)` the report directory (created eagerly, even if nothing is later written).
4. **Input validation** — read `review_file` and `belief_ids`; if both are falsy, print an error and `return`. Note this path skips report writing *and* the cost summary.
5. **Report plumbing** — define the `_write_report(results, status)` closure capturing `report_path`, `ts`, `model`, `dry_run`. Build `on_result`, a checkpoint callback `(lambda results: _write_report(results, "partial"))` — but only if reporting is enabled; otherwise `None`. This is passed to the API so partial results are flushed to disk as they complete, giving crash resilience for long LLM runs.
6. **Delegate** — call `api.repair_premises(...)` with all ten keyword arguments. This is where the review file is parsed (or premises re-reviewed), the LLM is invoked per premise, and rewrites/retractions are applied.
7. **Empty-result short-circuit** — if `result["results"]` is empty, print `"No inaccurate premises to repair."` plus cost summary and return. The `"complete"` report is **never written** on this path, so a stale `"partial"` file (if `on_result` ever fired) may remain on disk.
8. **Per-premise formatting** — for each repair: map `action` to a label (`rewrite` → `REWRITE`, `retract` → `RETRACT`, anything else → `ERROR`), print the ID, the `rationale` if present, and for rewrites the first 100 characters of `corrected_text` (with `"..."` appended when truncated).
9. **Summary lines** — `Repaired N of M inaccurate premises` plus rewritten/retracted/failed counts, read via direct dict indexing from the API result.
10. **Final report** — write the full results with `status: "complete"` (overwriting the last `"partial"` write in place) and print the path.
11. **Cost** — `format_cost_summary()` result, if truthy, printed to stderr.

## 6. Side Effects

- **Database mutations** (via the API, suppressed by `--dry-run`): premise text rewrites and retractions; retractions trigger TMS cascades that can flip dependent beliefs to OUT.
- **Filesystem**: report directory creation; report file written repeatedly (partial checkpoints, then the final complete write). `Path.write_text` is **not atomic** — a crash mid-write can leave truncated JSON.
- **Process/global state**: `reset_cost_tracker()` mutates global state in `reasons.llm`; the API spawns LLM subprocesses (e.g., the `claude` CLI, `ollama:`, `api:`, `vertex:` prefixed models).
- **stdout/stderr**: interleaved writes; note the deliberate convention in this codebase that cost summaries go to **stderr** so stdout stays parseable.

## 7. Error Handling

- **PostgreSQL backend**: hard `sys.exit(1)` with a message — the only explicit non-zero exit.
- **Missing inputs**: message to stderr then `return` — **exit code 0**. This is inconsistent with sibling commands `cmd_repair` and `cmd_repair_smuggled`, which use `sys.exit(1)` for the identical condition. Likely a bug worth fixing if you care about scripting against exit codes.
- **Per-premise failures**: handled as *data*, not exceptions — an unexpected `action` prints as `[ERROR]`, and failures are tallied in `result['failed']`.
- **API exceptions**: not caught at all; they propagate as tracebacks.
- **Contract drift**: `result['total_inaccurate']`, `result['rewritten']`, etc. use direct `[]` indexing (no `.get()`), so a shape change in `api.repair_premises` raises `KeyError` here.

## 8. Usage Patterns

The intended pipeline:

```bash
# Step 1: flag inaccurate premises, writes reviews/review-premises-<ts>.json
reasons review-premises

# Step 2: repair them from that report
reasons repair-premises --review-file reviews/review-premises-<ts>.json

# Preview without applying
reasons repair-premises --review-file reviews/review-premises-<ts>.json --dry-run
```

Or targeted, skipping the saved report (the API re-reviews on the fly):

```bash
reasons repair-premises some-premise-id another-id --parallel 4
```

The only production caller is the `commands` dispatch dict in `main()`. Tests (`tests/test_cli.py`) typically call it directly with a hand-built `Namespace` — which is why the `getattr(...)` defensive reads exist for `model`, `review_file`, and `parallel`.

## 9. Dependencies

- **`reasons.api.repair_premises`** — the entire implementation: review-file parsing, LLM orchestration, rewrite/retract application, `on_result` checkpointing semantics.
- **`reasons.llm`** — `reset_cost_tracker`, `format_cost_summary` (lazy import; also transitively the model-invocation machinery the API uses).
- **`_require_sqlite`** (same module) — backend guard shared across SQLite-only commands.
- **stdlib**: `json` (redundantly re-imported locally; module-level import already exists), `datetime`, `pathlib.Path`, `sys`.

## Assumptions Not Enforced by the Type System

1. `args` has the exact attribute set the subparser defines — pure duck typing.
2. `api.repair_premises` returns a dict with `results`, `total_inaccurate`, `rewritten`, `retracted`, `failed`; each result has `id` and `action`, optionally `rationale` and `corrected_text`.
3. `corrected_text` is a string (sliced with `[:100]`) and `len()`-able.
4. `format_cost_summary()` returns a falsy value (presumably `None`) when no cost was accrued.
5. The `--review-file` JSON format matches what `cmd_review_premises` writes — nothing on this side validates it.
6. The semantics of `on_result`'s `results` argument (per-item vs. cumulative batch) are defined by the API; the partial report's content depends entirely on what the API passes.

---

## Topics to Explore

- [function] `reasons/api.py:repair_premises` — The actual implementation this wraps: how the review file is parsed, how rewrite-vs-retract is decided, and how/when `on_result` checkpoints fire (per-item vs. per-batch).
- [function] `reasons/cli.py:cmd_review_premises` — The upstream command whose JSON report this command consumes; compare its report schema (it includes `filters`, `timeout`, and summary counts, which the repair report omits).
- [file] `reasons/llm.py` — The cost-tracking global (`reset_cost_tracker`/`format_cost_summary`) and the model-invocation layer with `ollama:`/`api:`/`vertex:` prefixes.
- [file] `tests/test_repair_premises.py` — The behavioral contract for repair semantics; the authoritative answer to what `api.repair_premises` guarantees.
- [general] `exit-code-consistency` — Why this command returns 0 on a usage error while `cmd_repair`/`cmd_repair_smuggled` exit 1; worth checking whether any scripts depend on exit codes here.

## Beliefs

- `repair-premises-requires-sqlite-backend` — `cmd_repair_premises` exits with code 1 when `--pg` or `REASONS_PG_CONNINFO` is set, because no PostgreSQL implementation exists for this command.
- `repair-premises-usage-error-exits-zero` — When neither `--review-file` nor premise IDs are provided, the command prints an error to stderr and returns with exit code 0, unlike `cmd_repair` which exits 1 for the same condition.
- `on-result-enables-crash-recovery` — When reporting is enabled, the `on_result` callback writes `status: "partial"` checkpoints so an interrupted run leaves recoverable results on disk; the final write uses `status: "complete"` and overwrites them.
- `repair-premises-resets-cost-tracker-first` — `reset_cost_tracker()` runs before any LLM invocation, so the stderr cost summary reflects only this command's own LLM usage.
- `repair-premises-skips-complete-report-when-empty` — When the API returns no results, the command returns before writing the `"complete"` report, so a `"partial"` report file from `on_result` can be the last artifact on disk.
