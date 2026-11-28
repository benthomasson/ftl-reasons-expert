---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Compare JSON-field, sentinel-prefix, and stop-sequence approaches for making refusals machine-detectable instead of string-matched.

# Comparing Refusal-Detection Approaches: JSON-field vs. Sentinel-prefix vs. Stop-sequence

## Context from the codebase

There is currently **no refusal-detection mechanism anywhere in the observed code**. All three observer patterns returned zero matches:

- `refus` → 0 matches
- `stop_sequences|stop=` → 0 matches
- `response_format|json_schema|json_object|sentinel|JSON_FIELD` → 0 matches

So the three approaches below are hypothetical additions. The only relevant existing patterns are the **string-matched classifier** and the **defensive JSON extractor**, both in `reasons/review.py`.

### The current "string-matched" baseline

`reasons/review.py:classify_defeat_reason` is the closest thing to what a refusal detector would replace:

```python
result = result.strip().lower()
if result in DEFEAT_REASON_TYPES:
    return result
for t in DEFEAT_REASON_TYPES:
    if t in result:
        return t
return ""
```

This has exactly the failure mode the three new approaches try to fix:
- **Case-folding + exact match** then **substring fallback**, else return `""`.
- An empty string is indistinguishable from a real failure — the caller can't tell "the model refused," "the model hallucinated an unknown type," or "the call errored."
- A model that refuses with *"I can't classify this because the categories don't apply"* just returns `""` and looks identical to a network error.

`reasons/review.py:parse_review_response` shows the codebase's existing mitigation strategy for unstructured output: `json.JSONDecoder().raw_decode` scans each `[` position until it finds a valid array. That is essentially a **delimiter-based** detector — the same conceptual shape as a sentinel-prefix, but for JSON blocks so it can extract a payload from prose-wrapped output.

---

## The three approaches, side by side

### 1. JSON-field approach

**Shape:** the prompt tells the model to emit e.g. `{"status":"ok"|"refused","payload":...}` or `{"refusal": {"code": ..., "message": ...}}`; the caller does `json.loads(...)` and branches on the field.

**What it needs from the transport:**
- JSON must be requested on the prompt *and* ideally enforced by the provider (`response_format`, `json_schema`, or `tool_choice`).
- Every provider's output path must round-trip the JSON without wrapping.

**Where the codebase fall short:**
- `reasons/llm.py:_invoke_api` builds `ChatAnthropic(...)` / `ChatAnthropicVertex(...)` and calls `llm.invoke(prompt, config=config)` with a config that contains only `callbacks` — no `response_format`, no structured-output flag.
- `reasons/llm.py:_invoke_openai` calls `client.responses.create(model=..., input=...

, timeout=...)` — no `response_format`/`text.format` argument.
- `reasons/llm.py:resolve_model_cmd` emits fixed argv:
  - `["claude", "-p", "--output-format", "json"]`
  - `["gemini", "--skip-trust", "-o", "json", "-p", ""]`
  - `["ollama", "run", model]`

  The `--output-format json` here is the CLI *envelope* format, not the model's response format. `_parse_cli_json` (line 129 `data = json.loads(output)`) parses `{"result": ..., "usage": ...}` — the envelope, not the content. On parse failure it returns raw output verbatim, silently.

**Pros:** strongest semantics — validated schema, carries reason codes, extensible metadata, and the field is never confusable with user content.
**Cons:** requires per-provider plumbing in three places (`_invoke_api`, `_invoke_openai`, and each CLI invocation which currently has no schema flag). Ollama path has no `--format json` equivalent in `resolve_model_cmd`. Fails closed (parse error) so a refusal and a malformed response both need disambiguation.

**Best analog in current code:** `parse_review_response` in `reasons/review.py` is already parsing a JSON array from prose, so a top-level `{"refused": ...}` object could be scanned with the same `raw_decode` loop.

---

### 2. Sentinel-prefix approach

