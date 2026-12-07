---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: The exact numeric tier values and fallback behavior require inspecting the omitted `type_scores` dictionary entries.

## Explanation

The observations are insufficient to determine the exact numeric tier values or fallback behavior for `type_scores`.

The requested information depends on a `type_scores` dictionary and its entries, but the gathered searches found none:

- `type_scores`: `total_count: 0`, no matches
- `TYPE_SCORES`: `total_count: 0`, no matches
- `tier`: `total_count: 0`, no matches
- `fallback`: `total_count: 0`, no matches

The only files shown do not contain type-scoring logic:

- `reasons_lib/metadata.py:1` only re-exports from `reasons.metadata`.
- `reasons/metadata.py` contains `_get_generator` and `build_meta`. `build_meta` returns `schema_version`, `project_name`, `created_at`, `updated_at`, `node_count`, and `generator`; it has no `type_scores`, tier, or fallback logic.
- `tests/test_source_type.py` covers `source_type` validation, persistence, export/import, and derived-node behavior. For example, `TestAddNodeSourceType.test_all_valid_types` checks the values `"code"`, `"document"`, `"self-description"`, and `"derived"`, while `TestAddNodeSourceType.test_invalid_type_raises` expects an unknown `source_type` to raise `ValueError` matching `Invalid source_type`. These tests do not exercise numeric tiers or fallback scoring.

What is missing:

- The file or module that defines the omitted `type_scores` dictionary.
- The dictionary entries mapping source types to numeric tier values.
- The code path for missing, empty, or unknown source types.
- Any default score, threshold, comparison, sorting, or fallback branch that consumes those tier values.

Therefore, the exact numeric tier values and fallback behavior cannot be determined from the supplied observations. The omitted `type_scores` entries must be inspected directly.

## Topics to Explore

- [general] `type-scores-dictionary` — Locate the actual `type_scores` definition and enumerate its keys and numeric values.
- [general] `source-type-fallback-path` — Determine what happens when `source_type` is absent, empty, or unknown during scoring.
- [function] `tests/test_source_type.py:TestAddNodeSourceType.test_invalid_type_raises` — Confirms current validation behavior for unknown source types; useful starting point for extending coverage.
- [file] `tests/test_source_type.py` — Existing source-type tests can be extended with tier-score and fallback assertions once the scoring module is found.
- [general] `tier-scoring-call-site` — Find where numeric tiers are consumed, such as ranking, filtering, sorting, or export.

## Beliefs

- `type-scores-not-present-in-observations` — The collected observations have zero matches for `type_scores`, `TYPE_SCORES`, `tier`, and `fallback`.
- `source-type-validation-rejects-unknown` — `tests/test_source_type.py` expects `api.add_node(..., source_type="unknown")` to raise `ValueError` matching `Invalid source_type`.
- `empty-source-type-is-omitted` — `tests/test_source_type.py` expects nodes created without a source type to omit `source_type` from metadata.
- `derived-nodes-receive-source-type-derived` — `tests/test_source_type.py` expects `apply_proposals` to set `metadata["source_type"]` to `"derived"` on derived nodes.
- `build-meta-omits-tier-scoring` — `reasons/metadata.py:build_meta` returns metadata fields only and contains no type-score, tier, or fallback logic.
