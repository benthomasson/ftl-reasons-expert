---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Diff: reasons/llm.py (7eb03e1f)

## Relevance Check

The diff is still relevant. The changed lines in `_invoke_api()` appear verbatim in the current file content (the `isinstance(content, list)` join logic is present at the end of `_invoke_api`), and `_invoke_api` is still dispatched from `invoke_model()` for both `api:` and `vertex:` prefixes.

## What This Change Reveals

The commit's headline work (FTS OR+BM25, tool-call parsing) lives in other files, but this hunk fixes a concrete production bug found during EEM evaluation: LangChain's ChatAnthropic adapter can return `response.content` as a **list of content blocks** rather than a plain string. Previously `_invoke_api()` returned that list verbatim, which broke every downstream consumer that treats model output as text — most importantly the tool-call extraction in the ask loop, where a list `content` caused parsing failures attributed to the "tool-leak" eval failure pattern. The fix normalizes list content into a joined string, preserving `invoke_model()`'s contract that every backend (CLI, `api:`, `vertex:`, `openai:`) yields a plain-text string. Notably, the join logic is asymmetric: dict blocks without a `"text"` key (thinking/tool_use blocks) silently contribute nothing, while non-dict blocks are coerced via `str()` — so non-text content is discarded rather than surfaced.

## Beliefs

- `invoke-api-normalizes-list-content-to-string` — `_invoke_api()` in `reasons/llm.py` always returns a plain string: when `response.content` is a list, the `"text"` fields of dict blocks are joined with `"".join` instead of returning the raw list.

- `invoke-api-drops-textless-dict-blocks` — When list content is joined, dict blocks lacking a `"text"` key (e.g., thinking or tool_use blocks) contribute an empty string, so non-text blocks are silently discarded rather than raising or being serialized.

- `chat-anthropic-content-can-be-block-list` — LangChain's ChatAnthropic (and ChatAnthropicVertex) may return `.content` as a list of content blocks rather than a string; the codebase treats this as an expected case for both `api:` and `vertex:` model prefixes since both dispatch through `_invoke_api()`.

- `invoke-model-string-contract-enables-tool-parsing` — Every `invoke_model()` backend returns plain text (CLI via `_parse_cli_json`, `api:`/`vertex:` via this join, `openai:` via part accumulation), a contract that downstream tool-call extraction (`extract_tool_call` in the ask loop) depends on; leaking list content previously broke that parsing in EEM evals.

## Belief Maintenance Signals

No matching existing beliefs were found in the store (searches for `_invoke_api` and LLM-invocation topics returned no results), but the following kinds of beliefs would be affected by this change:

- Any belief asserting that `_invoke_api()` returns LangChain's `response.content` verbatim, or that API-provider responses are always plain strings — this change establishes that list content is a real, handled case.
- Any belief about test coverage of `_invoke_api` — the tests in `tests/test_llm.py` mock `response.content` as a plain string (e.g., `"test response"`), so the list-join normalization path added by this diff is not exercised by the existing test suite.
- Beliefs about the ask-loop tool-call parsing pipeline: this fix is one of several (alongside `extract_tool_call()` changes in other files) that assume model output is a string, so beliefs describing eval-failure causes ("tool-leak pattern") should credit the list-content bug as one contributing source.
