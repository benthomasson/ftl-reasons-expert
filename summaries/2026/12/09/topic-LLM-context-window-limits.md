---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Why aggregate prompt size affects cost, latency, failure modes, and response parsing.

# Why aggregate prompt size affects cost, latency, failure modes, and response parsing

"Prompt size" here isn't just the initial user question — it's the **aggregate** of everything formatted into the string handed to `invoke_model()`: the beliefs context, tool history (accumulated across rounds), MCP tool schemas, MCP instructions, retrieved source chunks, plus the templated preamble. Each of the four topics you asked about follows directly from how the code handles that final string.

> ⚠️ **Tooling caveat:** `find_prompt_size_mentions` and `find_response_parsing_logic` both returned `total_count: 0`, yet `reasons/llm.py` visibly contains `json.loads`, `token`, `cost`, `prompt` etc. Those searches appear broken (likely regex / path mismatch). The narrative below is derived from the file reads, not the empty search results.

---

## 1. Where the aggregate prompt is assembled

- **`reasons/ask.py:build_ask_prompt`** builds `ASK_PROMPT` from `beliefs_context`, `tools_section` (via `_build_tools_section`, which appends MCP JSON schemas per tool), `mcp_instructions`, and `tool_history`. The `tool_history` argument adds a whole `## Additional search results` block, one per prior tool round.
- **`reasons/ask.py:build_final_prompt`** re-formats the same history into `FINAL_ASK_PROMPT`.
- **`reasons/derive.py:_build_beliefs_section`** assembles up to `max_beliefs=300` beliefs, each truncated to `[:120]` chars; **`_build_derived_section`** adds up to `max_derived=300` derived nodes, each truncated to `[:150]`.
- **`reasons/compact.py:compact`** builds a summary capped at `budget=500` tokens (chars/4 estimate) with per-line `_over_budget` checks.
- **`reasons/cluster.py:cluster_beliefs(beliefs, budget, …)`** (line 90) selects a subset of beliefs to *survive into* the prompt.

So size is bounded in some paths, but **unbounded in `ask.py`'s tool loop** (see below).

---

## 2. Cost

Cost is tracked in `reasons/llm.py:_record_cost`, which sums `input_tokens`, `output_tokens`, and `total_cost_usd` into `_cost_tracker` under `_cost_lock`. The aggregate prompt is billed on **every** call.

- **`_parse_cli_json`** harvests `usage.input_tokens` plus `cache_creation_input_tokens` + `cache_read_input_tokens` — so cached prefixes discount price but the raw size still drives the cache-creation charge. Large aggregates increase the “first” call cost dramatically.
- **`reasons/ask.py:ask` docstring** explicitly warns: `dual=True` makes 3 (simple) to 5 (non-simple) LLM calls, and **timeout applies per call**. So aggregate prompt size is effectively multiplied by the number of calls in the multi-pass loop.
- **`MAX_ITERATIONS = 3`** in `ask.py` — each iteration appends `tool_history`, so the aggregate grows roughly linearly in the number of rounds. Every round re-pays for the entire accumulated history.
- **`format_cost_summary`** in `llm.py` exposes this as `$… | N input + M output tokens | C calls`, which is the practical way to see the aggregate size effect.

**Gap:** `_invoke_api` (used for `api:` and `vertex:`) never calls `_record_cost`. So token accounting for those providers is silently zero even though `_record_cost` is what would feed `format_cost_summary()`. Only `_invoke_openai` and `_parse_cli_json` populate cost.

---

## 3. Latency

Latency is dominated by (a) number of tokens the model must read (input), and (b) the number of calls.

- `invoke_model(..., timeout=300)` — default per-call wall clock. There is **no separate “prompt-too-long” break**; the only guard is the timeout. `subprocess.run(..., timeout=timeout)` in `invoke_model`, and `float(timeout)` on `ChatAnthropic` / `ChatAnthropicVertex` / OpenAI `responses.create`, all use that same number.
- **The per-call timeout is not a budget across calls.** `ask()`’s docstring says timeout applies per call, yet a `dual=True` non-simple run can fan out to ~5 calls. A large aggregate on the initial call already burns the 300s; subsequent tool rounds hit the timeout sooner because there is less headroom left, and each round re-sends the growing history.
- `_cost_tracker["elapsed_seconds"]` and `by_model[...]["elapsed_seconds"]` are written in `invoke_model`’s `finally:` block — so timing is per `invoke_model` call, not per prompt, but it makes the N×cost visible.

---

## 4. Failure modes

Large aggregates fail in three distinct ways in this code:

| Failure | Trigger in code | Surface |
|---|---|---|
| Timeout | Prompt too large to complete in `timeout` seconds | `subprocess.TimeoutExpired` (CLI), or re-raised in `_invoke_api` when the exception name contains `timeout` |
| Provider error / context exceeded | CLI exits non-zero or API raises | `RuntimeError(f"{model} failed: {stderr}")` in `invoke_model`; `RuntimeError(f"{model} failed: {exc}")` in `_invoke_api` |
| Silent parse degradation | Response JSON truncated / malformed | `_parse_cli_json` returns `output` raw instead of the `result` field — downstream code parses prose as if it were structured |