**Shape:** prompt tells the model `If you cannot answer, begin your response with RESULT:REFUSED`. Caller checks `output.lstrip().startswith("REFUSAL::")` or scans for the sentinel.

**What it needs from the transport:**
- Only that `invoke_model` returns the model's raw text — which it already does for every provider.
- You can layer it in `invoke_model` as a post-processing step, exactly where the ollama "Thinking..." stripping already lives (the `if model.startswith("ollama:") and "Thinking...\n" in output:` block just above the `_parse_cli_json` return).

**Where the codebase helps:**
- `invoke_model` at the end of `reasons/llm.py` is already the single choke point that every caller goes through. A sentinel check there is a ~10-line change.
- The ollama thinking-marker strip is the exact precedent: it's a fragile string check on model output, already acknowledged as such by the inline comment *"Fragile: ollama thinking markers may change across versions."* A sentinel would replace one fuzzy string match with one exact string match on a token the prompt asked for by name.

**Pros:** zero provider changes, works via prompt engineering alone, has a canonical token rather than free-text wording.
**Cons:** the model may leak the sentinel into legitimate content (e.g., if the task itself is "write about refusal markers"). Also still ambiguity if the sentinel is truncated or reformatted.

**Best analog in current code:** the ollama "Thinking..." strip just below `subprocess.run`'s success branch.

---

### 3. Stop-sequence approach

**Shape:** pass `stop_sequences=["</refusal>"]` (or similar) to the API so generation halts on the marker; then use the *presence/absence* of separate content before the stop to detect refusal.

**What it needs from the transport:**
- Every provider to expose a stop-sequence parameter. This is provider-specific: OpenAI Responses API, Anthropic Messages API, Gemini, and both CLI wrappers all have different flags (or none).
- Recognition that most APIs **exclude** the matched stop sequence from the returned text and expose only a finish_reason — which means "stopped at sequence A" vs "stopped at sequence B" is not a reliable detection signal unless you know which sequence was passed and the caller is willing to infer.

**Where the codebase fails hard:**
- `resolve_model_cmd` has no way to inject provider CLI flags for stop sequences; every argv is hard-coded. Adding one means editing `MODEL_COMMANDS` *and* each branch of the `claude:` / `gemini:` / `ollama:` handlers.
- `_invoke_api` passes `config={}` (or `{"callbacks": [...]}`) and never `stop=` — LangChain's `ChatAnthropic` does accept `stop=`, but nothing in `_invoke_api`'s current signature surfaces it.
- The ollama path never even reaches `_parse_cli_json` (it returns raw `output` early), so there is no shared transport wrapper to add `stop_sequences` to.

**Pros:** the only approach that can *guarantee* truncation — useful if you want refusals to be short and never leak explanation text into a downstream consumer.
**Cons:** worst hit on detection accuracy (it tells you *where* generation stopped, not *why*); worst hit on portability (three separate transports to modify); and on the codebase's current structure it requires touching `resolve_model_cmd`, `_invoke_api`, `_invoke_openai`, and the ollama branch of `invoke_model` — the most invasive option.

**Best analog in current code:** the ollama `.split("...done thinking.\n", 1)` — a marker-based truncation, which is the same primitive as a stop sequence applied post-hoc.

---

## Comparison matrix

| Dimension | JSON-field | Sentinel-prefix | Stop-sequence |
|---|---|---|---|
| Provider coverage today | Low (no `response_format` wired) | High (works via prompt + `invoke_model` post-processing) | Low (no stop plumbing in any transport) |
| Detection certainty | High — schema-validated field | Medium — exact token, but false positives on echo | Low — only finish_reason, no semantic intent |
| Failure mode | Fails closed (parse error) | Fails open if model leaks token | Fails silently (no distinguishability) |
| Implementation surface | `_invoke_api`, `_invoke_openai`, all CLI cmds | `invoke_model` only | `resolve_model_cmd`, `_invoke_api`, `_invoke_openai`, ollama branch |
| Extensible (reason codes, metadata) | Yes | No | No |
| Matches existing codebase idiom | Partially (`parse_review_response` already scans JSON) | Yes (`Thinking...`-strip precedent) | No precedent |

