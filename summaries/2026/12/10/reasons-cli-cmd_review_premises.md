---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Function: cmd_review_premises in reasons/cli.py

## Explanation of `cmd_review_premises`

### 1. Purpose

`cmd_review_premises` is the CLI handler for the `reasons review-premises` subcommand. It asks an LLM (default `claude`) to review the **premises** of a belief network — nodes with no justifications — against their source material, checking two orthogonal properties:

- **`accurate`** — does the premise text match what the source actually says?
- **`well_scoped`** — is the claim narrowly enough stated (i.e., not over-generalized)?

It formats findings to the terminal, optionally writes a JSON report (incrementally during batched LLM calls and once at the end), and can auto-retract premises judged inaccurate via `--auto-retract`. It exists so a network curator can audit the root assumptions of a belief graph and prune factually bad ones, rather than only reviewing derived beliefs (`review-beliefs`) or justifications (`review-justifications`).

### 2. Contract

**Preconditions**
- The backend must be SQLite. `_require_sqlite` exits with `sys.exit(1)` if `--pg` or `REASONS_PG_CONNINFO` is set. There is no PgApi implementation for `review_premises`.
- `args` must carry: `no_report`, `report_dir`, `timeout`, `dry_run`, `ids` (list, possibly empty), `sample`, `db`, `auto_retract`. `model` and `parallel` are read via `getattr` with defaults.
- The LLM is expected to return one review dict per premise with at least `id`, and optionally `accurate`, `well_scoped`, `error_type`, `comment`.

**Postconditions**
- Findings for flagged premises are printed; a summary line and counts are printed.
- If reporting is enabled and any reviews came back, a `"complete"` JSON report is written to `reviews/review-premises-<ts>.json` (colons stripped from the timestamp).
- In `--auto-retract` mode (and not `--dry-run`), every premise in the `inaccurate` list is retracted.
- The LLM cost summary is printed to stderr if any cost was tracked.

**Invariants**
- `accurate` and `well_scoped` **default to `True`** via `r.get(..., True)`. A malformed LLM response missing those keys is treated as a pass. This is a soft invariant the type system cannot enforce — the dicts are untyped.
- The `inaccurate` and `overgeneralized` classifications in the terminal output are recomputed with the *same* predicates used in `_build_report` for the JSON summary, so they can never disagree.

### 3. Parameters

`args` is the `argparse.Namespace` for the `review-premises` parser (see `main()`):

| Attribute | Meaning | Edge cases |
|---|---|---|
| `ids` | Positional list of premise IDs to review (`nargs="*"`) | Empty list → passed as `None` (`args.ids or None`), meaning "all IN premises with resolvable sources" |
| `model` | LLM selector string, default `"claude"`; prefixes like `ollama:`, `api:`, `vertex:` are handled downstream | Read via `getattr(..., None) or "claude"` so a missing/empty attr falls back |
| `timeout` | LLM timeout seconds (parser default 600) | Forwarded unchanged |
| `sample` | Optional int — randomly sample N premises | `None` means no sampling; passed straight to api |
| `dry_run` | Report findings without retraction | Also suppresses `auto_retract` |
| `auto_retract` | Retract inaccurate premises after review | Ignored if `dry_run` is set |
| `visible_to` | Comma-separated access tags, parsed by `_parse_visible_to` | `None` if unset |
| `report_dir` | Output directory (default `reviews`) | Created recursively |
| `no_report` | Skip JSON report writing entirely | Also disables the `on_batch` partial writer |
| `parallel` | Concurrent LLM workers | `getattr(..., 0)`; 0 = sequential |
| `db` | SQLite DB path | Validated by `_require_sqlite` |

### 4. Return Value

Returns `None`. As a CLI command handler it reports through stdout/stderr and process exit. The caller (`commands[args.command](args)` in `main`) does nothing with a return value.

The command "returns" information through:
- stdout: per-premise flags/comments, the summary line, report path, `RETRACTED ...` lines
- stderr: cost summary, retraction errors
- exit code: `0` on normal completion, `1` if `_require_sqlite` fails; a raised exception from `api.review_premises` propagates and would produce a traceback/exit 1 unless caught by an outer wrapper
- side channel: the JSON report file, if enabled

