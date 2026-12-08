---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Function: cmd_review_beliefs in reasons/cli.py

# `cmd_review_beliefs`

## Purpose

CLI handler for `reasons review-beliefs`. It drives an LLM-based review of **derived** beliefs (not premises) along three dimensions:

- **valid** — does the belief follow from its antecedents?
- **sufficient** — are the antecedents enough to support the claim?
- **necessary** — is each antecedent actually used, or is some spurious?

The function is a thin orchestrator: it prepares filters, wires up a streaming JSON report writer, delegates the actual batch review to `api.review_beliefs(...)`, presents findings to the terminal, optionally writes a markdown report, and—when requested—mutates the belief network by retracting or defeating the invalid beliefs it found.

## Contract

**Preconditions:**
- `args` is an `argparse.Namespace` produced by the `review-beliefs` subparser (the parser is in the same file). It must have: `ids` (list[str]), `model`, `timeout`, `min_depth`, `depends_on`, `namespace`, `sample`, `dry_run`, `auto_retract`, `auto_defeat`, `output`, `visible_to`, `report_dir`, `no_report`, `include_out`, `db`.
- Must be running against SQLite — `_require_sqlite` exits with code 1 if `--pg` / `REASONS_PG_CONNINFO` is set.
- The database must exist and be initialized, since `api.review_beliefs` and `api.export_network` hit it.

**Postconditions:**
- Terminal summary + per-belief flags printed to stdout; cost summary printed to stderr.
- If `no_report` is not set, a JSON report exists under `{report_dir}/review-beliefs-<ts>.json`. It is written twice at most: once at "partial" status (during batches) and once at "complete" status (after the whole review). The partial writes become stale the moment "complete" is written.
- If `args.output` is set, a markdown findings file is written.
- If `args.auto_retract` and `args.dry_run` false and there are invalid beliefs, those are either retracted or, if already OUT, have `retract_reason` metadata set.
- If `args.auto_defeat` and `args.dry_run` false and there are invalid beliefs, each gets a defeater attached — a scope defeater if the LLM produced `scope_findings`, else a bare defeater.
- Cost tracker is reset at start; summary printed at end.

**Invariants assumed, not enforced:**
- `api.review_beliefs` returns a dict with keys `results`, `reviewed`, `total_derived`, `invalid`, `insufficient`, `unnecessary`.
- Each result dict has `id` and optionally `valid`, `sufficient`, `necessary`, `comment`, `unnecessary_antecedents` (list of str), `scope_findings` (list), `missing_property` (str), `defeat_reason_type` (str). Missing flags default to `True`.
- `api.export_network(db_path=...)` returns `{"nodes": {<id>: {"truth_value": ...}}, ...}`.
- The assumptions about the *shape* of `scope_findings` used by `defeat_with_scope` are not validated here — the code only checks truthiness.
- Invalid beliefs found by the review are presumed to still have a justification at index `0`; the auto-defeat path hardcodes `0` as the justification index.
- The three CLI-computed counts (`invalid`, etc. from `reviews`) are assumed to agree with the API's own counts (`result["invalid"]`, etc.) when printed. They are computed independently and could disagree if the API applies extra filtering.

## Parameters

`args` fields consumed:

| Field | Meaning | Edge case |
|---|---|---|
| `ids` | Explicit belief IDs to review | `[]` → treated as `None` (review all derived) via `args.ids or None` |
| `model` | LLM model name | `None` → default `"claude"` |
| `timeout` | Per-call timeout | Passed straight to API |
| `min_depth`, `depends_on`, `namespace` | Filters | Passed through |
| `sample` | `int\|None` sampling size | Passed through; not converted |
| `visible_to` | Comma-separated tag string | Parsed with `_parse_visible_to(args)` |
| `dry_run` | Suppresses retract/defeat side effects | Only guards `auto_retract` / `auto_defeat`, **not** the review itself |
| `auto_retract` | Retract invalid beliefs | Ignored if `dry_run` |
| `auto_defeat` | Attach defeaters to invalid beliefs | Ignored if `dry_run`; can run *after* `auto_retract` on the same belief |
| `include_out` | Include OUT beliefs in review | Passed through |
| `output` | Markdown findings file path | `None` → no markdown |
| `report_dir` | Directory for JSON report | Created with `parents=True, exist_ok=True` |
| `no_report` | Suppress JSON report entirely | If `True`, `report_path=None`, `on_batch=None` |
| `db` | SQLite path | Written into API call |

Note: `min_depth` filter is CLI-only filtering before the LLM is called; the *review* itself is LLM-driven by `api.review_beliefs`.

## Return Value

Returns `None` in all paths. It is a terminal-facing function. Success is signaled by exit code 0 (implicitly) and terminal output. Errors are printed to stderr; some are swallowed (per-belief retract/defeat failures), others propagate as exceptions from `api.review_beliefs` (uncaught).

## Algorithm

