---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: The actual shape of claude/gemini `--output-format json` payloads (`result`, `response`, `usage`, `stats.models.*.tokens`) that `_parse_cli_json` consumes.

# Shape of `--output-format json` payloads consumed by `_parse_cli_json`

## Where the parsing happens

`_parse_cli_json` is defined at `reasons/llm.py:123` and is called from `invoke_model` at `reasons/llm.py:320` after the subprocess exits:

```python
return _parse_cli_json(output, model)
```

The function first tries `json.loads(output)` (line 127). If that fails, or if the parsed value isn't a dict, it returns the raw string unchanged (`reasons/llm.py:128-132`). Only JSON **object** payloads are inspected.

Once a dict is obtained, the code branches on the model name:

- **Claude branch** (including `claude:<submodel>`): falls through to the default block at `reasons/llm.py:149-158`.
- **Gemini branch** (`model.startswith("gemini") or model.startswith("gemini:")`): the block at `reasons/llm.py:135-147`.

The two CLIs therefore have **completely different payload shapes**, and the parser reads different keys for each.

---

## Claude payload shape

From `reasons/llm.py:149-158`:

```python
text = data.get("result", output)
usage = data.get("usage", {})
input_tokens = (
    usage.get("input_tokens", 0)
    + usage.get("cache_creation_input_tokens", 0)
    + usage.get("cache_read_input_tokens", 0)
)
output_tokens = usage.get("output_tokens", 0)
cost_usd = data.get("total_cost_usd", 0.0)
_record_cost(model, input_tokens, output_tokens, cost_usd)
return text
```

So the shape the parser expects (and which `claude -p --output-format json` produces) is:

```json
{
  "result": "<the model's text answer>",
  "usage": {
    "input_tokens": 1234,
    "cache_creation_input_tokens": 0,
    "cache_read_input_tokens": 0,
    "output_tokens": 567
  },
  "total_cost_usd": 0.0123
}
```

Key points:

| Field | Accessed as | Default if absent | Notes |
|---|---|---|---|
| Text answer | `data["result"]` | the raw `output` string | Falls back to raw output — tests at `tests/test_llm.py:410` verify that a dict with `{"other": "data"}` still returns the raw JSON string (unchanged). |
| Input tokens | `usage.input_tokens` | `0` | Aggregated with two **cache** counters. |
| Cache-creation tokens | `usage.cache_creation_input_tokens` | `0` | Added into the recorded `input_tokens`. |
| Cache-read tokens | `usage.cache_read_input_tokens` | `0` | Added into the recorded `input_tokens`. |
| Output tokens | `usage.output_tokens` | `0` | Not aggregated with anything. |
| Cost (USD) | `data.total_cost_usd` | `0.0` | Passed straight to `_record_cost`. |

Tests at `tests/test_llm.py:346` (`claude`) and `tests/test_llm.py:366` (`claude:sonnet`) exercise this branch — the submodel string only affects the command (`resolve_model_cmd`, `reasons/llm.py:183-185`), not the parser (unless the model string starts with `gemini`).

Note in `tests/test_llm.py:57-60` (from the earlier `invoke_model` tests) the minimal fixture is `{"result": "response", "usage": {}, "total_cost_usd": 0.0}` — an empty `usage` object is fine because every access has a default.

---

## Gemini payload shape

From `reasons/llm.py:135-147`:

```python
text = data.get("response", output)
stats = data.get("stats", {})
input_tokens = 0
output_tokens = 0
for model_stats in stats.get("models", {}).values():
    tokens = model_stats.get("tokens", {})
    input_tokens += tokens.get("input", 0)
    output_tokens += tokens.get("candidates", 0)
_record_cost(model, input_tokens, output_tokens, 0.0)
return text
```

So the shape produced by `gemini --skip-trust -o json -p ""` (command from `reasons/llm.py:51`) is:

```json
{
  "response": "<the model's text answer>",
  "stats": {
    "models": {
      "gemini-2.5-flash": {
        "tokens": {
          "input": 1234,
          "candidates": 567
        }
      }
    }
  }
}
```

Key points:

| Field | Accessed as | Default if absent | Notes |
|---|---|---|---|
| Text answer | `data["response"]` | the raw `output` string | The Gemini key is `response`, **not** `result`. |
| Per-model stats | `data["stats"]["models"]` | `{}` (loop doesn't run) | A map of *model name → model_stats*. The one-key shape in tests (`tests/test_llm.py:376`) is just the single-model case; the parser sums across **all** entries via `.values()`. |
| Input tokens | `model_stats.tokens.input` | `0` | Summed across every model in `stats.models`. |
| Output tokens | `model_stats.tokens.candidates` | `0` | Gemini calls output tokens **`candidates`**, not `output_tokens`. |
| Cost | — | — | **Not read.** `_record_cost(model, ..., 0.0)` hardcodes `0.0` at `reasons/llm.py:146`. Any `total_cost_usd`-style field in a Gemini payload is silently ignored. |

Tests at `tests/test_llm.py:383` (`gemini`) and `tests/test_llm.py:396` (`gemini:flash`) verify this branch. The `gemini:` submodel string again only affects the resolved command (`reasons/llm.py:186-188`); the parser still uses the `response` / `stats.models.*.tokens` shape.

Because Gemini token fields are summed **inside** the `stats.models` loop, a payload with multiple model entries (e.g. fallback chains) still produces a single aggregated `(input, output)` pair. A payload with no `stats.models` (or empty) records zero tokens but still returns the `response` text.

---

## Fallback semantics (both models)

- `tests/test_llm.py:404` calls `_parse_cli_json("not json at all", "claude")` — `json.loads` raises `JSONDecodeError`, returned raw (`reasons/llm.py:128-129`).
- `tests/test_llm.py:410` calls `_parse_cli_json(json.dumps({"other": "data"}), "claude")` — parses to a dict but has no `result`, so `data.get("result", output)` falls back to the **raw JSON string** (not the empty string). This is why the top-level `.get(..., output)` defaults matter: the function is "unwrap this specific envelope, otherwise give me back what I got."
- `tests/test_llm.py:416` exercises a raw-input variant (`raw`).

There is **no** shape-normalization layer — Claude replies **cannot** be parsed if they only contain `response`, and Gemini replies **cannot** be parsed if they only contain `result`. The only thing that decides which envelope is used is the `model` argument, checked via `model.startswith("gemini")` at `reasons/llm.py:135`.

---

## What the observations don't show

The snippets only include lines 0–200 of `tests/test_llm.py`, so the actual fixture dicts behind lines 346, 366, 383, 396 are not shown. However, the parser at `reasons/llm.py:135-158` unambiguously defines which keys must be present, so the shapes above are derived directly from the consuming code. If you want to confirm the exact fixtures (including any extra fields like `duration_ms`), read `tests/test_llm.py` around lines 340–420.

---

## Topics to Explore

- [file] `tests/test_llm.py` — Lines ~340–420 contain the actual JSON fixture dicts passed to `_parse_cli_json` for claude, claude:sonnet, gemini, and gemini:flash; useful to confirm the exact literal shapes and any fields beyond what the parser reads.
- [function] `reasons/llm.py:_record_cost` — Accumulates the parsed token counts and cost into `_cost_tracker` / `by_model`; explains how per-call values become the summary returned by `get_cost_summary`.
- [function] `reasons/llm.py:invoke_model` — The caller at line 320; shows how the subprocess stdout is routed through `_parse_cli_json` and how non-JSON/ollama paths bypass it.
- [function] `reasons/llm.py:resolve_model_cmd` — Defines how `--output-format json` (claude, line 50) and `-o json` (gemini, line 51) are appended, and how submodel prefixes affect the command but not the parser.
- [function] `reasons/llm.py:format_cost_summary` — Renders the aggregated `input_tokens` / `output_tokens` / `total_cost_usd` derived from these payload shapes into human-readable output.

## Beliefs

- `claude-cli-payload-uses-result-and-usage` — `_parse_cli_json` extracts Claude's text from `data["result"]`, tokens from `usage.input_tokens + usage.cache_creation_input_tokens + usage.cache_read_input_tokens` and `usage.output_tokens`, and cost from `data["total_cost_usd"]`.
- `gemini-cli-payload-uses-response-and-stats-models-tokens` — `_parse_cli_json` extracts Gemini's text from `data["response"]` and sums `stats.models.<model>.tokens.input` and `stats.models.<model>.tokens.candidates` across all models in `stats.models`.
- `gemini-cost-is-hardcoded-zero` — Gemini calls are always recorded with `cost_usd=0.0` at `reasons/llm.py:146`, regardless of any cost field the payload may contain.
- `claude-input-tokens-aggregates-three-usage-fields` — The `input_tokens` recorded for a Claude call is the sum of `input_tokens`, `cache_creation_input_tokens`, and `cache_read_input_tokens` from the payload's `usage` object.
- `parse-cli-json-falls-back-to-raw-output` — Any JSON decode failure, non-dict payload, or missing top-level text field (`result` for Claude, `response` for Gemini) causes `_parse_cli_json` to return the original raw output string unchanged.
