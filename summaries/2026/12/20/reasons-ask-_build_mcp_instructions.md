---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Function: _build_mcp_instructions in reasons/ask.py

# `_build_mcp_instructions`

```python
def _build_mcp_instructions(mcp_servers):
    """Collect server instructions from all MCP servers."""
    parts = []
    for bridge in mcp_servers:
        instructions = bridge.get_instructions()
        if instructions:
            parts.append(instructions)
    return "\n\n".join(parts)
```

## 1. Purpose

This is a **prompt-assembly helper** in the `ask` pipeline. When a question is answered with external MCP (Model Context Protocol) servers attached, each server may publish *instructions* — natural-language guidance (typically delivered during the MCP `initialize` handshake) describing how a client should use that server's tools and data. This function gathers those instructions from every connected bridge and concatenates them into a single text block that `ask()` injects into the LLM prompt under a "## Data Source Instructions" heading, so the model knows how to behave when calling external tools.

It is the sibling of `_build_tools_section`, which aggregates *tool-call examples* from the same bridges; this function aggregates *server-level guidance*.

## 2. Contract

- **Preconditions:**
  - `mcp_servers` is an iterable of objects that each expose a `get_instructions()` method (duck-typed — no Protocol/ABC check).
  - In practice the sole caller, `ask()`, only invokes it inside `if mcp_servers:`, so an empty list or `None` never reaches it in production paths.
- **Postconditions:**
  - Returns a `str`. It is non-empty iff at least one bridge returned a truthy instructions value.
  - Output order matches input iteration order.
- **Invariants:**
  - Does not mutate the input list or any bridge.
  - Deterministic aggregation — the function's own logic cannot raise; only the delegated `get_instructions()` call can.

## 3. Parameters

**`mcp_servers`** — a list of connected `McpBridge` instances (per the `ask()` docstring: *"list of connected McpBridge instances for external tools"*).

Edge cases:

| Input | Result |
|---|---|
| `[]` | `""` |
| `None` (if called directly) | `TypeError: 'NoneType' object is not iterable` |
| All bridges return `""`/`None` | `""` |
| A bridge returns `" "` (whitespace) | **Included** — the filter is truthiness, not `strip()`, so blank-but-nonempty strings pass through |
| A bridge returns a truthy non-string (e.g., dict) | `TypeError` at the `"\n\n".join(parts)` call |
| A generator instead of a list | Works in isolation, but **breaks the caller** — `ask()` iterates `mcp_servers` three times (`_build_tools_section`, this function, tool-map construction), so it must be a re-iterable collection |

## 4. Return Value

Always a `str`:

- `""` when there are no servers, or all servers return falsy instructions. This empty string acts as a **sentinel**: `build_ask_prompt` only wraps it into the prompt when truthy:
  ```python
  if mcp_instructions:
      mcp_instructions = f"\n## Data Source Instructions\n\n{mcp_instructions}\n"
  ```
  so `""` means "omit the section entirely."
- Otherwise, the non-empty instruction texts joined by `"\n\n"` (blank-line separated paragraphs).

The caller does not need to handle `None` — the function never returns it.

## 5. Algorithm

1. Initialize an empty accumulator `parts`.
2. Iterate `mcp_servers` in list order.
3. For each bridge, call `bridge.get_instructions()`.
4. If the result is truthy, append it to `parts`; falsy results are silently skipped (treated as "this server has nothing to say," not as an error).
5. Join all collected parts with `"\n\n"` and return.

That's it — a filter-and-concatenate fold. There is no deduplication, no per-server labeling, and no truncation; a server with a 10,000-character instruction block would flow into the prompt verbatim.

## 6. Side Effects

- **The function itself:** none. No mutation, no I/O, no module state. It is pure apart from its delegation.
- **Transitive:** `bridge.get_instructions()` is an external call into each bridge. Depending on the `McpBridge` implementation (defined elsewhere in the repo — not imported here), this may be a cached value from the MCP `initialize` handshake or a live request to the server process. If it performs network I/O, this function transitively performs I/O once per server, on every `ask()` invocation that has MCP servers attached.

## 7. Error Handling