1. **Guard on backend.** `_require_sqlite` — `sys.exit(1)` if PG configured.
2. **Reset cost tracker.** `reset_cost_tracker()` — LLM cost tracking starts fresh for this invocation.
3. **Resolve model and timestamp.** `model = args.model or "claude"`. `ts = datetime.now().isoformat(timespec="seconds")` — e.g. `"2025-01-15T14:23:11"`.
4. **Prepare report path.** If reports enabled, ensure `report_dir` exists and build `report_dir/f"review-beliefs-{ts.replace(':', '')}.json"` (colons stripped for Windows-safe filenames).
5. **Define `_build_report(results, status)`.** Closure capturing `ts`, `model`, `args`. Counts `invalid/sufficient/unnecessary` from the *results list itself* (missing flags counted as `True`), packages timestamp, model, `args.timeout`, `args.dry_run`, filters block, `reviewed=len(results)`, `total_derived=None`, summary counts, and the full `results`. The `total_derived` slot is deliberately `None` for partial writes because `result["total_derived"]` is only known after the review finishes.
6. **Define `_write_report(results, status)`.** Writes JSON to `report_path` iff report is enabled.
7. **Wire `on_batch`.** If reports are enabled, `on_batch = lambda results: _write_report(results, "partial")` — the API calls this per batch, so a crash mid-review still leaves a partial report. Passed to the API as `on_batch=on_batch`. If reports are off, `on_batch=None`.
8. **Call `api.review_beliefs(...)`.** Passes all filters, converts `args.ids or None` (empty list → `None`), forwards `dry_run`, `on_batch`, `include_out`, `db_path=args.db`. Everything else (`min_depth`, `depends_on`, `namespace`, `sample`, `visible_to`) is passed through.
9. **No-op guard.** If `result["results"]` is empty, print `"No derived beliefs to review."` and return. **Note:** the on-batch partial report (if any) is not upgraded to complete in this branch — the file may remain in `"partial"` status or not exist.
10. **Partition.** Build `invalid`, `insufficient`, `unnecessary` lists locally using the same predicate (`not r.get(flag, True)`).
11. **Per-result printing.** For each review, collect flag strings:
    - `INVALID` if `valid` false.
    - `INSUFFICIENT` if `sufficient` false.
    - `UNNECESSARY` if `necessary` false; if `unnecessary_antecedents` is non-empty, append `(<id>, <id>, ...)` in parentheses.
    Only flagged results are printed; comment lines printed under each.
12. **Summary line.** `Reviewed <reviewed> of <total_derived> derived beliefs`, then counts of Invalid/Insufficient/Unnecessary — **taken from `result` fields**, not from the local lists. If the API's counts differ, the terminal shows the API's counts, while the JSON report's summary shows locally computed counts.
13. **Complete report.** If report enabled, build `_build_report(reviews, "complete")`, overwrite `total_derived` with `result["total_derived"]`, write. Print `Report: <path>`.
14. **Markdown output.** If `args.output` set, writes `# Belief Review Findings` header and one section per result (all results, not just flagged ones) with Valid/Sufficient/Necessary as `PASS`/`FAIL`, unnecessary antecedents, and comment.
15. **`--auto-retract`.** If not dry-run and there are invalid results:
    - For each invalid result: recompute whether the belief is already OUT by calling `api.export_network(db_path=args.db)` **per belief** (O(N) DB loads). If already OUT, set `retract_reason` metadata via `api.set_metadata`. Else call `api.retract_node`.
    - The reason string is `f"review-beliefs: {r.get('comment', 'invalid')}"`.
    - All exceptions caught, printed to stderr — the loop continues.
16. **`--auto-defeat`.** Independent of `auto_retract`; if both are set, retraction runs first, and defeaters may still be attached to a belief that `retract_node` already made OUT. For each invalid result:
    - `scope_findings = r.get("scope_findings", [])`
    - `missing_property = r.get("missing_property", r.get("comment", "invalid"))`
    - `reason_type = r.get("defeat_reason_type", "")`
    - If `scope_findings` non-empty, call `api.defeat_with_scope(r["id"], 0, scope_findings, missing_property, defeater_type="invalid-inference", defeat_reason_type=reason_type, ...)`. Print scope belief count.
    - Else call `api.defeat_justification(r["id"], 0, r.get("comment", "invalid"), defeater_type="invalid-inference", defeat_reason_type=reason_type, ...)`.
    - **Subtle shadowing:** inside this loop, `result = api.defeat_with_scope(...)` rebinds the outer `result` name. Safe for now because `result` is not used after this point, but fragile.
    - All exceptions caught, printed to stderr — the loop continues.
17. **Cost summary.** `format_cost_summary()` printed to stderr if non-empty.

## Side Effects

- **Reads/writes SQLite DB** via `api.review_beliefs`, `api.export_network`, `api.retract_node`, `api.set_metadata`, `api.defeat_with_scope`, `api.defeat_justification`.
- **LLM network calls** are made inside `api.review_beliefs` — potentially many, one per batch or per belief. This is the expensive part.
- **Filesystem writes:** JSON report (possibly multiple times), markdown findings file, `mkdir -p` on `report_dir`.
- **Global LLM cost tracker** is reset at entry and read at exit.
- **Truth-value mutations** on the network when `auto_retract` / `auto_defeat` fire (retract causes propagation/cascade through dependents; defeater attachment adds nodes to outlists).
- **Metadata mutation** (`retract_reason`) when a belief is already OUT.
- **No state preserves the "partial" report** if the algorithm fails hard after a batch — the partial JSON is left on disk as a partial record.

