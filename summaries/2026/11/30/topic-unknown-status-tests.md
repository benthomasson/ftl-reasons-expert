---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Add tests for missing `truth_value` fields, unsupported claim statuses, and report rendering of missing vs. `OUT` nodes.

## What the current code does

### Report rendering (`report_belief`)

`reasons/report_belief.py::_build_structured_report` already avoids `KeyError` for missing top-level `truth_value`:

- Around line 38: `status = node_detail.get("truth_value", "UNKNOWN")`
- So a node detail without `truth_value` renders as `status: UNKNOWN`, while an explicit `"OUT"` renders as `status: OUT`.

But missing and `OUT` are **not distinguished** in all rendered sections:

- Justification steps: around line 60, `tv = step.get("truth_value", "")`, then `marker = "+" if tv == "IN" else "-"`. A missing `truth_value` and an explicit `"OUT"` both render as `[-]`.
- Root premises: around line 85, `tv = pd.get("truth_value", "UNKNOWN")`, but the heading only uses the marker: `### [+] ...` or `### [-] ...`. Missing and `OUT` both render as `[-]`.

`reasons/report_belief.py::_format_data_for_prompt` has similar behavior:

- Around line 123: top-level missing status becomes `(UNKNOWN)`.
- Around line 134: missing step status becomes `()` because the fallback is `""`.
- Around line 149: missing premise status becomes `(UNKNOWN)`.

The node dataclass itself defaults to `"IN"` (`reasons/__init__.py:35`), so missing `truth_value` is mainly a concern for dict payloads passed into report functions or older/incomplete data.

### Existing tests

`tests/test_report_belief.py::TestBuildStructuredReport` already covers:

- `test_basic_report` for `"IN"` status.
- `test_out_belief`, which asserts `"status: OUT"` and `"[-]"`.
- `test_outlist_shown`.

What is missing is a test with **no `truth_value` key at all**, plus a test that compares missing vs. `"OUT"` rendering so the current collapse in step/premise markers is explicit.

### Claim status handling

The observations show claim-status logic in three places:

- `reasons/import_agent.py:99`: `claims = [c for c in claims if c["status"] == "IN"]`
  - Only `"IN"` claims survive this filter.
  - Unsupported statuses such as `"STALE"` or `"MAYBE"` are silently excluded.
  - A missing `"status"` key raises `KeyError` because this uses `c["status"]`, not `c.get("status")`.
- `reasons/import_beliefs.py:271`: `if claim["status"] in ("STALE", "OUT"):`
  - Special-cases `"STALE"` and `"OUT"`.
  - Unsupported statuses are not handled here unless they fall through to downstream logic.
- `reasons/pg.py:2479`: same `if claim["status"] in ("STALE", "OUT"):`
  - Postgres counterpart of the SQLite path above.

Tests for unsupported statuses should cover both the import-agent filter and the SQLite/Postgres claim-processing branches. For Postgres, reuse the `pg_api` fixture in `tests/conftest.py`, which is skipped when `DATABASE_URL` is absent.

## Tests to add

### 1. Missing `truth_value` in `report_belief`

Add tests next to `tests/test_report_belief.py::TestBuildStructuredReport.test_out_belief`:

- `test_missing_truth_value_top_level_status_is_unknown`
  - Call `_build_structured_report` with `node_detail={"text": "Unknown status claim"}`.
  - Assert `"status: UNKNOWN"` is present.
  - Assert `"status: OUT"` is not present.

- `test_missing_truth_value_step_marker`
  - Pass an `explain_steps` entry without `truth_value`.
  - Assert the rendered line contains `[-] \`step-id\``.
  - This documents that missing and `OUT` are currently the same marker in the justification chain.

- `test_missing_truth_value_premise_marker`
  - Pass a `premises_data` entry without `truth_value`.
  - Assert the rendered heading contains `### [-] \`p1\``.
  - Again, this locks the current missing-vs-`OUT` collapse in premise markers.

### 2. Missing vs. `OUT` rendering comparison

Add a test that renders two reports with identical data except one has no `truth_value` and the other has `"OUT"`.

Assertions:

- Top-level status differs: `"status: UNKNOWN"` vs. `"status: OUT"`.
- Step/premise markers are currently identical: both render `[-]`.
- If the desired product behavior is to distinguish missing from `OUT`, the test should instead assert `"UNKNOWN"` in step/premise lines and will fail until the renderer is changed.

### 3. Prompt formatting for missing `truth_value`

If the LLM path is in scope, add tests for `_format_data_for_prompt`:

- Missing top-level `truth_value` renders `(UNKNOWN)`.
- Missing step `truth_value` renders an empty pair of parentheses: `()`.
- Missing premise `truth_value` renders `(UNKNOWN)`.

### 4. Unsupported claim statuses

Add tests around the claim-status branches:

- `reasons/import_agent.py:99`
  - Parameterize statuses `"IN"`, `"OUT"`, `"STALE"`, `"MAYBE"`.
  - Assert only `"IN"` claims are kept.
  - Add a separate test for a missing `"status"` key and assert the current `KeyError`, unless the team wants to change it to `c.get("status")`.

- `reasons/import_beliefs.py:271`
  - Assert `"STALE"` and `"OUT"` claims hit the special branch.
  - Assert an unsupported status like `"MAYBE"` follows the normal/fall-through path, or raises if validation is added.

- `reasons/pg.py:2479`
  - Add the same coverage for the Postgres path using `tests/conftest.py::pg_api`.
  - Keep SQLite and Postgres behavior aligned.

### 5. Related rendering gap outside `report_belief`

`reasons/build_wiki.py:57` and `reasons/build_wiki.py:196` directly index `node_detail['truth_value']` / `detail['truth_value']`. If wiki rendering is considered a report renderer, add tests for missing `truth_value` there too, or convert those accesses to `.get("truth_value", "UNKNOWN")`.

## Where the observations are insufficient

- The observations do not show the full functions around `reasons/import_agent.py:99`, `reasons/import_beliefs.py:271`, or `reasons/pg.py:2479`, so the intended behavior for an unsupported status is not fully visible. Tests may need to encode current behavior first, then the team can decide whether to reject, skip, or normalize unsupported statuses.
- Exact line numbers for `reasons/report_belief.py` are inferred from the returned content; confirm against the actual file before citing them.
- `report_gated` does not consume `truth_value` directly; it receives already-computed `in_count`/`out_count` integers. No missing-`truth_value` rendering test is needed there unless the upstream count computation changes.

## Topics to Explore

- [file] `reasons/report_belief.py` — Contains both structured and LLM prompt formatting; verify fallback semantics for missing `truth_value`.
- [function] `reasons/report_belief.py:_build_structured_report` — Renders top-level status, step markers, and premise markers; this is where missing vs. `OUT` diverges or collapses.
- [file] `reasons/import_beliefs.py` — SQLite claim-status branch at line 271; compare with the Postgres equivalent.
- [file] `reasons/pg.py` — Postgres claim-status branch at line 2479; use the `pg_api` fixture from `tests/conftest.py`.
- [general] `claim-status-contract` — Define which statuses are supported and whether missing/unknown statuses should raise, skip, or fall through.

## Beliefs

- `report-belief-missing-top-level-truth-value-falls-back-to-unknown` — `reasons/report_belief.py` uses `node_detail.get("truth_value", "UNKNOWN")` so a missing top-level `truth_value` renders as `UNKNOWN`.
- `report-belief-step-markers-collapse-missing-and-out` — Justification-step rendering uses `step.get("truth_value", "")` and marks only `"IN"` with `+`, so missing and `"OUT"` both render `[-]`.
- `report-belief-premise-markers-collapse-missing-and-out` — Root-premise rendering falls back to `"UNKNOWN"` internally but emits only `+` or `-`, so missing and `"OUT"` both render `[-]` in premise headings.
- `import-agent-filters-claims-to-in-only` — `reasons/import_agent.py:99` keeps only claims whose `status` is exactly `"IN"`, so unsupported statuses are excluded by that filter.
- `claim-status-special-cases-are-stale-and-out` — `reasons/import_beliefs.py:271` and `reasons/pg.py:2479` special-case claim statuses `"STALE"` and `"OUT"`, not arbitrary unsupported statuses.