The silent-degradation case is the dangerous one: `_parse_cli_json` catches `(json.JSONDecodeError, ValueError)` and returns the raw text. That means a truncated Claude response is treated as a valid string, not an error. Every caller downstream then fails with a much less obvious error.

`reasons/ask.py` has an additional compounding factor during tool loops:

```python
MAX_ITERATIONS = 3
...
extract_tool_call(text)  # each round
```

Once `MAX_ITERATIONS` hits, the loop is supposed to stop — but if each `tool_history` entry is itself verbose (formatted `entry['result']`), the aggregate balloons before the cap takes effect.

---

## 5. Response parsing

Response parsing is where “prompt size” becomes **observable in output shape**:

1. **CLI JSON envelope parsing** — `_parse_cli_json` (in `llm.py`) tries `json.loads(output)` and, on failure, returns raw stdout. If the CLI itself truncates its JSON wrapper under a long context (a real failure mode), the caller gets raw text, not the parsed `result`. `_parse_cli_json` has no way to signal “I fell back”.
2. **Tool-call extraction** — `extract_tool_call(text)` in `ask.py` scans **line by line**, requiring `line.strip().startswith("{")` then `json.loads(line)` with a `"tool"` key. A long response that wraps or truncates a JSON line loses the tool call silently — the LLM gets no tool result, and the final answer is produced with the wrong context.
3. **Derive proposal parsing** — `derive.py:parse_proposals` uses a strict regex anchored on:
   ```
   ### (DERIVE|GATE) (\S+)\n(.+?)\n- Antecedents: (.+?)\n...- Label: (.+?)(?:\n|$)
   ```
   Any truncation mid-format (likely when the aggregate prompt fills the model’s context and the response gets cut) yields **zero matched proposals** — no error, just empty output.
4. **Natural-language fallback** — `_strip_belief_metadata` uses a regex `re.match(r'^- \*\*\S+\*\* \((?:IN|OUT)\):', line)` to strip structured lines. A truncated context block that omits the `**Depends on:**` / `**Status:**` annotations produces a passive output corruption.
5. **Token estimate** — `compact.py:estimate_tokens` uses `chars/4`. That’s a BPE approximation; for CJK, code, or highly structured prompts the *actual* token count can be 1.5–2× higher. So the `budget` guard in `compact()` can silently under- or over-count, choosing to truncate when it shouldn’t or include when it will overflow.

---

## 6. What the code already does to bound prompt size

These are the safeguards, listed so you can see the gaps clearly:

- `compact.py:_over_budget` — line-level token budget check
- `derive.py:_build_beliefs_section(max_beliefs=300)` and `_build_derived_section(max_derived=300)` — count caps
- `derive.py` truncates each belief to `[:120]` chars and each derived to `[:150]` chars
- `cluster.py:cluster_beliefs(beliefs, budget, …)` — selects a subset to survive
- `ask.py:MAX_ITERATIONS = 3` — hard cap on tool loop rounds

## 7. Gaps worth flagging

- **No explicit `max_tokens` / prompt-length guard** in `invoke_model`, `_invoke_api`, or `_invoke_openai`. The only defense is `timeout`.
- **`_invoke_api` never calls `_record_cost`** — API/vertex usage does not accumulate in `_cost_tracker`, so the cost impact of large prompts for those providers is invisible in `format_cost_summary`.
- **Silent fallback in `_parse_cli_json`** — a truncated JSON response becomes raw text with no signal.
- **`ask.py` tool_history growth is unbounded** between `MAX_ITERATIONS` frames; each round accumulates the entire prior `result` string.

---

## Topics to Explore

- [function] `reasons/ask.py:ask` — Traces the tool loop; the place where aggregate growth is least bounded
- [function] `reasons/llm.py:_parse_cli_json` — The JSON-vs-raw fallback that silently swallows truncation
- [file] `reasons/compact.py` — The main token-budget enforcement mechanism (budget, chars/4 heuristic, `_over_budget`)
- [function] `reasons/derive.py:parse_proposals` — Strict regex parser; failure mode when responses are cut mid-format
- [general] `api-vs-cli-cost-instrumentation` — Why `_invoke_api` skips `_record_cost` while `_invoke_openai` and CLI paths call it

---

## Beliefs

- `aggregate-prompt-requires-accumulation` — The `ask.py` tool loop (`MAX_ITERATIONS = 3`) appends each `tool_history` entry to the next round’s prompt, so aggregate size grows with loop count.
- `multi-call-flows-multiply-prompt-cost` — `ask(dual=True)` performs 3+ `invoke_model` calls, each re-billing the aggregate prompt as new `input_tokens` in `_record_cost`.
- `parse-cli-json-falls-back-to-raw-text` — `_parse_cli_json` returns raw stdout on `JSONDecodeError`, so truncated JSON is silently surfaced as prose.
- `invoke-api-skips-cost-record` — `_invoke_api` returns `response.content` without calling `_record_cost`, so `api:` and `vertex:` token usage is excluded from `_cost_tracker`.
- `compact-estimate-tokens-uses-chars-div-4` — `compact.py:estimate_tokens` uses `len(text)//4`, an approximation the `budget` guard in `_over_budget` depends on.
- `derive-parse-proposals-requires-exact-format` — `parse_proposals`’s regex requires `### DERIVE <id>\n<text>\n- Antecedents: …\n- Label: …` and silently returns zero proposals when the model output deviates or truncates.
