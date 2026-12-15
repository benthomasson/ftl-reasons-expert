---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Function: _build_report in reasons/cli.py

## Overview

`_build_report` is a **nested helper function inside `cmd_review_beliefs`**. It builds the JSON-serializable payload for the `review-beliefs` report. There is another function with the same name inside `cmd_review_premises`, but that one has a different schema; this explanation is for the `review-beliefs` version shown.

## Purpose

It assembles a report object containing:

- command metadata (`timestamp`, `model`, `timeout`, `dry_run`, `status`)
- selected filter arguments
- aggregate review counts (`invalid`, `insufficient`, `unnecessary`)
- the reviewed result list

The helper is used for both partial report writes during review batches and the final complete report at the end of `cmd_review_beliefs`.

## Contract

### Preconditions

`_build_report` assumes it is called from within `cmd_review_beliefs` after the command has initialized these closure variables:

- `ts`
- `model`
- `args`
- `_parse_visible_to`

It also assumes:

- `results` is iterable and supports `len(results)`.
- Each element of `results` is dict-like and supports `.get`.
- `args` has the attributes used below: `timeout`, `dry_run`, `ids`, `min_depth`, `depends_on`, `namespace`, `sample`.
- `status` is a string, typically `"partial"` or `"complete"`.

### Postconditions

The function returns a new `dict` with:

- summary counts derived from the passed `results`
- `reviewed` equal to `len(results)`
- `total_derived` initially set to `None`
- `results` included by reference

It does **not** mutate `results`.

### Invariants

- The summary counts are independent. A result can be counted as invalid, insufficient, and unnecessary at the same time.
- Missing review flags are treated as passing:
  - missing `valid` means valid
  - missing `sufficient` means sufficient
  - missing `necessary` means necessary
- `total_derived` is always `None` when returned by this helper. The complete-report caller overwrites it later.

## Parameters

### `results`

Expected to be a list of review-result dictionaries, typically from `api.review_beliefs`.

Each result may contain:

- `valid: bool`
- `sufficient: bool`
- `necessary: bool`
- other fields such as `id`, `comment`, and `unnecessary_antecedents`

The helper reads only `valid`, `sufficient`, and `necessary`.

Edge cases:

- Missing flags are treated as `True`.
- Explicit falsy values such as `False`, `None`, `0`, `""`, or `[]` are counted as failures because the code uses `not r.get(...)`.
- If a result is not dict-like or lacks `.get`, an exception will occur.

### `status`

Expected values in practice are:

- `"partial"` — used by the `on_batch` callback during review
- `"complete"` — used for the final report

The helper does not validate this string.

## Return Value

Returns a dictionary with this shape:

```python
{
    "timestamp": ts,
    "status": status,
    "model": model,
    "timeout": args.timeout,
    "dry_run": args.dry_run,
    "filters": {
        "belief_ids": args.ids or None,
        "min_depth": args.min_depth,
        "depends_on": args.depends_on,
        "namespace": args.namespace,
        "sample": args.sample,
        "visible_to": _parse_visible_to(args),
    },
    "reviewed": len(results),
    "total_derived": None,
    "summary": {
        "invalid": invalid,
        "insufficient": insufficient,
        "unnecessary": unnecessary,
    },
    "results": results,
}
```

Important caller obligations:

- Partial-report consumers must tolerate `total_derived == None`.
- The result must be JSON-serializable before `_write_report` calls `json.dumps`.
- The helper does not write anything to disk; writing is done by `_write_report` or the final complete-report block.

## Algorithm

1. Count invalid results:

   ```python
   invalid = sum(1 for r in results if not r.get("valid", True))
   ```

   A result counts as invalid only when `valid` exists and is falsy.

2. Count insufficient results similarly:

   ```python
   insufficient = sum(1 for r in results if not r.get("sufficient", True))
   ```

3. Count unnecessary results similarly:

   ```python
   unnecessary = sum(1 for r in results if not r.get("necessary", True))
   ```

4. Build the report dictionary using closure variables and parsed filters.

5. Set `reviewed` to `len(results)`.

6. Set `total_derived` to `None`.

