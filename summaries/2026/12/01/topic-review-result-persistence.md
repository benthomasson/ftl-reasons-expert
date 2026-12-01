---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Whether the review verdicts (`valid`, `scope_findings`, `defeat_reason_type`) are ever written back to the DB or are purely consumed by the in-memory `repair_beliefs`.

## Explanation

The verdicts are **not all handled the same way**.

### `valid` is consumed in-memory by `repair_beliefs` and is not written back there

`reasons/review.py:review_beliefs` builds and returns a list of review-result dicts. `parse_review_response` at `reasons/review.py:190-210` extracts `valid`, `scope_findings`, and `defeat_reason_type` into those dicts, but `review_beliefs` itself does not import persistence APIs or write to the DB.

`reasons/repair.py:repair_beliefs` (definition at line 360) consumes the `valid` field directly:

```python
invalid = [r for r in review_results if not r.get("valid", True)]
```

So `valid` gates which beliefs enter the repair flow. However, `repair_beliefs` does **not** persist the `valid` verdict itself. Its DB writes are repair side effects, not verdict storage:

- `api.add_justification(...)` for search-and-link
- `api.supersede_with_text(...)` for softening
- `api.retract_node(...)` for abandonment
- `api.set_metadata(..., "repair_action", ...)` and `api.set_metadata(..., "repair_research", ...)`

Those are repair actions, not review verdicts.

### `scope_findings` and `defeat_reason_type` are ignored by `repair_beliefs`

The observations show no references to `scope_findings` or `defeat_reason_type` in `reasons/repair.py`. `repair_beliefs` uses the review `comment` field to drive triage, but it does not read `scope_findings` or `defeat_reason_type`.

So the statement “purely consumed by in-memory `repair_beliefs`” is inaccurate for those two fields: `repair_beliefs` does not consume them at all.

### They can still reach the DB through separate defeater/API/CLI paths

`scope_findings` and `defeat_reason_type` are not dead fields. The observations show separate persistence paths:

- `reasons/api.py:1400` and `reasons/api.py:1489` define APIs accepting `defeat_reason_type` and `scope_findings`.
- `reasons/api.py:1455-1456` writes `defeat_reason_type` into metadata:
  ```python
  if defeat_reason_type:
      meta["defeat_reason_type"] = defeat_reason_type
  ```
- `reasons/api.py:1582-1583` does the same for a defeater node:
  ```python
  if defeat_reason_type:
      defeater_meta["defeat_reason_type"] = defeat_reason_type
  ```
- `reasons/api.py:1787` in `classify_defeat_reason_types` writes it via `set_metadata`:
  ```python
  set_metadata(nid, "defeat_reason_type", reason_type, db_path=db_path)
  ```
- `reasons/cli.py:242-263` reads `scope_findings` from an input file, validates it is non-empty, and passes it into an API call.
- `reasons/cli.py:2633-2639` reads `scope_findings` from a review result and, when present, calls an API with the belief id, `scope_findings`, `missing_property`, and `defeat_reason_type`.

### Bottom line

- `valid`: consumed in-memory by `repair_beliefs` to select invalid beliefs; not written back to the DB by `repair_beliefs`.
- `scope_findings`: ignored by `repair_beliefs`; can be persisted through separate structured-defeater APIs/CLI flows.
- `defeat_reason_type`: ignored by `repair_beliefs`; can be persisted as defeater metadata through `reasons/api.py` and CLI paths, including `classify_defeat_reason_types`.

So the review verdicts are **not purely in-memory `repair_beliefs` state**. Only `valid` is used there. The other two fields are carried by review results and can be written to the DB by separate defeater-creation/classification paths.

## Topics to Explore

- [file] `reasons/api.py` — Inspect the functions around lines 1400 and 1489 to see exactly how `scope_findings` and `defeat_reason_type` become defeater metadata.
- [function] `reasons/api.py:classify_defeat_reason_types` — Shows a direct DB write path for `defeat_reason_type` via `set_metadata`.
- [function] `reasons/repair.py:repair_beliefs` — Confirms the repair orchestrator only reads `valid` and `comment`, not `scope_findings` or `defeat_reason_type`.
- [file] `reasons/cli.py` — Inspect lines 242-263 and 2633-2639 to trace how review results are converted into structured defeaters.
- [general] `review-to-defeater-pipeline` — Trace how `review_beliefs` output is passed into CLI/API defeater creation rather than only into `repair_beliefs`.

## Beliefs

- `review-beliefs-is-read-only` — `review_beliefs` returns verdict dicts and does not import or call persistence APIs in `reasons/review.py`.
- `repair-beliefs-requires-valid-verdict` — `repair_beliefs` selects invalid beliefs using `not r.get("valid", True)` in `reasons/repair.py`.
- `repair-beliefs-ignores-scope-findings-and-defeat-reason-type` — `reasons/repair.py` has no references to `scope_findings` or `defeat_reason_type`; it uses `valid` and `comment` only.
- `defeat-reason-type-enables-db-metadata` — `reasons/api.py:classify_defeat_reason_types` writes `defeat_reason_type` to node metadata via `set_metadata` at `reasons/api.py:1787`.
- `scope-findings-is-a-defeater-creation-input` — `reasons/cli.py:242-263` reads `scope_findings` and passes it to an API defeater-creation function.
