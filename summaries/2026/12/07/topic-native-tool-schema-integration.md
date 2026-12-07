---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Compare this text-protocol design with passing `tools=[...]` JSON schemas directly to a model API.

# Comparing the text-protocol tool design with native `tools=[...]`

## What the current design actually does

The `ask` flow implements tool calling **entirely inside the prompt**. There is no structured tool channel anywhere.

**1. Tools are described in prose inside the prompt.**
In `reasons/ask.py`, `ASK_PROMPT` contains a `{tools_section}` slot that is filled by `_DEFAULT_TOOLS_SECTION`:

```python
_DEFAULT_TOOLS_SECTION = """\
You have one tool available:

{"tool": "search_beliefs", "query": "search terms"}"""
```

The rule that makes this work is line-level: *"If you need more information, respond with ONLY a single JSON line (no other text)."* The model's *entire* contract is text.

**2. MCP schemas are flattened into illustration text.**
`_build_tools_section(mcp_servers)` takes each MCP tool's `input_schema`, reads `properties`, and emits example lines like:

```python
param_parts.append(f'"{pname}": "<{pinfo.get("description", pname)}>"')
...
lines.append(f'{{"tool": "{tool["name"]}", {example}}}')
lines.append(f"  # {desc}")
```

This is lossy: `type`, `required`, `enum`, `additionalProperties`, and defaults are all discarded. All that survives is the parameter *name* and a description string wrapped in `<>`. The model is shown an example, not a contract.

**3. Tool calls are recovered by line-scanning the free-text response.**
`extract_tool_call(text)` in `reasons/ask.py`:

```python
for line in text.split("\n"):
    line = line.strip()
    if not line.startswith("{"):
        continue
    try:
        obj = json.loads(line)
        if "tool" in obj:
            return obj
    except json.JSONDecodeError:
        continue
return None
```

So the "protocol" is: *for each line that begins with `{`, try to parse it as JSON, and if it has a `tool` key, treat it as a call.* There is no schema validation of the arguments before dispatch (or at least none is visible in the ~400 lines returned of a 566-line file — the dispatch/execution body was truncated).

**4. Tool results are fed back as more text.**
`build_ask_prompt` formats prior results into `## Additional search results` sections via `### Tool call: {entry['tool_label']}` blocks. Call history is prose, not a structured `tool_result` message.

**5. The loop is capped and de-tooled.**
`MAX_ITERATIONS = 3`, and once iterations run out the flow switches to `FINAL_ASK_PROMPT` / `SIMPLE_ASK_PROMPT`, which drop the tool definitions entirely.

**6. The LLM layer has no place to put tools.**
This is the crux. `reasons/llm.py:invoke_model(prompt: str, model: str, timeout: int) -> str` is *string in, string out* for **every** backend:

- CLI path: `subprocess.run(cmd, input=prompt, ...)` — stdin/stdout only (see `resolve_model_cmd`, `MODEL_COMMANDS`).
- LangChain path: `_invoke_api` calls `llm.invoke(prompt, config=config)` with no `.bind_tools(...)`.
- OpenAI path: `_invoke_openai` calls `client.responses.create(model=..., input=prompt, timeout=timeout)` with no `tools=`.

`grep_for_model_tool_usage` confirms this: the only `tools=` / `_tools` hits are in `reasons/mcp_client.py:39` and `:78` (the bridge that *holds* MCP schemas) and in `tests/test_ask_mcp.py` fake bridges. The LLM invocation layer never passes them.

## Why the text protocol was chosen

The `reasons/llm.py` docstring is explicit: *"CLI-based models pipe prompts to stdin and read responses from stdout."* A subprocess like `claude -p`, `gemini -o json -p`, or `ollama run <model>` accepts only **text on stdin** — it can't receive a `tools=[...]` array or return a structured `tool_calls` field. If `invoke_model` were to grow a `tools` parameter, every CLI backend would need either:

- a per-backend adapter that shells out to a wrapper that *does* support tools, or
- a fallback to text protocol anyway, producing a **hybrid** interface.

So the text protocol is the price of a **single uniform `invoke_model(prompt) -> str` signature** across all six model families (`claude`, `claude:<sub>`, `gemini`, `ollama:`, `api:`, `vertex:`, `openai:`).

## Comparison: text protocol vs native `tools=[...]`

