---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Function: _write_derive_report in reasons/cli.py

# `_write_derive_report`

## Purpose

`_write_derive_report` serializes the current state of a `reasons derive` run to a JSON report on disk. It exists so the CLI can persist both:

- **partial reports** after each derive round, and
- a **complete report** at the end of the run.

The report captures the run metadata (`timestamp`, `model`, `timeout`, `exhaust`, filters), all round results, and a computed `total_added` count. This gives users and tooling an inspectable artifact even if the derive process is interrupted after one or more rounds.

It is a small, single-purpose helper: assemble a report dict from `report_state`, compute `total_added`, and overwrite the target file with pretty-printed JSON.

## Contract

**Preconditions**

- `report_state` must be a dict-like object, not `None`. The callers in `_derive_one_round` and `cmd_derive` only call this when `report_state is not None`.
- If `report_state.get("report_path") is None`, the function is a no-op and does not require the other keys.
- If `report_path` is not `None`, `report_state` must contain:
  - `"report_path"`: a `pathlib.Path`-like object supporting `.write_text(...)`
  - `"ts"`: timestamp string
  - `"model"`: model name string
  - `"timeout"`: numeric timeout
  - `"exhaust"`: boolean
  - `"filters"`: JSON-serializable filter dict
  - `"rounds"`: list of round dicts, each containing an `"added"` key with a numeric value
- The parent directory of `report_path` must already exist. This function does not create directories; `cmd_derive` normally does that with `report_dir.mkdir(parents=True, exist_ok=True)` before constructing `report_path`.

**Postconditions**

- If `report_path` is missing or `None`, nothing is written and nothing is mutated.
- Otherwise, the file at `report_path` is overwritten with a JSON object containing the current run state and the current cumulative `total_added`.
- `report_state` itself is not modified.
- The function returns `None`.

**Invariants**

- `total_added` is always recomputed from `report_state["rounds"]`; it is not stored separately in `report_state`.
- The written file reflects the current value of `report_state["rounds"]` at call time.
- The function does not validate `status`; it writes whatever string is passed.

## Parameters

### `report_state`

Expected to be the dict constructed in `cmd_derive` when `--no-report` is not used. Its relevant keys are:

| Key | Meaning |
|---|---|
| `report_path` | `Path` to the JSON report file, or `None` |
| `ts` | ISO timestamp string |
| `model` | Model used for derive |
| `timeout` | Timeout used for model invocation |
| `exhaust` | Whether `--exhaust` mode is active |
| `filters` | Dict of derive CLI filters/options |
| `rounds` | List of per-round result dicts |

Each round dict is expected to have an `"added"` key. In practice, `_derive_one_round` appends dicts such as:

```python
{
    "round": round_num or 1,
    "network_stats": stats,
    "proposals_found": len(proposals),
    "valid": len(valid),
    "skipped": [...],
    "applied": [...],
    "added": added,
}
```

If `report_path` is `None` or absent, the function returns before reading any other keys. If `report_path` is not `None` but any required key is missing, a `KeyError` will be raised.

### `status`

A string written verbatim into the report’s `"status"` field. Callers use:

- `"partial"` — after each derive round
- `"complete"` — at the end of the derive command

There is no validation or enum; any JSON-serializable string is accepted.

## Return Value

Always returns `None`.

Callers must not rely on a return value. They must also handle any exceptions raised by file I/O or JSON serialization.

## Algorithm

1. Import `json` locally.
2. Check `report_state.get("report_path") is None`.
   - If true, return immediately. This makes the function safe for derived runs configured with `--no-report`, where `report_state` is `None` and the function is never called, or for defensive calls where `report_path` is unset.
3. Compute:
   ```python
   total = sum(r["added"] for r in report_state["rounds"])
   ```
   This sums actual database additions across rounds. Note that rounds where proposals were written to a file but not auto-applied have `"added": 0`, so `total_added` tracks applied additions, not proposals produced.
4. Build the report dict:
   ```python
   {
       "timestamp": report_state["ts"],
       "status": status,
       "model": report_state["model"],
       "timeout": report_state["timeout"],
       "exhaust": report_state["exhaust"],
       "filters": report_state["filters"],
       "rounds": report_state["rounds"],
       "total_added": total,
   }
   ```
5. Serialize with `json.dumps(report, indent=2)`.
6. Write the result to `report_state["report_path"].write_text(...)`.

