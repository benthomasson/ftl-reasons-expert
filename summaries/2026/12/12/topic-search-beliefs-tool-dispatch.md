---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: How the `"search_beliefs"` tool-call string produced by the LLM is parsed and executed at `reasons/ask.py:521`.

## How the `search_beliefs` tool-call string is parsed and executed

The `search_beliefs` “tool call” is not a Python function named `search_beliefs`; it is a JSON-shaped protocol instruction that the LLM is prompted to emit. The observed code contains no definition for `search_beliefs` (`find_symbol_search_beliefs` returns 0 definitions), and the only occurrences are prompt examples/usages such as `reasons/ask.py:53` and `reasons/ask.py:353`, plus the dispatch branch at `reasons/ask.py:521`.

The intended LLM output format is shown in the prompt examples:

```json
{"tool": "search_beliefs", "query": "search terms"}
```

At runtime, the flow is:

1. The ask loop invokes the LLM and gets a raw response string.
2. Immediately before the branch at `reasons/ask.py:521`, the code calls:
   ```python
   tool_call = extract_tool_call(response)
   ```
3. If `extract_tool_call` returns `None`, the raw response is treated as the final answer:
   ```python
   if tool_call is None:
       return response.strip()
   ```
4. Otherwise, the code reads the tool name:
   ```python
   tool_name = tool_call.get("tool")
   ```
5. At `reasons/ask.py:521`, it checks:
   ```python
   if tool_name == "search_beliefs":
   ```
   This is an exact string comparison against the built-in protocol label.

6. Inside that branch, it extracts the query:
   ```python
   query = tool_call.get("query", "")
   ```
   A missing `query` becomes an empty string.

7. It executes the actual search through the internal API:
   ```python
   result = api.search(query, db_path=db_path, format="markdown")
   ```
   So the LLM’s JSON string is translated into a direct `api.search(...)` call, not into an MCP bridge call.

8. It records the tool invocation in `tool_history`:
   ```python
   tool_history.append({
       "tool_label": f'search_beliefs("{query}")',
       "result": history_result,
   })
   ```
   The label format is visible at `reasons/ask.py:527`. If `natural` mode is enabled, metadata is stripped from the history result via `_strip_belief_metadata`.

9. If the search result is non-empty and is not exactly `"No results found."`, the result becomes the new `beliefs_context`:
   ```python
   if result and result.strip() != "No results found.":
       beliefs_context = result
       if natural:
           beliefs_context = _strip_belief_metadata(beliefs_context)
   ```
   This updated context is then available to `_full_context()` on the next loop iteration, so the next prompt can include the newly fetched beliefs.

10. The loop continues. On the last permitted iteration, it builds a final prompt with `build_final_prompt(...)` and invokes the model once more. If that final response still contains a tool call, it does not execute it again; instead it returns `_beliefs_or_no_match(ctx)`.

### Parsing behavior inferred from tests

The exact implementation of `extract_tool_call` is not included in the observations, so the parser’s internals are missing. However, tests show its expected behavior:

- `tests/test_ask.py:43-45` shows that JSON embedded in surrounding text is extracted:
  ```python
  text = 'Some preamble text\n{"tool": "search_beliefs", "query": "propagation"}\nMore text'
  ```
  and the result is the parsed dict.

- `tests/test_ask.py:58-60` shows that malformed JSON before a valid tool-call JSON object is skipped:
  ```python
  text = '{bad json}\n{"tool": "search_beliefs", "query": "test"}'
  ```

- `tests/test_ask.py:63` covers multiple tool-call JSON objects in one response.

So the parser is tolerant of surrounding prose and malformed JSON fragments, but the provided observations do not reveal exactly how it scans, which JSON object it chooses first, or how it handles nested/escaped JSON.

### Relationship to MCP tools

The `search_beliefs` branch is handled before the MCP tool map branch:

```python
if tool_name == "search_beliefs":
    ...
elif tool_name in mcp_tool_map:
    bridge = mcp_tool_map[tool_name]
    ...
```

`mcp_tool_map` is built from `bridge.list_tools()` for each configured MCP server. Therefore `search_beliefs` is a built-in/internal tool handled by `reasons/ask.py`, while other tool names may be dispatched to MCP bridges. If the tool name is neither `search_beliefs` nor in `mcp_tool_map`, the raw LLM response is returned as the answer.

## Topics to Explore

- [function] `reasons/ask.py:extract_tool_call` — The parser that scans the LLM response for embedded JSON tool calls; its exact selection and error-handling logic are not visible in the observations.
- [function] `reasons/ask.py:build_ask_prompt` — Builds the prompt and tool instructions, including the `search_beliefs` JSON example at `reasons/ask.py:353`.
- [function] `reasons/ask.py:build_final_prompt` — Controls how the last round is formatted and why a final tool call is not executed again.
- [file] `tests/test_ask.py` — Covers parsing, malformed JSON, multiple tool-call objects, fallback behavior, and loop termination.
- [general] `mcp-tool-dispatch` — How MCP tools are discovered, mapped by name, and dispatched separately from the built-in `search_beliefs` branch.

## Beliefs

- `search-beliefs-is-a-built-in-protocol-tool` — `search_beliefs` is recognized by exact string comparison at `reasons/ask.py:521` and has no Python definition in the observed code.
- `extract-tool-call-produces-tool-dict` — The loop calls `extract_tool_call(response)` and expects either `None` or a dict with keys such as `tool` and `query`.
- `search-beliefs-executes-via-api-search` — The `search_beliefs` branch calls `api.search(query, db_path=db_path, format="markdown")`.
- `search-beliefs-updates-beliefs-context` — A non-empty result other than `"No results found."` replaces `beliefs_context`, with metadata stripped when `natural` is true.
- `unknown-tool-call-terminates-the-loop` — If the extracted tool name is neither `search_beliefs` nor in `mcp_tool_map`, the raw response is returned instead of executing another tool.
