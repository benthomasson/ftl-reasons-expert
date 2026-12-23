---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Locate the model→price map (not visible in observations); its structure determines whether a version integer is feasible or whether a boolean flag is the only realistic option.

# Locating the Model→Price Map — and Why Its Shape Decides the Design

*(Line numbers below are approximate positions in the returned excerpt of `reasons/llm.py`, which starts at line 0.)*

## What this step is actually asking

Two questions are bundled together:

1. **Where do dollar figures come from?** A "model→price map" is a repo-owned structure (usually a module-level dict) mapping model identifiers to per-token prices — needed anywhere the code must convert token counts into dollars *itself*, as opposed to a provider reporting the dollar figure. The step asks you to find it because the module clearly deals in dollars (`_cost_tracker` has `total_cost_usd` at ~line 62, fed by `_record_cost` at ~line 102), yet none of the *visible* code computes dollars from prices.

2. **Why the map's structure decides "version integer vs boolean flag."** The downstream choice is what metadata to attach to cost data:
   - A **version integer** (e.g., `price_table_version: 2`) is only meaningful if there is *one static, repo-owned table* from which every cost derives. The integer identifies which revision of the table produced each figure; bump it when prices change and history stays interpretable — or recomputable from stored token counts.
   - A **boolean flag** (e.g., `priced` / `cost_is_estimated`) is the fallback when provenance is heterogeneous or external. If some costs are reported by an external tool, some are hardcoded to zero, and some are absent, there is no coherent "table revision" to point at — the only honest metadata is one bit.

## What the visible code proves about pricing provenance

`reasons/llm.py` handles four provider families. The visible 200 lines show three of them never consult a price map:

| Family | Command built by | Where its cost comes from | Local price map? |
|---|---|---|---|
| `claude`, `claude:<sub>` | `MODEL_COMMANDS` (~line 48) / `resolve_model_cmd` (~line 183) | `cost_usd = data.get("total_cost_usd", 0.0)` in `_parse_cli_json` (~line 151) — **the Claude CLI prices the call itself** | No |
| `gemini`, `gemini:<sub>` | `resolve_model_cmd` (~line 186) | Hardcoded `_record_cost(..., 0.0)` (~line 144); only token counts are parsed from `stats` | No |
| `ollama:<model>` | `resolve_model_cmd` (~line 189) | None — plain-text output fails JSON parsing, `_parse_cli_json` returns early (~lines 128–131), so `_record_cost` is never called | No |
| `api:<model>`, `vertex:<model>` (and `openai:<model>` per the raise at ~line 192) | *Not* `resolve_model_cmd` — `invoke_model` dispatches straight to `_invoke_api` (see `TestInvokeModelApiDispatch` in `tests/test_llm.py`) | **Unknown — `_invoke_api` lives in the unseen lines ~200–332** | **The only possible location** |

Supporting signals:

- The module docstring (~lines 9–10) says *"CLI models use `--output-format json` to capture token counts and costs"* — pointedly silent about API models.
- `_record_cost`'s signature is exactly `(model, input_tokens, output_tokens, cost_usd: float)` — no slot for either a version integer or a boolean. Whichever wins, this function, the `_cost_tracker` schema (~lines 58–65), and its consumers `get_cost_summary`/`format_cost_summary` all must change.
- `format_cost_summary` guards the dollar figure with `if s["total_cost_usd"] > 0` (~line 94) — the module already treats zero-cost as a *normal state*, i.e., it already lives with unpriced models.
- `_cost_tracker["elapsed_seconds"]` (~line 63) is written by no visible function — `invoke_model` (unseen) must do it, a reminder that the unseen 133 lines contain real logic, not just plumbing.

## Why the map is "not visible" — and why the empty greps prove nothing

1. **Truncation.** The read returned 200 of 333 lines. Both `invoke_model` and `_invoke_api` are imported by `tests/test_llm.py` (~lines 17–24) yet defined nowhere in the visible region — they, and any module-level constants near them, occupy lines ~200–332.

2. **The searches are demonstrable false negatives.** `find_price_references` (`price|pricing|cost`) and `find_price_map_dict_definitions` (`PRICES|_COSTS|MODEL_|...`) both returned `total_count: 0` — yet the content we can literally read contains "Reset accumulated cost/token stats." (`reset_cost_tracker` docstring, ~line 69) and `MODEL_COMMANDS` (~line 48). Whatever those greps actually searched (wrong scope, broken matching semantics), their zeros **cannot be read as "no price map exists."** Only the direct file reads are trustworthy, and they stop 60% into the file.

3. `reasons_lib/llm.py` is a 3-line `from reasons.llm import *` shim, so it can't hide a map either (and star-import wouldn't re-export underscore-private names anyway).

## Where the map must be — and the structural wrinkle that decides the question