Because `write_text` opens the file for writing, each call **overwrites** the previous report. The report is therefore a cumulative snapshot of all rounds so far, not an append-only log.

## Side Effects

- Writes or overwrites the JSON report file at `report_path`.
- Uses `Path.write_text`, so the write is not explicitly atomic. A crash during writing can leave a truncated file.
- Uses `json.dumps(..., indent=2)` with default `ensure_ascii=True`, so non-ASCII characters are escaped in the JSON output.
- Does not print to stdout or stderr.
- Does not mutate `report_state`.
- Does not create parent directories.
- Imports `json` locally inside the function; there is no module-level dependency on `json` from this function.

## Error Handling

There is no `try/except` inside `_write_derive_report`. Exceptions propagate to the caller.

Possible exceptions include:

- `AttributeError` — if `report_state` is `None` or not dict-like, or if `report_path` is a string rather than a `Path` and therefore lacks `.write_text`.
- `KeyError` — if a required key is missing from `report_state`, or if a round dict lacks `"added"`.
- `TypeError` — if an `"added"` value is not summable, e.g. `None`, or if the report contains non-JSON-serializable values.
- `OSError` / `FileNotFoundError` / `PermissionError` — if the report path’s parent directory does not exist, the path is not writable, or the filesystem write fails.
- `json.JSONDecodeError` is not relevant here because this function only serializes, not deserializes.

In `_derive_one_round`, calls to `_write_derive_report` are not wrapped in exception handling. A write failure therefore propagates out of `_derive_one_round` and can terminate `cmd_derive` unless handled elsewhere.

## Usage Patterns

Typical call sites:

1. Inside `_derive_one_round`, after appending a round result:
   ```python
   if report_state is not None:
       report_state["rounds"].append(round_result)
       _write_derive_report(report_state, "partial")
   ```
   This happens after:
   - no proposals found,
   - no valid proposals,
   - auto-applied proposals,
   - proposals written to a file.

2. Inside `cmd_derive`, after all rounds finish:
   ```python
   if report_state is not None:
       _write_derive_report(report_state, "complete")
       print(f"  Report: {report_state['report_path']}")
   ```

Caller obligations:

- Ensure `report_state` is not `None` before calling.
- Ensure `report_state["report_path"]` is either `None` or a `Path` whose parent directory exists.
- Ensure all round dicts have an `"added"` key.
- Decide whether write failures should be fatal. Currently they are not caught by this helper.

Because the function overwrites the file on every call, if a derive run crashes before the final `"complete"` call, the last successfully written report will remain on disk with `"status": "partial"`.

## Dependencies

- Standard library `json` (imported locally).
- `report_path` is expected to be a `pathlib.Path` or a compatible object with `.write_text(...)`.
- No dependency on `reasons.api` or other project modules.
- Indirectly depends on the round schema produced by `_derive_one_round` and the `report_state` structure built in `cmd_derive`.

## Topics to Explore

- [function] `reasons/cli.py:cmd_derive` — Builds `report_state`, decides when reports are enabled, and writes the final complete report.
- [function] `reasons/cli.py:_derive_one_round` — Appends round results and calls `_write_derive_report` after each round; defines the round dict schema.
- [file] `tests/test_cli.py` — May assert the shape, status transitions, and file behavior of derive reports.
- [general] `derive-report-schema` — The JSON schema and lifecycle of `partial` vs `complete` derive reports.
- [file] `reasons/derive.py` — Defines proposal validation/application, which determines the `"added"` values summed into `total_added`.

## Beliefs

- `derive-report-write-is-no-op-when-report-path-is-none` — `_write_derive_report` returns immediately without writing if `report_state["report_path"]` is missing or `None`.
- `derive-report-total-added-sums-round-added-values` — The report’s `total_added` field is computed as `sum(r["added"] for r in report_state["rounds"])` on every call.
- `derive-report-is-overwritten-per-call` — Each invocation uses `Path.write_text`, so the report file is overwritten with the current cumulative snapshot rather than appended to.
- `derive-report-requires-each-round-to-have-added` — The function assumes every dict in `report_state["rounds"]` contains an `"added"` key and raises `KeyError` otherwise.
- `derive-report-write-errors-propagate-to-callers` — There is no exception handling around JSON serialization or file I/O, so `OSError`, `TypeError`, and related errors propagate.