**Recommendation that follows from the code:** if you're adding refusal detection *now*, do **sentinel-prefix in `invoke_model`** first — it's the only one that doesn't require changing transport configuration across three provider families, and it mirrors the existing ollama-marker-strip. Then layer the **JSON-field** approach when you're willing to plumb `response_format` through `_invoke_api`/`_invoke_openai` and add a schema flag to the CLIs. **Stop-sequence** is orthogonal to the other two (it controls truncation, not classification) and should be considered a companion to the sentinel approach rather than an alternative.

---

## What's missing from these observations

- The full call sites of `invoke_model` — `reasons/review.py` is one, but `reasons/contradictions.py:parse_contradiction_response` and `reasons/derive.py:parse_proposals` (both listed in the JSON-helper matches) are other prompt-parsing sites that may need the same treatment.
- Whether the pinned LangChain / Anthropic / OpenAI SDK versions support structured output at all.
- Whether `claude`, `gemini`, and `ollama` CLIs have any stop-sequence or schema flags — `resolve_model_cmd` shows none are used today, but that's not the same as unavailable.
- The tests for `parse_review_response` and `classify_defeat_reason` — not in the excerpt, so we don't know which failure modes they already pin down.
- Any actual refusal examples in prompts — without seeing where the model is asked security-relevant questions (contradiction detection, belief review, derivation), the priority ordering of these approaches is partly speculative.

---

## Topics to Explore

- [file] `reasons/contradictions.py` — `parse_contradiction_response` at line 70 is the other JSON-in-prose parser; understanding whether it uses the same `raw_decode` strategy as `parse_review_response` tells you whether JSON-field detection is applicable everywhere or only in `review.py`.
- [file] `reasons/derive.py` — `parse_proposals` at line 377 is a third parser; three parsers with different robustness suggests the refusal contract should be extracted into a shared helper.
- [function] `reasons/llm.py:invoke_model` — the single choke point for all provider calls; any post-processing refusal detector belongs here, and it's the cheapest place to add a sentinel check.
- [general] `provider-transport-capabilities` — whether each of `claude`/`gemini`/`ollama` CLIs and the LangChain/OpenAI adapters support `response_format`/`stop` flags; without this, the comparison is asymmetric in cost.
- [diff] `refusal-detection-sentinel-vs-json-field` — a concrete design diff showing the minimum change to add either approach; useful for making the trade-off concrete before committing to one.

---

## Beliefs

- `llm-invoke-model-is-single-choke-point` — Every provider path in `reasons/llm.py` (CLI subprocess, LangChain API, OpenAI Responses API, Ollama) returns through `invoke_model` as a plain `str`, making it the only place a sentinel-prefix detector could be added uniformly.
- `no-structured-output-plumbing-exists` — `_invoke_api` passes only `{"callbacks": [...]}` as config and `_invoke_openai` passes no `response_format`, so JSON-field detection is currently unimplementable without transport changes.
- `no-stop-sequence-plumbing-exists` — `resolve_model_cmd` emits fixed argv with no `stop`-style flags, and `_invoke_api`/`_invoke_openai` pass no stop parameter, so stop-sequence detection requires edits in four separate places.
- `string-matched-classifier-is-fragile-baseline` — `reasons/review.py:classify_defeat_reason` falls back to substring matching and returns `""` on failure, which is the exact failure mode the three approaches are meant to eliminate.
- `parse-review-response-implements-json-delimiter-scan` — `reasons/review.py:parse_review_response` uses `json.JSONDecoder().raw_decode` at each `[` position, the closest existing analog to a delimiter-based detection primitive.
- `ollama-thinking-strip-is-fragile-precedent` — The inline comment in `invoke_model` explicitly labels the ollama `"Thinking...\n"` strip as fragile, which is the same class of string-matching a sentinel-prefix would replace with a prompt-specified canonical token.
