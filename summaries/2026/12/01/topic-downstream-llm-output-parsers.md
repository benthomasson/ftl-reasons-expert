---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Search for other modules that consume LLM output and parse it into schemas/JSON; the observations do not include those modules.

## Explanation

The observations show a clear separation of responsibilities:

- `reasons/llm.py` is an **LLM transport layer**, not a domain schema parser.
  - `invoke_model` returns response text from CLI/API providers.
  - `_parse_cli_json` at `reasons/llm.py:123` parses the **CLI wrapper JSON** to extract `result`/`response` and token/cost stats. It does not parse the model’s semantic JSON into a project schema.
- Therefore, modules that want structured LLM output must call `invoke_model` and then parse the returned text themselves.

The strongest evidence for such consumers comes from cross-referencing:
1. `find_llm_importers` — modules importing `invoke_model`.
2. `find_json_helpers` — modules defining `parse_*` / `extract_*` helpers.

### Modules that both import `invoke_model` and expose LLM-output parsers

| Module | `invoke_model` import | Parser evidence |
|---|---:|---|
| `reasons/contradictions.py` | line 11 | `parse_contradiction_response` at line 70 |
| `reasons/propose_update.py` | line 11 | `parse_update_proposals` at line 164 |
| `reasons/repair.py` | line 16 | `parse_extract_response` line 130, `parse_match_response` line 143, `parse_triage_response` line 204, `parse_soften_response` line 226 |
| `reasons/repair_premises.py` | line 12 | `parse_repair_response` line 81 |
| `reasons/review.py` | line 11 | `parse_review_response` line 180 |
| `reasons/review_justifications.py` | line 11 | `parse_justification_review` line 67 |
| `reasons/review_premises.py` | line 12 | `parse_premise_review_response` line 86 |
| `reasons/verify.py` | line 129 | `parse_verify_response` line 90 |

These are the clearest examples of modules consuming LLM output and converting it into expected response structures.

### Additional parser evidence

- `reasons/derive.py:377` defines `parse_proposals`, but `reasons/derive.py` does **not** appear in the `find_llm_importers` matches. This is worth checking directly: it may import `invoke_model` indirectly, import it differently, or be called by another module that owns the LLM call.
- `reasons/ask.py:111` defines `extract_tool_call`, and `reasons/ask.py:122` calls `json.loads(line)`. This suggests `ask.py` consumes LLM tool-call style output and parses embedded JSON.
- `reasons/ask.py:357` reads `schema = tool.get("input_schema", {})`, which is tool-definition schema handling rather than LLM response schema validation.

### Modules importing `invoke_model` but without a matched parser helper

The importer search also lists:

- `reasons/build_wiki.py:220`
- `reasons/report_belief.py:173`
- `reasons/report_gated.py:155`
- `reasons/pg.py:1129`
- `reasons/api.py:4439`
- `reasons/cli.py:1578`
- many `reasons/cli.py` cost-tracker imports

These may:
- Call `invoke_model` but only use prose output.
- Parse inline without a helper matching `def .*parse|json|extract`.
- Delegate parsing to another helper not surfaced by the observations.
- Or be orchestration layers rather than direct schema parsers.

For example, `reasons/pg.py` has many `json.loads(...)` hits, but the visible ones are mostly DB metadata loads such as `meta = json.loads(meta)` and `ants = json.loads(ants)`, not necessarily LLM output parsing. The search result does not show enough to associate them with `invoke_model`.

### Schema / Pydantic evidence is weak

`find_schema_or_response_format_usage` does **not** show `BaseModel`, `pydantic`, `response_format`, or `json_schema` inside the likely LLM consumer modules. Most schema hits are:

- `schema_version` metadata handling in `reasons/metadata.py`, `reasons/pg.py`, `reasons/storage.py`, etc.
- Tool input schemas in `reasons/ask.py:357` and `reasons/mcp_client.py:82`.
- Tests under `tests/test_ask_mcp.py`.

So the observations suggest the consumers use **manual parsing / `json.loads` / string extraction**, not Pydantic model validation or provider-native structured-output schemas. But this cannot be confirmed without reading the parser function bodies.

### What the observations do not include

The observations are insufficient to fully answer the search:

- The parser functions are only listed by signature line; their bodies are not included.
- `find_json_parsing_calls` reports `total_count: 193` but only 30 matches are shown, mostly in `reasons/pg.py`. It is truncated and therefore does not prove which modules parse LLM JSON.
- `find_llm_invocations` is effectively unhelpful: its only match is `reasons/mcp_client.py:61` with `run_until_complete`, not `invoke_model`.
- `find_llm_symbols` returned no matches, so that search pattern did not reveal symbol-level call sites.
- There is no full import graph showing indirect consumers of `invoke_model`.

To complete the investigation, read the bodies of the parser functions and the call sites around each `invoke_model` import.

## Topics to Explore

- [function] `reasons/repair.py:parse_extract_response` — Shows how repair extracts structured claims from LLM text.
- [function] `reasons/contradictions.py:parse_contradiction_response` — Reveals how contradiction detection validates and parses model output against IDs.
- [function] `reasons/derive.py:parse_proposals` — Important because `derive.py` defines a parser but is absent from the observed `invoke_model` import list.
- [file] `reasons/ask.py` — Contains `extract_tool_call`, JSON parsing, and tool `input_schema` handling.
- [general] `llm-output-schema-validation` — Need to determine whether consumers use manual JSON parsing, Pydantic models, or provider-native structured output.

## Beliefs

- `invoke-model-returns-string` — `reasons/llm.py:invoke_model` returns raw response text and delegates CLI wrapper parsing to `_parse_cli_json`.
- `consumer-modules-parse-llm-output` — `reasons/repair.py`, `reasons/review.py`, `reasons/verify.py`, and related modules define dedicated `parse_*_response` helpers for LLM output.
- `derive-parser-is-not-in-importer-results` — `reasons/derive.py:parse_proposals` exists, but `reasons/derive.py` is not present in the observed `invoke_model` importer matches.
- `json-parsing-search-is-truncated` — `find_json_parsing_calls` reports `total_count: 193` but only shows 30 matches, mostly `reasons/pg.py` metadata loads.
- `schema-search-does-not-show-pydantic-in-consumers` — The observed schema-related matches are mostly `schema_version` metadata and tool `input_schema`, not `BaseModel` or `response_format` in LLM consumer modules.
