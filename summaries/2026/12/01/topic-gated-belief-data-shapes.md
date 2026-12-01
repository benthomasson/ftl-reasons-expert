---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Trace where `gated_data`, `retracted_premises`, and `blocker_details` are produced (CLI/`reasons list-gated`) to understand why certain keys are `.get`-defaulted while others are hard-indexed.

## Trace of production and consumption

### 1. `gated_data`

`gated_data` is not produced in `reasons/report_gated.py`; it is passed in. The report code treats it as a dictionary contract:

- `reasons/report_gated.py:42` — `_build_structured_report(..., gated_data, ...)` receives it.
- `reasons/report_gated.py:112` — `_format_data_for_prompt(..., gated_data, ...)` receives it.
- `reasons/report_gated.py:161` — `report_gated(gated_data, ...)` receives it.

The actual production for the report path happens in `reasons/api.py` inside `api.report_gated`:

- `reasons/api.py:4138` — `gated_data = list_gated(**vis, **backend)`
- `reasons/api.py:4151` — `gated_data, retracted, blocker_details,` are passed into `report_gated(...)`

The CLI `reasons list-gated` command uses the same `api.list_gated` entry point:

- `reasons/cli.py:3799` — parser registration: `sub.add_parser("list-gated", ...)`
- `reasons/cli.py:2131` — `def cmd_list_gated(args):`
- `reasons/cli.py:2133` — `result = api.list_gated(...)`
- `reasons/cli.py:4170` — command registration: `"list-gated": cmd_list_gated`
- `reasons/api.py:3700` — `def list_gated(...)`
- `reasons/api.py:3711` — dispatches to backend, e.g. `_pg_dispatch(..., "list_gated", ...)`
- `reasons/pg.py:1258` — PostgreSQL backend implementation: `def list_gated(self, visible_to=None):`

So `reasons list-gated` and `reasons report-gated` both rely on `api.list_gated`; the report code does not parse CLI output. The exact SQLite/local implementation of `list_gated` is not shown in the observations, but the contract visible from consumers is:

- `blocker_count` is expected to exist.
- `gated_count` is expected to exist.
- `blockers` may be absent or empty, because callers use `.get("blockers", {})`.

Evidence:

- Hard-indexed counters:
  - `reasons/report_gated.py:49` — `blocker_count = gated_data["blocker_count"]`
  - `reasons/report_gated.py:50` — `gated_count = gated_data["gated_count"]`
  - `reasons/report_gated.py:118-119` — hard-indexes both in prompt formatting
  - `reasons/report_gated.py:178-179` — hard-indexes both in LLM-mode report header
  - `reasons/api.py:4156-4157` — hard-indexes both into the API result
- Optional/defaulted `blockers`:
  - `reasons/report_gated.py:73` — `blockers = gated_data.get("blockers", {})`
  - `reasons/report_gated.py:134` — `blockers = gated_data.get("blockers", {})`
  - `reasons/api.py:4141` — `for bid in gated_data.get("blockers", {}):`

### 2. `retracted_premises`

`retracted_premises` is also passed into `reasons/report_gated.py`; it is not built there.

Visible call chain:

- `reasons/api.py:4151` — `gated_data, retracted, blocker_details,` are passed to `report_gated(...)`.
- `reasons/report_gated.py:161` — parameter is named `retracted_premises`.
- `reasons/report_gated.py:170` and `:187` — forwarded into `_format_data_for_prompt` and `_build_structured_report`.

The exact construction of `retracted` in `api.report_gated` is not included in the observations. The observation snippet jumps from `gated_data = list_gated(...)` at `reasons/api.py:4138` to `blocker_details = {}` at `:4140`, then to the `report_gated(...)` call at `:4151`; the lines building `retracted` are missing.

What we do know is the expected record shape from the report code:

- `reasons/report_gated.py:63` — sorts by `r["dependent_count"]`
- `reasons/report_gated.py:64` — reads `rp["dependent_count"]`
- `reasons/report_gated.py:65` — reads `rp["text"]`
- `reasons/report_gated.py:66` — reads `rp["retract_reason"]`
- `reasons/report_gated.py:67` — reads `rp["id"]`
- `reasons/report_gated.py:127-131` — same fields are hard-indexed again for the LLM prompt formatter.

Tests construct complete retracted-premise records:

- `tests/test_report_gated.py:78-83` — a retracted premise dict with `id`, `text`, `retract_reason`, and `dependent_count`.

So the report code assumes `retracted_premises` is a list of complete records. It uses `if retracted_premises` and `len(retracted_premises)` rather than `.get`, because it is a list, not an optional mapping. Missing required fields in an individual record would raise `KeyError`.

### 3. `blocker_details`

`blocker_details` is produced locally in `reasons/api.py`, not by `list_gated` itself.

Visible production:

- `reasons/api.py:4140` — `blocker_details = {}`
- `reasons/api.py:4141` — iterates over blocker IDs from `gated_data.get("blockers", {})`
- `reasons/api.py:4146` — `blocker_details[bid] = { ... }`