| Concern | Text protocol (current) | Native `tools=[...]` |
|---|---|---|
| **Portability** | Uniform across CLI + API backends | Requires per-provider tool binding; CLI backends excluded or hybridized |
| **Schema fidelity** | `_build_tools_section` discards `type`/`required`/`enum` | Schema sent verbatim; provider validates |
| **Argument parsing** | `extract_tool_call` line-scans; fails if JSON spans lines, is prefixed, or has trailing prose on the same line | Provider returns structured `tool_calls` / function-call items |
| **Argument validation** | None visible; model can hallucinate params not in the schema | Provider enforces schema; bad calls surface as structured errors |
| **Ambiguity handling** | Model has to obey "respond with ONLY a single JSON line" | `tool_choice` / forced-tool-call modes are enforceable |
| **Prompt token cost** | Tool schemas live in the prompt each turn; history is re-formatted text | Schemas sent out-of-band; history as structured messages |
| **Parallelism** | One call per turn | Native parallel tool calls |
| **Debugging** | Easy: whole I/O is text, greppable | Harder: structured messages per provider |
| **Failure recovery** | Parser tolerates surrounding prose (`line.strip()`, per-line try) but will never see split JSON | Provider returns an explicit error rather than silent prose |
| **Determinism** | Depends on model following format instructions | Depends on provider function-calling reliability, typically higher |

## What this design gets right, and where it's weak

**Right:**
- Uniform call site. Every caller (`ask`, `_fts_rag_answer`, `_merge_answers`) uses the same `invoke_model(prompt, model)` signature. Adding a new CLI backend is a one-file change.
- Resilient-ish recovery. `extract_tool_call` tolerates prose around the JSON (it scans line-by-line), so models that narrate don't completely break — they just lose the call.
- Trivially debuggable. The prompt and response are just strings.
- Hints survive. `_build_tools_section` does preserve name + description + per-param description, which is often enough for a small tool surface.

**Weak:**
- Schema info is destroyed at the boundary — types and required flags never reach the model, and nothing validates what comes back.
- The parser has clear failure modes: a JSON object split across two lines, a line like `Here's the call: {"tool": ...}`, or an object containing the key `"tool"` for an unrelated reason. (The last is a genuine false-positive risk.)
- The example format *primes the model to copy `<description>` literally*, e.g. `{"tool": "run_query", "query": "<Run SQL>"}`.
- No `tool_choice`, no parallelism, no structured `tool_result` messages.
- Reliability is model-dependent and untestable against a contract — only testable against fixture strings (see `tests/test_ask_mcp.py`).

## What a native-tools version would look like here

The natural evolution is a **tiered** interface:

- For `api:` / `vertex:` — `ChatAnthropic(...).bind_tools([...])` in `_invoke_api`, then iterate `AIMessage.tool_calls`.
- For `openai:` — pass `tools=` (and `tool_choice`) to `client.responses.create`, then walk `response.output` for `function_call` items.
- For CLI backends — keep the current text protocol, since subprocess stdin/stdout can't carry structured tools.

That means `invoke_model` would grow a return type that distinguishes "final text" from "tool calls", which every caller must handle. The trade-off is real: you lose the elegant uniformity of `str -> str` to gain schema enforcement where it exists.

**Not visible in the observations:** the actual dispatch and loop body (lines ~400–566 of `reasons/ask.py`) is truncated, so I can't confirm whether the parsed call is validated against `tool["input_schema"]` before execution or whether tool arguments are sanitized. That's the piece I'd want to see before judging the current design's robustness.

## Topics to Explore

- [function] `reasons/ask.py:extract_tool_call` — Probe the parser with split-line JSON, prefixed prose, and false-positive `"tool"` keys to characterize its real failure envelope.
- [function] `reasons/ask.py:_build_tools_section` — See exactly which `input_schema` fields are preserved vs discarded, and how MCP tools with arrays/enums behave.
- [file] `reasons/llm.py` — The single string-in/string-out chokepoint; anything native-tools would have to be grafted here.
- [file] `reasons/mcp_client.py` — Where the *real* MCP tool schemas live (`self._tools` at lines 39 and 78) before they get flattened into prompt text.
- [general] `hybrid-native-tool-calling` — What it would take to add `.bind_tools()` for `api:`/`openai:` while keeping CLI backends on the text protocol.

## Beliefs

- `invoke-model-is-string-only` — `reasons/llm.py:invoke_model` accepts only `(prompt: str, model: str, timeout: int)` and returns `str`; there is no `tools` parameter anywhere in the LLM layer.
- `ask-tool-calls-are-line-scanned-json` — `reasons/ask.py:extract_tool_call` only recognizes a tool call as JSON that begins a line with `{` and contains a `"tool"` key.
- `mcp-schemas-are-flattened-to-prompt-examples` — `_build_tools_section` in `reasons/ask.py` converts MCP `input_schema.properties` into `{"tool": ..., "param": "<description>"}` example lines, discarding `type` and `required`.
- `api-invocations-do-not-bind-native-tools` — `_invoke_api` calls `llm.invoke(prompt, config=config)` and `_invoke_openai` calls `client.responses.create(input=prompt, ...)`; neither passes a `tools` argument.
- `ask-loop-caps-tool-rounds-at-three` — `reasons/ask.py` defines `MAX_ITERATIONS = 3` and switches to `FINAL_ASK_PROMPT` (no tool definitions) after the cap.
