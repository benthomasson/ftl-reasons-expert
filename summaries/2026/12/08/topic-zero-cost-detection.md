---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Adding an `unpriced: true` flag or a non-zero `pricing_version` so `0.0` is disambiguated from a free call.

# Disambiguating `0.0` cost: an `unpriced` flag vs. a non-zero `pricing_version`

## The problem

Cost tracking in `reasons/llm.py` is a module-level `_cost_tracker` dict. It is initialized/zeroed at several points:

| Location | What it does |
|---|---|
| `reasons/llm.py:63` | Default dict containing `"total_cost_usd": 0.0` |
| `reasons/llm.py:75-76` | Assigns `_cost_tracker["total_cost_usd"] = 0.0` and `elapsed_seconds = 0.0` |
| `reasons/llm.py:114` | Returns a summary containing `"total_cost_usd": 0.0, "elapsed_seconds": 0.0` |
| `reasons/llm.py:145` | `_record_cost(model, input_tokens, output_tokens, 0.0)` — fallback when the model has no pricing entry |
| `reasons/llm.py:152` | `cost_usd = data.get("total_cost_usd", 0.0)` — default when subprocess JSON omits the field |
| `reasons/llm.py:271` | A second `_record_cost(..., 0.0)` fallback |

The upshot: `total_cost_usd == 0.0` in a summary is **overloaded**. It can mean any of:

1. **genuinely free** — a free-tier/local model that was priced at `0.0`. The tests already exercise this path: `_record_cost("gemini", 80, 40, 0.0)` at `tests/test_llm.py:447` and again at `:466`.
2. **unpriced** — the model isn't in the pricing table and `_record_cost` was called with a hard-coded `0.0` at `reasons/llm.py:145` or `:271`.
3. **no calls yet** — the tracker was freshly reset (`reasons/llm.py:114`; asserted at `tests/test_llm.py:388` and `:433`).
4. **field missing** — the subprocess output lacked `total_cost_usd` (`reasons/llm.py:152`).

A consumer that budgets on `total_cost_usd` (or reports spend) cannot distinguish (1) from (2). That silently under-reports cost whenever a model is missing from the price table.

## What the proposed change does

Add a discriminator to the cost summary:

- **`unpriced: true`** (or `unpriced_models: [...]`) — a boolean/list set whenever `_record_cost` is reached via the fallback path (`reasons/llm.py:145`, `:271`). Minimal shape, easy to consume.
- **Non-zero `pricing_version`** — a version integer bumped when a pricing table was applied; `0` means "pricing was not resolved for this call." More extensible (supports swapping tables, cache-busting, per-model versioning) but needs a version registry and a place to store the table's version.

Either way, the change is localized to `reasons/llm.py` — **not** `reasons_lib/llm.py`, which is just a back-compat shim (`from reasons.llm import *`, per `inspect_llm_module`).

## Where the change lands

1. **Tracker init/reset** — extend the dicts at `reasons/llm.py:63`, `:75-76`, and the summary at `:114` with `unpriced` (or `pricing_version`).
2. **`_record_cost` signature** — the two fallback call sites at `:145` and `:271` pass a raw `0.0` with no signal that pricing was unresolved. Either add a `priced: bool`/`pricing_version: int` parameter, or move the lookup earlier and pass `None` for unresolved vs. `0.0` for a genuinely free model.
3. **`data.get("total_cost_usd", 0.0)` at `:152`** — decide whether a missing subprocess field is "unpriced" or a separate error case; it's a distinct zero from the lookup fallbacks.
4. **Tests** — `tests/test_llm.py:388`, `:433`, `:447`, `:466` assert `total_cost_usd == 0.0` today. The free-model tests (`:447`, `:466`) should end up with `unpriced == False`; the reset tests (`:388`, `:433`) are about "no calls yet," not "free."

## What the observations don't cover

- `find_pricing_and_cost_code` reports 0 matches for the pattern `pricing|price|cost`, yet `find_zero_cost_ambiguity_checks` finds `total_cost_usd` (which obviously contains `cost`). That contradiction means the first search's scope was wrong (likely filename-only or a restricted path). **The list of `total_cost_usd` touch-points above may not be exhaustive**; run a real `grep -rn "total_cost_usd\|_record_cost"` before editing.
- There are **zero matches for `unpriced` or `pricing_version`**, so this is a net-new schema — no existing producer/consumer to migrate.
- We don't know who consumes the summary dict (CLI output, API response, `reasons.derive` prompt stats). If any consumer treats `0.0` as "free" today, adding `unpriced` to the producer without updating that consumer just moves the ambiguity downstream.
- The full `reasons/llm.py` body wasn't inspected (only line fragments), so the exact price-lookup function name and whether the table is a constant dict vs. an imported module is unknown.

## Topics to Explore

- [file] `reasons/llm.py` — Full module; contains `_cost_tracker`, the reset/summary path at lines 63/75/114, and both `_record_cost(..., 0.0)` fallbacks at 145 and 271 that need the discriminator.
- [function] `reasons/llm.py:_record_cost` — Currently takes a raw cost and is called with `0.0` from two "model not priced" branches; this is where `priced`/`pricing_version` must be threaded through.
- [general] `cost-summary-consumers` — Grep `total_cost_usd` outside `reasons/llm.py` (CLI, API, `reasons.derive`) to find every consumer that must learn to respect `unpriced`.
- [general] `pricing-table-lookup` — Locate the model→price map (not visible in observations); its structure determines whether a version integer is feasible or whether a boolean flag is the only realistic option.
- [file] `tests/test_llm.py` — Lines 427-466 already record `0.0` for gemini; these become the canonical "priced-free vs. unpriced" assertions after the change.

## Beliefs

- `cost-tracker-is-module-scoped` — `_cost_tracker` is a module-level dict in `reasons/llm.py` mutated at lines 75-76 and reset to `0.0` by the summary path at line 114.
- `unpriced-fallback-uses-zero-cost` — `_record_cost` is called with a hard-coded `0.0` at `reasons/llm.py:145` and `:271` when the model cannot be priced, making those calls indistinguishable from a genuinely free model.
- `total-cost-usd-is-overloaded` — `total_cost_usd` is assigned `0.0` in at least four distinct situations (init line 63, reset lines 75/114, unpriced `_record_cost` fallbacks 145/271, and missing subprocess field at 152), so a bare `0.0` cannot distinguish free from unpriced.
- `reasons-lib-llm-is-a-shim` — `reasons_lib/llm.py` only re-exports `reasons.llm` and contains no cost logic; all changes belong in `reasons/llm.py`.
- `no-unpriced-flag-exists` — Searches for `unpriced` and `pricing_version` returned zero matches, confirming the discriminator is net-new rather than a modification of existing schema.