So `blocker_details` is a sidecar dictionary keyed by blocker ID. It enriches blocker data from `gated_data["blockers"]` with additional details, likely including `dependent_count` based on consumer usage.

Consumption:

- `reasons/report_gated.py:80` — `detail = blocker_details.get(bid, {})`
- `reasons/report_gated.py:81` — `dep_count = detail.get("dependent_count", 0)`
- `reasons/report_gated.py:141` — `detail = blocker_details.get(bid, {})`
- `reasons/report_gated.py:143` — `detail.get("dependent_count", 0)`

This is intentionally tolerant because `blocker_details` is optional enrichment, and tests call the formatter directly with `{}`:

- `tests/test_report_gated.py:93` — `_build_structured_report(10, 5, gated, [], details)` with details supplied.
- `tests/test_report_gated.py:102` — `_build_structured_report(10, 5, gated, [], {})` with no details.
- `tests/test_report_gated.py:109` — another direct call with `{}`.

## Why some keys are `.get`-defaulted and others are hard-indexed

The difference follows the data contract:

| Value | Access pattern | Reason |
|---|---|---|
| `gated_data["blocker_count"]` / `["gated_count"]` | hard-indexed | These are summary counters required by the report and API result. `api.report_gated` also hard-indexes them into its returned dict at `reasons/api.py:4156-4157`. |
| `gated_data.get("blockers", {})` | `.get` with default | The blockers collection may be absent or empty, and the report can still render “no blockers”. `api.report_gated` also uses this before building `blocker_details`. |
| `bdata["text"]`, `bdata["gated"]`, `g["id"]`, `g["text"]` | hard-indexed | Once a blocker entry exists inside `gated_data["blockers"]`, `list_gated` is expected to provide complete blocker records and gated-belief records. The code only defaults at the collection boundary. |
| `retracted_premises` | truthiness/`len()` | It is a list. Absence of retracted premises is represented as an empty list, not a missing key. |
| each `rp["id"]`, `rp["text"]`, `rp["retract_reason"]`, `rp["dependent_count"]` | hard-indexed | Each retracted-premise record is expected to be complete. Tests supply all four fields. |
| `blocker_details.get(bid, {})` | `.get` with default | Blocker details are optional enrichment. Direct callers and tests may pass `{}` or omit a blocker ID. |
| `detail.get("dependent_count", 0)` | `.get` with default | If a blocker has no detail entry or no dependent count, the report defaults impact to `0` instead of failing. |

## What is missing from the observations

The exact lines that construct `retracted` inside `api.report_gated` are not present. We can see it is passed as `retracted` at `reasons/api.py:4151`, and we can see the field contract required by `reasons/report_gated.py`, but not the query or transformation that creates it.

We also do not see the SQLite/local implementation of `list_gated`; only the dispatch at `reasons/api.py:3711` and PostgreSQL implementation at `reasons/pg.py:1258` are visible. That means we cannot directly verify from the provided snippets whether `blockers` is always present as an empty dict or sometimes omitted entirely in every backend.

## Topics to Explore

- [file] `reasons/api.py` — Inspect the full body of `api.report_gated` around lines 4130–4160 to see exactly how `retracted` and `blocker_details` are constructed.
- [function] `reasons/api.py:list_gated` — Read `list_gated` and its dispatch logic to confirm the guaranteed shape of `blocker_count`, `gated_count`, and `blockers`.
- [function] `reasons/pg.py:list_gated` — Compare the PostgreSQL implementation’s return shape with the expected report contract.
- [file] `reasons/cli.py` — Review `cmd_list_gated` and the report CLI handler to understand how CLI output differs from the structured API report.
- [general] `retracted-premises-data-contract` — Trace the query that builds retracted-premise records so the required `id`, `text`, `retract_reason`, and `dependent_count` fields can be verified.

## Beliefs

- `gated-data-requires-blocker-count-and-gated-count` — `api.report_gated` and `reasons/report_gated.py` hard-index `gated_data["blocker_count"]` and `gated_data["gated_count"]`, so those keys are part of the expected `list_gated` contract.
- `gated-data-blockers-is-optional-at-collection-boundary` — `reasons/api.py:4141` and `reasons/report_gated.py:73,134` use `gated_data.get("blockers", {})`, treating the blockers mapping as optional or empty.
- `blocker-details-is-derived-inside-api-report-gated` — `reasons/api.py:4140-4146` initializes and populates `blocker_details` from blocker IDs found in `gated_data.get("blockers", {})`.
- `blocker-details-consumers-default-missing-detail` — `reasons/report_gated.py:80,141` use `blocker_details.get(bid, {})` and `detail.get("dependent_count", 0)` because `blocker_details` is optional enrichment.
- `retracted-premise-records-are-hard-indexed` — `reasons/report_gated.py:63-67,127-131` require each retracted premise record to contain `id`, `text`, `retract_reason`, and `dependent_count`.