If a map exists, it's a module-level dict in the unseen tail of `reasons/llm.py`, consulted by `_invoke_api` to price LangChain calls (LangChain's `ChatAnthropic` returns token usage, not dollars — `TestInvokeApi` only asserts on `model="claude-sonnet-4-20250514"` and `timeout`). Note the asymmetry, because it's exactly the kind of "structure" the step says is decisive:

- **CLI paths use aliases.** `resolve_model_cmd` passes submodels through verbatim: `claude:sonnet` → `--model sonnet`, `gemini:flash` → `-m flash` (tests `test_resolve_claude_submodel`, `test_resolve_gemini_submodel_short`). The concrete model is resolved *inside the CLI*, so a repo-side price map could never reliably price `claude:sonnet` — it doesn't know what "sonnet" resolves to. That's why the CLI's own `total_cost_usd` is trusted instead.
- **API paths use exact IDs.** `api:claude-sonnet-4-20250514` → `ChatAnthropic(model="claude-sonnet-4-20250514")`. Here a price map keyed by exact IDs is *structurally feasible*.

## Resolving the decision as far as the evidence allows

- **If `_invoke_api` records no cost (or records 0.0):** no map exists anywhere → heterogeneous provenance holds for *all four* families → **a version integer is incoherent; a boolean flag is the only realistic option.**
- **If `_invoke_api` computes cost from a static dict:** a version integer is feasible **but only for API-model costs** — it still can't describe claude-CLI costs (the CLI's internal table, not ours) or gemini/ollama (zero/absent by construction). A module-wide version integer remains incoherent; you'd need a per-record flag for everything else.
- **Even in the good case, the map must be homogeneous** — a flat `{exact_model_id: (input_price, output_price)}` dict versions cleanly; a partial table, fuzzy alias matching, or env-driven pricing does not.

The visible evidence (three of four families with no local pricing, unresolved aliases on CLI paths, the zero-cost guard in `format_cost_summary`) leans strongly toward "boolean flag is the only realistic option" — unless the unseen tail contains a complete, static, exact-ID-keyed price dict the feature can be scoped to.

## What's missing to close this out

1. **Lines ~200–332 of `reasons/llm.py`** — decisive. Look for a module-level dict near `_invoke_api` and any `_record_cost` call on the API path.
2. **Lines ~200–469 of `tests/test_llm.py`** — the read cuts off mid-`TestInvokeApi.test_vertex_invokes_chat_anthropic_vertex`; later tests likely show how API usage/cost is extracted and whether a price table is referenced.
3. **A correctly scoped, case-insensitive repo grep** for pricing idioms — the observed greps are unusable.
4. **The parent plan's definition** of what the version integer or flag attaches to (cost records? config? the tracker schema?) — that determines the blast radius across `_record_cost`, `get_cost_summary`, and the `by_model` sub-schema.

## Topics to Explore

- [function] `reasons/llm.py:_invoke_api` — The unseen API invocation path; the only place a repo-owned price map could be consulted, and the deciding evidence for version-integer vs boolean-flag.
- [file] `reasons/llm.py` — Read lines 200-333: contains `invoke_model` (dispatch, ollama thinking-strip, env sanitization, elapsed-time tracking) and any module-level price constants.
- [file] `tests/test_llm.py` — Lines 200-470 are truncated mid-`TestInvokeApi`; the remaining tests likely pin down usage/cost extraction for API models and any pricing assertions.
- [repo] `reasons/` — The package beyond `llm.py`; a pricing table could live in a config/constants module that the (unreliable) greps never validly surveyed.
- [general] `cost-tracker-schema` — How `_record_cost`, `_cost_tracker`, `get_cost_summary`, and `format_cost_summary` would need to change to carry either a price-table version or a provenance flag.

## Beliefs

- `cost-provenance-is-per-provider` — In `reasons/llm.py`, claude CLI costs come from the CLI's own `total_cost_usd` JSON field, gemini costs are hardcoded to 0.0, and ollama calls never reach `_record_cost`.
- `observed-greps-are-false-negatives` — The zero-match search results contradict directly visible content (e.g., `MODEL_COMMANDS` at ~line 48 matches the `MODEL_` pattern), so they cannot establish the absence of a price map.
- `api-models-bypass-resolve-model-cmd` — `invoke_model` routes `api:`/`vertex:` models straight to `_invoke_api` (default timeout 300s per tests), and `resolve_model_cmd` raises `ValueError` for them.
- `llm-py-lines-200-332-are-unobserved` — The unread tail of `reasons/llm.py` contains `invoke_model` and `_invoke_api`, the only region where a repo-owned model→price map could be consulted.
- `record-cost-lacks-provenance-field` — `_record_cost(model, input_tokens, output_tokens, cost_usd)` has no slot for a price-table version or an estimated flag; either design requires extending it and the `_cost_tracker` schema read by `get_cost_summary`/`format_cost_summary`.