### 5. Algorithm

1. **Guard backend.** `_require_sqlite(args, "review-premises")` — exits if Postgres is configured.
2. **Reset cost meter.** Import `reset_cost_tracker`, `format_cost_summary`; call `reset_cost_tracker()` so the cost printed at the end reflects only this invocation.
3. **Set up reporting.** Compute `ts`, decide `write_report`, and if enabled `mkdir -p` the report dir and build `report_path = <dir>/review-premises-<ts>.json`.
4. **Define `_build_report(results, status, total_premises=None, skipped=0)`.** Counts:
   - `inaccurate = sum(not r.get("accurate", True))` — only explicitly-false counts.
   - `overgeneralized = sum(r.get("accurate", True) and not r.get("well_scoped", True))` — accurately-stated but badly-scoped.
   Returns the full report dict (timestamp, status, model, timeout, dry_run, filters, reviewed, total_premises, skipped_no_source, summary, results).
5. **Define `_write_report`.** Writes `json.dumps(..., indent=2)` if `report_path` is set.
6. **Build `on_batch`.** A callback that writes a `"partial"` report after each LLM batch; only supplied when reporting is enabled. This is important because a long LLM run that crashes mid-way still leaves actionable findings on disk.
7. **Call the API** — `api.review_premises(belief_ids=args.ids or None, model, timeout, sample, visible_to, dry_run, on_batch, parallel, db_path)`. Expects a dict with `results`, `reviewed`, `total_premises`, `skipped_no_source`, `inaccurate`, `overgeneralized`. Premises with no resolvable source are filtered inside the API and counted in `skipped_no_source`.
8. **Empty result path.** If `reviews` is empty: print a clarifying message, print cost to stderr, return. Note **no report is written** here — no batch ever fired and the complete-report block is skipped.
9. **Partition results.** Build `inaccurate` and `overgeneralized` lists with the same predicates as `_build_report`.
10. **Print findings.** For each review, build a `flags` list: `INACCURATE(<error_type>)` when inaccurate (`error_type` defaults to `"inaccurate"`), `OVERGENERALIZED` when not well-scoped. Only flagged premises are printed, along with their `comment` if present.
11. **Print summary line and counts** using `result['reviewed']`, `result['total_premises']`, `result['skipped_no_source']`, `result['inaccurate']`, `result['overgeneralized']`.
12. **Write the complete report** (overwriting any partial) with `status="complete"` and the real `total_premises`/`skipped` values, and print its path.
13. **Auto-retract** (only if `args.auto_retract and not args.dry_run and inaccurate`): loop over `inaccurate`, call `api.retract_node(r["id"], reason="review-premises: <error_type>: <comment>", db_path=args.db)`, print `RETRACTED <id>`. Exceptions per-node are caught and printed to stderr as `ERROR retracting <id>: ...`, so one failure does not abort the batch.
14. **Print cost summary** to stderr if non-empty.

### 6. Side Effects

- **Filesystem**: creates `report_dir` recursively; writes the report file up to N+1 times (once per batch as "partial", once as "complete").
- **LLM / network**: `api.review_premises` dispatches one or more model calls (possibly concurrently when `--parallel > 0`) and may read source files to build prompts.
- **Database mutation**: `api.retract_node` cascades truth-value changes in the SQLite DB when `--auto-retract` is used.
- **Process-global state**: `reset_cost_tracker()` zeroes the module-level cost tracker in `reasons.llm`; the final `format_cost_summary()` reads it. This makes the function non-reentrant w.r.t. cost accounting if called concurrently, though CLI usage is single-threaded.
- **stdout/stderr** output as described.

### 7. Error Handling

- `_require_sqlite` prints an error and calls `sys.exit(1)` for Postgres.
- **No try/except around `api.review_premises`** — an exception from the API call (bad DB, model invocation failure, etc.) propagates and the CLI dies. The partial report (`on_batch`) is the mitigation: it preserves whatever findings completed before the crash.
- Retraction errors are **swallowed per-node** and logged to stderr; the loop continues. This is deliberate — one bad retraction shouldn't block retracting the rest.
- Missing `accurate`/`well_scoped` keys are silently treated as `True` (see invariant above) — a failure mode to be aware of when reading reports.
- `getattr(args, "model", None)` and `getattr(args, "parallel", 0)` tolerate missing attributes, likely for legacy/test call sites.