- **No try/except anywhere in this function.** Any exception from `get_instructions()` — connection failure, or `AttributeError` if an element lacks the method — propagates uncaught.
- At the call site in `ask()`, this call sits **outside** the try/except blocks that wrap `invoke_model`. A raising bridge therefore aborts the entire `ask()` invocation, unlike LLM timeouts/errors which degrade gracefully to `_beliefs_or_no_match(...)`.
- Falsy instruction results are *swallowed* (filtered), which is intentional filtering rather than error suppression.
- The `"\n\n".join(parts)` will raise `TypeError` if a truthy non-string sneaks through the filter.

## 8. Usage Patterns

There is exactly one call site, in `ask()`:

```python
if mcp_servers:
    tools_section = _build_tools_section(mcp_servers)
    mcp_instructions = _build_mcp_instructions(mcp_servers)
    ...
    max_iters = max(MAX_ITERATIONS, 5)
```

Obligations and flow for the caller:

- The result is passed to `build_ask_prompt(..., mcp_instructions=mcp_instructions)` on **every non-final tool-loop round**, so instructions persist across up to 5 rounds when MCP servers are present (vs. the default 3).
- Instructions are **dropped on the final round**: `build_final_prompt` and the `SIMPLE_ASK_PROMPT` template have no `{mcp_instructions}` slot, so the "last chance" synthesis prompt contains tool *history* but not server *instructions*.
- The caller must pass a re-iterable list (see §3), and must not expect this function to validate bridge health.

## 9. Dependencies

- **No imports used** — the function is self-contained (notably, it doesn't need `json`/`re`/`sqlite3` unlike its neighbors).
- **Runtime dependency (duck-typed):** every element of `mcp_servers` must implement `get_instructions()`. The `McpBridge` class lives elsewhere in the repo and is never imported into `ask.py`; it arrives purely as a parameter.
- **Conceptual dependency:** the MCP protocol's server-instructions concept (the `instructions` field of the `initialize` response).

## Assumptions Not Enforced by the Type System

1. Every element has `get_instructions()` — pure duck typing; nothing validates this before iteration.
2. `get_instructions()` returns a `str` or `None` — the truthiness filter plus `join` will `TypeError` on any other truthy type.
3. Instruction text is **prompt-safe** — it is interpolated verbatim into the LLM prompt with no sanitization, making MCP server instructions a prompt-injection surface.
4. List order is meaningful — the prompt shows instructions in input order with no labels indicating which server said what, so the LLM cannot attribute guidance to a specific server.
5. Instructions are paragraph-shaped — the `"\n\n"` join assumes blank-line separation reads correctly for this content.

---

## Topics to Explore

- [function] `reasons/ask.py:ask` — The sole caller; shows how the instructions string flows into every tool-loop round, how MCP raises max_iters from 3 to 5, and how errors here abort the whole call
- [function] `reasons/ask.py:_build_tools_section` — Sibling aggregator over the same bridges; contrast tool-call example generation with server-guidance collection
- [function] `reasons/ask.py:build_ask_prompt` — Wraps this function's output in the "## Data Source Instructions" section and defines the truthiness contract for empty strings
- [file] `tests/test_ask_mcp.py` — Tests covering the MCP integration path, including presumably the instructions-aggregation behavior
- [repo] `McpBridge` — Locate the bridge class to determine whether `get_instructions()` is cached from the MCP initialize handshake or performs a live call per invocation

## Beliefs

- `build-mcp-instructions-produces-joined-string` — Returns all truthy instruction texts joined by `"\n\n"`, or `""` when no server provides instructions.
- `build-mcp-instructions-skips-falsy-instructions` — Bridges whose `get_instructions()` returns `None` or `""` are silently omitted rather than treated as errors.
- `build-mcp-instructions-requires-string-results` — A truthy non-string return from `get_instructions()` raises `TypeError` at the `"\n\n".join(parts)` call.
- `build-mcp-instructions-propagates-bridge-exceptions` — Exceptions from `get_instructions()` escape uncaught and abort the entire `ask()` invocation, unlike LLM errors which fall back to belief matches.
- `mcp-instructions-injected-only-in-tool-loop-prompt` — The output reaches the LLM only via `ASK_PROMPT`'s `{mcp_instructions}` slot; `FINAL_ASK_PROMPT` and `SIMPLE_ASK_PROMPT` contain no server instructions.
