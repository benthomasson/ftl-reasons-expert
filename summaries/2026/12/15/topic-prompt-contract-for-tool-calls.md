---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Check the prompt builders and prompt text to determine whether one-line JSON is required or merely accidental.

# Is one-line JSON required or accidental?

## Short answer

**It depends on the code path**, and the two observable prompt builders disagree with each other:

| Path | One-line JSON | Why |
|---|---|---|
| `reasons/ask.py` tool loop | **Required** (functionally, by the parser) | Prompt says "ONLY a single JSON line" *and* `extract_tool_call` parses line-by-line |
| `reasons/ask.py` final / simple answers | **Not applicable** | These prompts ask for prose, not JSON |
| `reasons/propose_update.py` | **Not required** | Parser uses `raw_decode` and the prompt shows a pretty-printed array |

So one-line JSON is **deliberate for the ask tool-call path** (prompt and parser agree), and **not a requirement for update proposals**. It is *not* a global convention.

## Evidence from the observations

### 1. The ask tool-call path explicitly requires one line

In `reasons/ask.py`, the `ASK_PROMPT` string contains (inside `read_ask_prompt_code`):

```
- If you need more information, respond with ONLY a single JSON line
  (no other text). The system will run the tool and give you the results.
```

And `_DEFAULT_TOOLS_SECTION` shows the expected shape on one line:

```json
{"tool": "search_beliefs", "query": "search terms"}
```

Crucially, the parser agrees with the prompt. `extract_tool_call` (in `reasons/ask.py`) does:

```python
for line in text.split("\n"):
    line = line.strip()
    if not line.startswith("{"):
        continue
    try:
        obj = json.loads(line)
```

Because it calls `json.loads(line)` on *each individual line*, a pretty-printed multi-line object would never parse — the loop only feeds it one line at a time. That makes the "single JSON line" instruction **functionally load-bearing**, not stylistic.

### 2. The propose-update path does *not* require one line

In `reasons/propose_update.py`, `PROPOSE_UPDATE_PROMPT` says:

```
Return ONLY a JSON array.
...
```json
[
  {
    "id": "belief-id",
    ...
  }
]
```
```

That example is multi-line, and the parser `parse_update_proposals` uses `json.JSONDecoder.raw_decode(response, i)` starting at each `[` character. `raw_decode` happily consumes multi-line JSON, so whitespace/newlines are irrelevant here. The one-line constraint is absent by design.

### 3. The final answer is prose, not JSON

`FINAL_ASK_PROMPT` and `SIMPLE_ASK_PROMPT` end with "Write your answer now" / a rules block and never mention JSON. So the "single JSON line" language is scoped strictly to *tool requests* during the loop.

### 4. `build_prompt` in `reasons/derive.py:438`

Only the signature is visible (`def build_prompt(nodes, domain=None, topic=None, budget=300, sample=False,`). Its body is not in the observations, so we **cannot confirm** whether it requires one-line JSON. This is the main gap.

### 5. The automated searches are misleading

Both `find_prompt_references_in_reasons(_lib)` and `find_explicit_oneline_text` returned **0 matches**, yet the code visibly contains `ASK_PROMPT`, `PROPOSE_UPDATE_PROMPT`, and the literal phrase `"a single JSON line"`. That means the pattern searches were almost certainly scoped to the wrong directory, wrong file glob, or wrong matcher (e.g., filtered by a path that didn't include `reasons/ask.py`). **Do not trust the "0 matches" result** — it contradicts the raw source. The implication for the original question is that any conclusion drawn purely from those search counts is unreliable; the code text itself must be the source of truth.

## Conclusion

- **Requirement, not accident, in `reasons/ask.py`**: the prompt text and `extract_tool_call`'s line-by-line `json.loads` mutually reinforce a one-line-JSON contract for tool calls.
- **Not a requirement in `reasons/propose_update.py`**: `raw_decode` + a multi-line example make newlines irrelevant.
- The prompt builders are therefore **per-path**, and the phrase "single JSON line" should be read as "one line per tool call," not as a project-wide formatting rule.
- The remaining uncertainty is `reasons/derive.py:build_prompt` — the observations only give its signature.

## Topics to Explore

- [file] `reasons/ask.py` — Read the rest of the file (566 lines; only 300 shown) to see the tool loop that joins `build_ask_prompt` with `extract_tool_call` and confirm there are no other callers.
- [function] `reasons/ask.py:extract_tool_call` — The line-by-line `json.loads` is what makes one-line JSON mandatory; verify no fallback parser handles pretty-printed tool calls.
- [function] `reasons/derive.py:build_prompt` — Confirm whether derive's prompt also instructs JSON output and whether any downstream parser assumes one line.
- [file] `reasons/propose_update.py` — Contrast the `raw_decode` parser with `extract_tool_call` to see the two different JSON-extraction strategies in the same codebase.
- [general] `prompt-search-scoping` — Re-run the `find_prompt_references_in_reasons` / `find_explicit_oneline_text` searches with the corrected path/glob; the reported 0 matches contradict the visible source.

## Beliefs

- `ask-tool-call-requires-one-line-json` — `ASK_PROMPT` explicitly instructs "ONLY a single JSON line" for tool requests, and `extract_tool_call` only succeeds on single-line JSON.
- `extract-tool-call-parses-line-by-line` — `reasons/ask.py:extract_tool_call` iterates `text.split("\n")` and calls `json.loads` on each stripped line, so multi-line JSON tool calls are not detected.
- `propose-update-accepts-multi-line-json` — `reasons/propose_update.py:parse_update_proposals` uses `json.JSONDecoder.raw_decode` and does not require one-line JSON.
- `final-answer-is-prose-not-json` — `FINAL_ASK_PROMPT` and `SIMPLE_ASK_PROMPT` request a natural-language answer, not a JSON object.
- `pattern-search-misses-visible-strings` — The reported 0-match results for `prompt|PROMPT` and `one[- ]line` are inconsistent with `ASK_PROMPT` / `PROPOSE_UPDATE_PROMPT` text present in the files, indicating the searches were mis-scoped.
