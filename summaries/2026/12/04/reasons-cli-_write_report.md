---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Function: _write_report in reasons/cli.py

## `_write_report` — Nested closure in `cmd_review_beliefs`

### Purpose

`_write_report` is a **local closure inside `cmd_review_beliefs`** that persists a partial JSON report to disk during batch LLM review. It exists so that if the process crashes, times out, or is interrupted mid-run, the caller still has a snapshot of every result produced so far — no LLM work is silently lost. It is wired up as the `on_batch` callback passed to `api.review_beliefs`, so the API layer invokes it periodically as batches come in.

The function is deliberately tiny — all actual report shaping lives in its sibling closure `_build_report`.

### Contract

- **Precondition:** `report_path` is either `None` (when `--no-report` was passed) or a valid `Path` whose parent directory already exists (the caller `mkdir`'d it). `results` is a list of review-result dicts. `status` is a short string tag.
- **Postcondition:** If `report_path` is not `None`, the file contains the pretty-printed JSON of `_build_report(results, status)`. If `report_path` is `None`, nothing happens.
- **Invariant:** No cumulative state is held — the file is fully overwritten on each call, so the caller (via the API) must pass **the entire cumulative results list each time** for partial reports to be meaningful. This is an assumption the code makes but does not enforce.

### Parameters

- `results: list[dict]` — Batch of review results. `_build_report` only reads `r.get("valid", True)`, `r.get("sufficient", True)`, `r.get("necessary", True)`, plus passes the raw list through as the `"results"` field. Any other keys (`id`, `comment`, `unnecessary_antecedents`, `scope_findings`, etc.) are included verbatim but not interpreted here.
- `status: str` — Freeform status label inserted into the JSON `"status"` field. In practice this is always `"partial"` (from the `on_batch` lambda). `"complete"` never goes through `_write_report` — the caller constructs the final report manually so it can inject `total_derived`.

### Return Value

Returns `None`. Callers do not inspect a result; success is inferred by the file on disk.

### Algorithm

1. If `report_path is None` → return immediately (no-op).
2. Call `_build_report(results, status)` to produce a dict containing timestamp, model, timeout, filters, per-result counts, and the raw results.
3. Serialize with `json.dumps(..., indent=2)` for human-readable output.
4. `Path.write_text(...)` — **truncate and overwrite** the report file in place.

### Side Effects

- **Filesystem:** Overwrites the report file atomically-per-nothing (see Error Handling). Silent on `--no-report`.
- **No stdout/stderr output** — the caller prints a `Report: <path>` line only at the end of the run.
- No in-memory mutation of `results` or closure state.

### Error Handling

There is **none**. Any exception from `_build_report` (e.g., bad result shape), `json.dumps` (non-serializable value in a result dict), or `write_text` (disk full, permission, EACCES) propagates up through `on_batch` into `api.review_beliefs`. Since `on_batch` is a user-supplied callback, whether that kills the run depends on the API's handling — the CLI does not wrap it. Notably, `Path.write_text` is **not atomic**: a crash mid-write leaves a truncated/corrupt JSON file, which undermines the whole "survive a crash" rationale for the function.

### Usage Patterns

Called only via:

```python
on_batch = (lambda results: _write_report(results, "partial")) if write_report else None
...
result = api.review_beliefs(..., on_batch=on_batch, ...)
```

So the wiring is transitively the only caller, and it is gated on `write_report` (i.e., `not args.no_report`). Because `report_path` is only set when `write_report` is true, the `if report_path is not None` guard is **defensively redundant** — but it also allows a hypothetical caller to pass a `None` path without crashing.

The pattern (build report → optional write → overwrite with "complete" at end) is mirrored in `_write_derive_report` for the `derive` command, so it's a house style.

### Dependencies

- `json` — imported **inside** `cmd_review_beliefs`, not at module scope. Captured by the closure.
- `pathlib.Path` — `report_path` is a `Path` instance; its `.write_text()` is used.
- `_build_report` — sibling closure, captures `ts`, `model`, `args`, and `_parse_visible_to`.

### Assumptions Not Enforced by Types

- `results` is list-of-dict, not a `TypedDict`; missing `"valid"/"sufficient"/"necessary"` keys silently fall back to `True` and inflate the "pass" counts.
- `report_path` is a `Path`, not a string — `str.write_text` doesn't exist, so passing a string would raise `AttributeError`.
- `on_batch` is invoked with **cumulative** results. If `api.review_beliefs` ever switched to per-batch-delta semantics, this function would silently overwrite earlier progress.
- The report file is not deleted on failure — stale partial reports from a previous buggy run could be mistaken for the current run's unless the caller cleans the directory.

---

## Topics to Explore

- [function] `reasons/api.py:review_beliefs` — Confirms whether `on_batch` receives cumulative or incremental batches, which determines if `_write_report` produces a full or truncated partial report.
- [function] `reasons/cli.py:cmd_review_beliefs` — The enclosing function shows the full lifecycle: `mkdir` of report dir, wiring of `on_batch`, and the final "complete" write that adds `total_derived`.
- [function] `reasons/cli.py:_write_derive_report` — The analogous batch-report writer for the `derive` command; comparing the two shows whether the closure-vs-module-level split is a deliberate convention or incidental.
- [general] `non-atomic-file-writes` — `Path.write_text` truncate-then-write means a crash mid-write corrupts the "crash-safe" partial report; exploring `os.replace`/temp-file patterns is the standard mitigation.
- [file] `tests/test_cli.py` — Verify whether the partial report file shape (e.g., `total_derived: null`, overwrite semantics) is covered by tests or only the final report.

## Beliefs

- `_write-report-is-a-closure` — `_write_report` is defined inside `cmd_review_beliefs` and captures `report_path`, `_build_report`, and `json` from the enclosing scope, not the module namespace.
- `_write-report-noops-when-report-path-is-none` — When `--no-report` is passed, `report_path` is `None` and the write is a silent no-op with no filesystem side effect.
- `_write-report-overwrites-not-appends` — The function calls `Path.write_text`, which truncates and rewrites the report file on every invocation; correctness relies on `on_batch` being fed cumulative results.
- `_write-report-has-no-error-handling` — Exceptions from JSON serialization or disk I/O propagate directly through the `on_batch` callback into `api.review_beliefs` without wrapping or fallback.
- `_write-report-produces-partial-status-only` — The `status` argument is only ever `"partial"` from this file's wiring; the `"complete"` report is written by the caller directly so it can add `total_derived`.