## Error Handling

- `_require_sqlite` exits with code 1 on PG misconfiguration (an intentional, hard error).
- `api.review_beliefs` — **not** wrapped; any exception (network failure, DB error, JSON parse error inside the LLM layer) propagates and skips the "complete" report write. A partial report may exist from `on_batch`.
- Per-belief retract loop: `except Exception` catches everything, prints `ERROR retracting <id>: <e>` to stderr, and continues. **Swallowed by design** — a single failure does not abort the retract pass.
- Per-belief defeat loop: identical pattern.
- The `export_network` call inside the retract loop is on the hot path — if it fails once, the belief's retract fails (`except Exception` catches), but the loop continues to the next belief and re-attempts the export. A repeated failure costs `len(invalid)` DB round-trips.
- Empty result set: prints a message but does **not** write a "complete" report. The user may see "No derived beliefs to review." and a stale or missing JSON file.

## Usage Patterns

Invocation goes through the `main`-dispatched command map (`commands["review-beliefs"]`). Typical flows:

- `reasons review-beliefs` — reviews all derived, prints, writes JSON.
- `reasons review-beliefs --dry-run` — same but the API is told not to act, and CLI guards retraction/defeat.
- `reasons review-beliefs --auto-defeat` — retract path off, defeat path on. Needs a model capable of emitting `scope_findings` / `defeat_reason_type`; without them, it emits a bare `defeat_justification` with the comment as the reason.
- `reasons review-beliefs -o findings.md --report-dir out/` — writes both markdown and JSON.
- `reasons review-beliefs id1 id2 --auto-retract` — targeted retraction of specific bad beliefs.
- `reasons review-beliefs --no-report` — no JSON side effects, terminal + markdown only.

Caller obligations: none beyond providing a valid namespace; the function is the CLI's outer boundary. Tests exercising this function (see `tests/test_cli.py`) will typically need to mock `api.review_beliefs`, `api.export_network`, `api.retract_node`, `api.set_metadata`, `api.defeat_with_scope`, `api.defeat_justification`, and `reset_cost_tracker` / `format_cost_summary`.

## Dependencies

- Stdlib: `json`, `datetime`, `sys` (imported at top of the file, used for `stderr`), `Path` (top-level import).
- `reasons.api` — the backend boundary; all DB and LLM orchestration goes through it.
- `reasons.llm` — `reset_cost_tracker`, `format_cost_summary` (cost metering).
- `_require_sqlite` and `_parse_visible_to` — local helpers in `reasons/cli.py`.
- Argparse contracts defined in `main()` (the `review-beliefs` subparser block).

## Topics to Explore

- [function] `reasons/api.py:review_beliefs` — The actual review engine; determines batch size, prompt construction, how the `on_batch` callback is invoked, and the shape of `result["results"]`.
- [function] `reasons/llm.py:reset_cost_tracker` — How global cost accounting is thread/process-scoped and whether concurrent calls (if any) can interleave.
- [function] `reasons/api.py:defeat_with_scope` — Shape of `scope_findings` and `missing_property` and whether a scope defeater is safe to attach when justification index 0 differs from the offending justification.
- [file] `tests/test_cli.py` — Existing patterns for mocking the API boundary; useful template before writing tests for `cmd_review_beliefs`.
- [general] `partial-vs-complete-report-invariants` — How `_build_report` and `on_batch` interact with early returns and API crashes, and what consumers of the JSON report should assume about `status` and `total_derived`.

## Beliefs

- `report-path-uses-timestamp-with-colons-stripped` — The JSON report filename is `review-beliefs-<iso-timestamp>.json` with colons removed, producing safe filenames on Windows.
- `partial-report-status-precedes-complete-report` — When reports are enabled, `on_batch` writes `"status": "partial"` reports during review; the final complete report overwrites the last partial via the same path.
- `empty-review-short-circuits-without-complete-report` — When `result["results"]` is empty, the function returns before writing a `"complete"` report, leaving any partial report on disk untouched.
- `cli-counts-may-diverge-from-report-counts` — The terminal summary reads `result["invalid"|"insufficient"|"unnecessary"]` from the API, while the JSON summary recomputes them from the results list; these can disagree if the API filters after review.
- `auto-retract-reloads-network-per-belief` — The `--auto-retract` path calls `api.export_network` once per invalid belief to check if the belief is already OUT, making it O(N) round-trips for N invalid beliefs.
- `auto-defeat-assumes-justification-index-zero` — Both branches of the `--auto-defeat` path hardcode `0` as the justification index for `defeat_with_scope` / `defeat_justification`.
- `dry-run-guards-mutations-not-review` — `args.dry_run` gates `--auto-retract` and `--auto-defeat` in the CLI, but the review itself is still executed; the same flag is also forwarded into the API where it may suppress additional internal actions.