7. Include the original `results` list under `"results"`.

8. Return the dictionary.

## Side Effects

`_build_report` itself has **no I/O side effects** and does not mutate its inputs.

It does read from closure state:

- `ts`
- `model`
- `args`
- `_parse_visible_to`

`_parse_visible_to(args)` is called during report construction and returns a parsed list or `None`.

Actual side effects happen in the caller:

- `_write_report` serializes to JSON and writes to `report_path`.
- The complete-report block also overwrites `report["total_derived"]` before writing.

## Error Handling

The helper has no `try` / `except` blocks.

Possible failures:

- `AttributeError` if `results` elements do not support `.get`.
- `TypeError` if `results` is not iterable or does not support `len`.
- `AttributeError` if expected `args` attributes are missing.
- Serialization errors occur later in `_write_report` via `json.dumps`, not inside `_build_report`.
- An invalid `status` value is not rejected.

The function does not swallow or convert errors.

## Usage Patterns

`_build_report` is used inside `cmd_review_beliefs` like this:

1. During review, `on_batch` is set to:

   ```python
   on_batch = (lambda results: _write_report(results, "partial")) if write_report else None
   ```

   When the API invokes the callback, `_write_report` calls:

   ```python
   _build_report(results, "partial")
   ```

   and writes that partial report to disk.

2. At the end, if reporting is enabled and reviews exist, the command calls:

   ```python
   report = _build_report(reviews, "complete")
   report["total_derived"] = result["total_derived"]
   report_path.write_text(json.dumps(report, indent=2))
   ```

   This is the only path that populates `total_derived`.

If `--no-report` is used, `report_path` is `None`, `on_batch` is `None`, and `_build_report` is not called for the complete report.

## Dependencies

`_build_report` depends on:

- closure variables from `cmd_review_beliefs`: `ts`, `model`, `args`
- the sibling helper `_parse_visible_to`
- the shape of results returned by `api.review_beliefs`
- the caller `_write_report`, which handles JSON serialization and file output

It does not directly import or call any external modules.

## Assumptions Not Enforced by Types

- `results` elements are assumed to be dict-like, not guaranteed by a type annotation.
- Review flags are assumed to be boolean-like; falsy non-booleans are counted as failures.
- `status` is assumed to be meaningful but is not validated.
- `args` is assumed to contain all filter attributes; this is true for the `review-beliefs` parser but not enforced inside the helper.
- `results` and filter values are assumed to be JSON-serializable.
- `total_derived == None` in partial reports is intentional and must be handled by report consumers.
- The report’s `filters` section does not include all command options. For example, it omits `include_out`, `auto_retract`, `auto_defeat`, `output`, `report_dir`, and `no_report`.

## Topics to Explore

- [function] `reasons/cli.py:cmd_review_beliefs` — Shows how `_build_report` is called for partial and complete reports.
- [function] `reasons/api.py:review_beliefs` — Defines the actual result schema and `on_batch` callback semantics.
- [file] `tests/test_cli.py` — Likely exercises the `review-beliefs` command and report-writing behavior.
- [general] `partial-report-callback-semantics` — Determines whether `on_batch` receives accumulated results or only the current batch.
- [general] `review-report-schema-compatibility` — Important for consumers that treat partial reports differently because `total_derived` is `null`.

## Beliefs

- `_build-report-is-nested-in-cmd-review-beliefs` — `_build_report` is a local helper inside `cmd_review_beliefs` and closes over `ts`, `model`, `args`, and `_parse_visible_to`.
- `missing-review-flags-default-to-pass` — Results lacking `valid`, `sufficient`, or `necessary` are counted as passing for that dimension because the code uses `.get(..., True)`.
- `partial-reports-have-null-total-derived` — `_build_report` always returns `total_derived: None`; only the final complete-report caller overwrites it.
- `_build-report-has-no-side-effects` — The helper only reads closure state and builds a dictionary; file writing occurs in `_write_report`.
- `report-filters-exclude-include-out` — The report filters include `belief_ids`, `min_depth`, `depends_on`, `namespace`, `sample`, and `visible_to`, but not `include_out` or auto-action flags.
