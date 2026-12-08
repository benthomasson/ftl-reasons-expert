---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Define which statuses are supported and whether missing/unknown statuses should raise, skip, or fall through.

# Status Support and Handling

## Summary

There is no single centralized status enum or validator in the observed code. Status is a per-module vocabulary, and missing/unknown handling is inconsistent because most call sites either compare against string literals or pass the value through.

Based on the observations, the de facto policy is:

- **Belief/truth statuses recognized:** `IN`, `OUT`, `STALE`.
- **Proposal statuses documented:** `pending`, `accepted`, `rejected`, `withdrawn`, `stale`.
- **Repair result statuses:** `error`, `triage_failed`, `linked`, `soften_failed`, `softened`, `abandoned`, `needs_research`.
- **Missing statuses:** raise in some ingestion paths because `["status"]` is indexed directly; fall through or default in others.
- **Unknown statuses:** generally do not raise. They are excluded by equality filters, ignored by `in (...)` checks, printed as-is, or passed through to a query layer.

## Supported Status Vocabularies

### Belief / truth statuses

The belief/truth paths recognize these values:

- `IN` — active claim filter in `reasons/import_agent.py:99`.
- `OUT` — treated as an out/stale claim in `reasons/import_agent.py:105` and `reasons/import_beliefs.py:271`.
- `STALE` — treated as an out/stale claim in the same checks and produced by `reasons/export_markdown.py:52-55` when `truth_value == "OUT"` and stale/retract metadata exists.

Note an inconsistency: `reasons/mcp_server.py:107` documents the `list_beliefs` filter as `"IN"`, `"OUT"`, or empty, but the export/import paths also recognize `STALE`. The MCP docs do not mention `STALE` for belief filtering.

`reasons/derive.py:365` uses `"?"` as a display sentinel when `truth_value` is missing:

```python
status = nodes[k].get("truth_value", "?")
```

That `?` appears to be a rendering/default value, not a persisted supported belief status.

### Proposal statuses

`reasons/mcp_server.py:454-460` documents proposal filtering as:

- `pending`
- `accepted`
- `rejected`
- `withdrawn`
- `stale`
- empty for all

The filter is passed through as `status=proposal_status or None`, so empty means “all” and unknown values are not rejected in the observed code.

### Repair result statuses

`reasons/repair.py` uses status as a result/outcome field, not as a belief truth value. Observed values include:

- `error` — `reasons/repair.py:385`, `:525`
- `triage_failed` — `reasons/repair.py:421`
- `linked` — assigned from `_do_search_and_link` and specifically checked at `reasons/repair.py:437`
- `soften_failed` — `reasons/repair.py:450`
- `softened` — `reasons/repair.py:459`
- `abandoned` — `reasons/repair.py:471`
- `needs_research` — `reasons/repair.py:483`

This vocabulary is separate from belief/proposal statuses.

## Missing and Unknown Status Behavior

| Context | Missing status behavior | Unknown status behavior |
|---|---|---|
| `reasons/derive.py:365-367` | Uses `.get("truth_value", "?")`, so a missing value renders as `?` rather than raising. | Unknown truth values are rendered as-is in the heading. |
| `reasons/export_markdown.py:52-62` | Uses direct `node.truth_value`; if the attribute is absent, this raises `AttributeError`. | No validation; unknown values are printed as-is unless they match the `OUT`/`STALE` logic. |
| `reasons/export_markdown.py:104` | Same direct status use; missing attribute would raise. | Only `STALE` and `OUT` get retraction-reason handling. |
| `reasons/import_agent.py:99,105` | Uses `c["status"]` directly, so a missing key raises `KeyError`. | `== "IN"` excludes non-`IN` values; `in ("STALE", "OUT")` is false for unknown values, so unknown is not treated as out/stale. |
| `reasons/import_beliefs.py:271` | Uses `claim["status"]` directly, so a missing key raises `KeyError`. | Only `STALE` and `OUT` get special handling; other values fall through. |
| `reasons/mcp_server.py:101-115` | Empty/default status becomes `None`, meaning no status filter. | Unknown status is passed to the query layer as `status=status or None`; no validation is visible. |
| `reasons/mcp_server.py:454-460` | Empty/default proposal status becomes `None`. | Unknown proposal status is passed through to the query layer. |
| `reasons/repair.py:421-483` | Not applicable in the same way; status is assigned as a result field. | No validation shown; only `status == "linked"` triggers the linking branch at `reasons/repair.py:437`. |

## What “Should” Happen?

The observed code does **not** define a single “should” policy. It already exhibits all three behaviors:

- **Raise:** missing `status` keys in `reasons/import_agent.py` and `reasons/import_beliefs.py` because of direct indexing.
- **Skip/exclude:** unknown values under the `status == "IN"` filter in `reasons/import_agent.py:99`.
- **Fall through:** unknown values in display/export paths and MCP filters that pass status through without validation.

If you are formalizing this behavior, the codebase currently supports this implied contract:

1. Define separate enums for belief/truth statuses, proposal statuses, and repair result statuses.
2. Treat `IN`, `OUT`, and `STALE` as belief/truth statuses.
3. Treat `?` as a derive-only display sentinel, not a persisted status.
4. At ingestion boundaries, missing status should raise because the code already treats it as required via `["status"]`.
5. At ingestion/API boundaries, unknown status should either raise validation errors or be explicitly skipped only where a filter is intended. Silent pass-through is the current accidental behavior, not a documented contract.

## Insufficient Observations

The observations do not show:

- A centralized status constant, enum, or validation function.
- Backend query behavior for unknown MCP status filters.
- Tests covering missing or unknown statuses. The test search reported `status_references_in_tests.total_count: 0`; the only related validation phrase is a `sync-status` CLI test around a missing file, not status validation.
- The exact higher-level functions around `reasons/export_markdown.py` and `reasons/import_agent.py`.

## Topics to Explore

- [file] `reasons/import_agent.py` — Trace how the `status == "IN"` filter and `("STALE", "OUT")` checks shape imported claims.
- [file] `reasons/export_markdown.py` — Confirm whether missing `truth_value` can occur before export and whether unknown values are intentionally printable.
- [file] `reasons/mcp_server.py` — Check whether MCP status filters validate input or forward unknown values to the query layer.
- [general] `status-enum-definition` — Decide whether to introduce shared enums for belief, proposal, and repair statuses.
- [general] `status-error-policy` — Define and test raise vs skip vs fall-through behavior for missing and unknown statuses.

## Beliefs

- `status-vocabularies-are-local` — No single status enum or validator is present; modules compare or assign their own status strings.
- `belief-status-recognizes-in-out-stale` — Belief/truth handling recognizes `IN`, `OUT`, and `STALE` across import and export paths.
- `import-status-access-raises-on-missing-key` — `import_agent.py` and `import_beliefs.py` use direct `["status"]` indexing, so missing status keys raise `KeyError`.
- `unknown-status-skips-in-filter` — Unknown belief statuses fail `== "IN"` and `in ("STALE", "OUT")`, so they are excluded by IN-only filters and not treated as out/stale.
- `derive-defaults-missing-truth-value-to-question-mark` — `derive.py` uses `.get("truth_value", "?")`, rendering `?` instead of raising when `truth_value` is absent.
