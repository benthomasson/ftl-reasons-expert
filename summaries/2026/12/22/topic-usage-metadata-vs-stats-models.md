---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: The external Gemini GenAI JSON shape (`usageMetadata.promptTokenCount`, etc.) vs. the repo's `stats.models.*.tokens` contract; determine which field set a real binary emits.

## Verdict

The repo never touches the native Gemini GenAI response shape (`usageMetadata.promptTokenCount` / `candidatesTokenCount` / `thoughtsTokenCount`). Its **only** Gemini boundary is a subprocess of the `gemini` CLI invoked with `-o json` (`reasons/llm.py`, `MODEL_COMMANDS`, lines 48–51), and that binary emits a *session envelope* — `{"response": ..., "stats": {"models": {"<model>": {"tokens": {...}}}}}` — which is exactly what `_parse_cli_json` (lines 135–145) reads. So the field set a real binary emits at this boundary is **`stats.models.*.tokens`**; the `usageMetadata` shape lives one layer down, inside the CLI, which renames those fields. (Line numbers below are 0-indexed, matching the observation tooling's `start_line: 0` convention.)

## The two shapes live at different layers

**Layer 1 — native GenAI API/SDK response** (what `POST /v1beta/models/{model}:generateContent` or the `google-genai` SDK returns):

```json
{
  "candidates": [{"content": {"parts": [{"text": "..."}], "role": "model"}}],
  "usageMetadata": {
    "promptTokenCount": 42,
    "candidatesTokenCount": 317,
    "totalTokenCount": 359,
    "thoughtsTokenCount": 0
  }
}
```

**Layer 2 — Gemini CLI `-o json` envelope** (what the `gemini` binary prints on stdout):

```json
{
  "response": "…final text…",
  "stats": {
    "models": {
      "gemini-2.5-flash": {
        "tokens": {"input": 42, "candidates": 317, "output": 317, "thoughts": 0, "total": 359}
      }
    }
  }
}
```

(Only `input` and `candidates` are load-bearing for this repo; the other `tokens` keys shown come from the CLI's schema and are ignored by the parser.)

The structural tell that these are different layers: `usageMetadata` is **per API response, for one model**. `stats.models` is a **map keyed by model name, aggregated over a whole CLI session** (the CLI can invoke auxiliary models — summarizer etc. — and rolls them up per model). A raw `generateContent` response has no such map.

## Where the repo draws the boundary

- `reasons/llm.py` lines 48–51: `"gemini": ["gemini", "--skip-trust", "-o", "json", "-p", ""]`. The flags (`--skip-trust`, `-m`, `-o json`, `-p`) are Google's Gemini CLI flags — the "external binary" here is gemini-cli, not the API.
- `resolve_model_cmd` (def ~line 169): `gemini:<submodel>` → `["gemini", "--skip-trust", "-m", submodel, "-o", "json", "-p", ""]` (lines ~185–187).
- `invoke_model` runs it via `subprocess.run(cmd, input=prompt, capture_output=True, text=True, ...)` and routes stdout into `_parse_cli_json`.
- `pyproject.toml` (all 35 lines observed): `dependencies = []`; the extras pull in `langchain-anthropic`, `langchain-google-vertexai`, `langfuse`, `openai`. There is **no `google-genai`/`google-generativeai` dependency anywhere**, so no code path can receive `usageMetadata`. Even the `vertex:` path builds a `ChatAnthropicVertex` (Anthropic models on Vertex model garden) — Gemini's native shape can't appear there either.

## The repo's contract, as implemented

`_parse_cli_json`, Gemini branch (`reasons/llm.py`, lines 135–145):

```python
if model.startswith("gemini") or model.startswith("gemini:"):   # 135
    text = data.get("response", output)                          # 136
    stats = data.get("stats", {})                                # 137
    input_tokens = 0
    output_tokens = 0
    for model_stats in stats.get("models", {}).values():         # 140
        tokens = model_stats.get("tokens", {})                   # 141
        input_tokens += tokens.get("input", 0)                   # 142
        output_tokens += tokens.get("candidates", 0)             # 143
    _record_cost(model, input_tokens, output_tokens, 0.0)        # 144
    return text
```

What this contract implies:

- **Text comes from `response`** — a CLI-envelope concept, not `candidates[0].content.parts[...]`.
- **Only `tokens.input` and `tokens.candidates` are consumed.** Whatever else the CLI reports (`output`, `thoughts`, `total`, `tools`, `cached`) is dropped — so thinking tokens never reach the cost tracker's output count.
- **Counts are summed across every entry in `stats.models`**, confirming the multi-model session envelope.
- **Cost is hardcoded `0.0`** (line 144): the envelope has no price field, so `format_cost_summary()` (lines 86–99) never prints a dollar figure for Gemini (the `$...` part is skipped when `total_cost_usd == 0`, lines 93–94).
- Contrast the Claude branch (lines 147–153): `result` + `usage.{input_tokens, output_tokens, cache_*}` + `total_cost_usd` — a *different* CLI envelope. Each parser echoes its upstream API's vocabulary (`candidates` mirrors `candidatesTokenCount`; `usage.input_tokens` mirrors Anthropic's API), which is exactly what you'd expect if the CLI's `tokens` block is a renamed view of `usageMetadata` (`input` ← `promptTokenCount`, `candidates` ← `candidatesTokenCount`). That mapping is inference/external knowledge — it appears nowhere in the repo.

(Nit: the `or model.startswith("gemini:")` at line 135 is redundant — the first condition subsumes it.)

## So which field set does a real binary emit?

**The envelope, not `usageMetadata`.** Reasoning:

1. The only Gemini boundary is a `gemini` CLI subprocess run with `-o json`; a binary invoked that way emits its JSON output format — the envelope.
2. The parser's fields match that envelope's schema in structure, not just naming — the per-model map is meaningless for a raw API response.
3. Nothing in the repo could even receive `usageMetadata`: no SDK dependency, no HTTP call to the GenAI endpoint.

**Epistemic limit, though:** everything above establishes what the repo *expects*, not what the binary *emits*. The observations contain no capture of real `gemini` output. Every `subprocess.run` mock in the observed tests returns a **Claude-shaped** payload — e.g., `TestInvokeModel.test_invokes_subprocess` (`tests/test_llm.py`, ~line 53) feeds `{"result": "response", "usage": {}, "total_cost_usd": 0.0}` — and the observed Gemini tests only pin the *command line* (`test_resolve_gemini` ~line 28, `test_resolve_gemini_submodel` ~line 31). `tests/test_llm.py` imports `_parse_cli_json` directly (~line 13), so direct parse tests may exist in the unobserved tail (lines 300–470 of 470) — but even those would only prove the author's assumed fixture, not the binary's emission. Ground truth requires a live run (`gemini --skip-trust -o json -p "" < prompt`) or gemini-cli's source. Note also that the CLI's JSON schema is not a stable public API — version drift is a live risk for this parser.

## A caveat about the pattern-search observations

`gemini_native_shape_references` and `repo_stats_contract_references` both report **0 matches**, yet the full dump of `reasons/llm.py` plainly contains `data.get("stats", {})`, `stats.get("models", {})`, `tokens.get("input", 0)` — strings those patterns would match. Those searches were either scoped to a different corpus (docs?) or are unreliable; don't lean on them. What *is* solid: the complete 333-line `reasons/llm.py` dump contains no `usageMetadata` handling anywhere, and it's the only module that parses CLI output (`reasons_lib/llm.py` is a 3-line `from reasons.llm import *` shim).

## What happens if the shapes drift

`_parse_cli_json` is total — it never raises:

- Unparseable stdout → raw stdout returned as the response text, no stats recorded (lines 127–130).
- Missing keys → `.get()` defaults record **silent zeros** while still incrementing `calls` (line 144).
- If a binary ever emitted the native shape, `data.get("response", output)` would return the **entire JSON blob as the answer text** and tokens would record as 0 — a wrong-answer bug, not a crash.

## Topics to Explore

- [function] `reasons/llm.py:_parse_cli_json` — The single branch point where the two shapes diverge; trace both branches plus the two early-return fallbacks (lines 127–133).
- [file] `tests/test_llm.py` — The unobserved tail (lines 300–470) likely holds direct `_parse_cli_json` tests; check whether any fixture encodes the Gemini envelope and what the authors assumed it looks like.
- [general] `gemini-cli-json-schema` — The external contract: gemini-cli's `--output-format json` schema, how it derives `tokens.*` from `usageMetadata.*`, and how stable it is across CLI versions.
- [function] `reasons/llm.py:resolve_model_cmd` — How the Gemini command line is constructed; the flags that pin the boundary to the CLI rather than the API.
- [file] `pyproject.toml` — The dependency surface proving no GenAI SDK exists; the `llm`/`vertex` extras route to Anthropic, never to Gemini's API.

## Beliefs

- `gemini-parse-reads-stats-models-tokens` — The only token fields the repo consumes from Gemini output are `stats.models.<model>.tokens.input` and `stats.models.<model>.tokens.candidates` (`reasons/llm.py`, lines 135–145).
- `repo-never-parses-usage-metadata` — No code path in the repo references `usageMetadata`, `promptTokenCount`, `candidatesTokenCount`, or `thoughtsTokenCount`; the native GenAI shape never crosses any repo boundary.
- `gemini-binary-emits-cli-envelope` — A real `gemini` binary invoked by this repo (gemini-cli with `-o json`) emits the CLI envelope (`response` + `stats.models.*.tokens`), one layer above the API's `usageMetadata`.
- `gemini-cost-always-zero` — `_parse_cli_json` records `cost_usd=0.0` for every Gemini call, so `format_cost_summary()` shows token counts but never a dollar amount for Gemini usage.
- `shape-drift-causes-silent-misparse` — If the emitted JSON ever drifted to the native GenAI shape, `_parse_cli_json` would return the whole JSON blob as response text and record zero tokens without raising.