### 8. Usage Patterns

```bash
reasons review-premises                       # review all IN premises that have resolvable sources
reasons review-premises premise-a premise-b   # review specific premises
reasons review-premises --sample 20           # random sample of 20
reasons review-premises --dry-run             # report only, no retraction
reasons review-premises --auto-retract        # retract inaccurate premises
reasons review-premises --parallel 4 -m ollama:llama3
reasons review-premises --no-report           # skip JSON report (also disables partial writes)
```

Typical follow-up: feed the JSON report into `reasons repair-premises --review-file reviews/review-premises-*.json`, which can rewrite premises from source or retract them with more context. Callers must not assume the report exists when there were zero reviews, or when `--no-report` is used.

### 9. Dependencies

- `reasons.api.review_premises` — the actual review engine; determines which premises have resolvable sources (hence the `skipped_no_source` count).
- `reasons.api.retract_node` — retraction + cascade.
- `reasons.llm.reset_cost_tracker` / `format_cost_summary` — per-invocation cost accounting.
- `_require_sqlite`, `_parse_visible_to` — helpers in the same `cli.py`.
- stdlib: `json`, `datetime.datetime`, `pathlib.Path`, `sys`.

The parser wiring lives under the `# review-premises` section of `main()`; the CLI map entry is `"review-premises": cmd_review_premises`. Note the sibling `cmd_repair_premises` consumes the `review-premises` JSON report as its input contract.

### 10. Assumptions Not Enforced by Types

- `result` from `api.review_premises` has keys `results`, `reviewed`, `total_premises`, `skipped_no_source`, `inaccurate`, `overgeneralized`. These are keyed dict accesses; a missing key raises `KeyError` at the summary/report step.
- Each review dict is really a dict (not a dataclass) with optional fields, so typos like `well_scope` would silently be treated as "well scoped = True."
- `args.ids` is a list, not a comma-separated string; `args.ids or None` relies on the parser's `nargs="*"` giving `[]`.
- `_build_report`'s `total_premises` is `None` in "partial" writes; consumers of the report must handle `null`.
- The timestamp string is filesystem-safe only because `:` is stripped; it is still a naive local time, not UTC.

## Topics to Explore

- [function] `reasons/api.py:review_premises` — Where the "no source" filtering, batching, `on_batch` invocation, and parallel workers actually live; defines the dict shape `cmd_review_premises` relies on.
- [function] `reasons/api.py:retract_node` — Semantics of retraction and cascade that `--auto-retract` triggers.
- [file] `reasons/llm.py` — Cost tracking and model dispatch (`invoke_model`); explains `reset_cost_tracker`/`format_cost_summary`.
- [function] `reasons/cli.py:cmd_repair_premises` — Consumes the JSON report produced here and can rewrite premises from source; the natural downstream step.
- [file] `tests/test_review_premises.py` — Pins the exact output format, flag strings, and report schema expected by users and downstream commands.

## Beliefs

- `review-premises-is-sqlite-only` — `cmd_review_premises` calls `_require_sqlite` and exits with code 1 if PostgreSQL is configured; it has no PgApi path.
- `cost-tracker-reset-per-command` — `cmd_review_premises` calls `reset_cost_tracker()` at entry so the printed cost reflects only this invocation.
- `partial-report-written-on-batch` — When reporting is enabled, `on_batch` writes a `"partial"` JSON report after each LLM batch, and the final write replaces it with `"complete"`.
- `missing-review-fields-default-to-pass` — `accurate` and `well_scoped` are read with `.get(..., True)`, so a review dict missing those keys is treated as accurate and well-scoped.
- `auto-retract-is-dry-run-gated` — Auto-retraction runs only when `args.auto_retract` is set and `args.dry_run` is false; individual `retract_node` failures are logged to stderr and do not abort the loop.
- `complete-report-skipped-when-no-reviews` — When `result["results"]` is empty, the function returns before the complete-report block, so no final report file is written even if reporting is enabled.
