---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Official source for minute multipliers, included quotas, rounding, and overage behavior.

# Official Source for Minute Multipliers, Quotas, Rounding, and Overage Behavior

## Short answer

**There is no such source in this codebase — none of these concepts exist here.** Every search aimed at billing semantics either returned zero matches or hit substrings of unrelated words. The only billing-adjacent code is the cost tracker in `reasons/llm.py`, and it explicitly does *not* implement pricing: it records costs computed by external CLIs. If you're looking for "official" multiplier/quota/rounding/overage rules, they live outside this repo (in the Claude CLI's own accounting and the providers' published pricing), not in this code.

## The evidence, search by search

| Search | Result | What the hits actually are |
|---|---|---|
| `multiplier` | 0 matches | — |
| `quota` | 81 matches | Substring of **"quotation(s)"** — all in the quote-verification feature |
| `overage` | 8 matches | Substring of **"coverage"** — test coverage artifacts |
| `round\|ceil\|floor` | 0 matches | No rounding logic exists anywhere |
| `pricing\|billing\|per_minute\|cost_per` | 0 matches | — |
| Docs: `multiplier\|quota\|overage\|minute` | 0 matches | Not documented either |

### The "quota" hits are quotations, not quotas

All 81 matches are the letters *quota* inside *quotation*. They belong to a feature that verifies quoted text in "belief" nodes against their source files: `reasons/check_quotes.py` (see `extract_quotations` at line 131 and the module docstring at lines 1–30), its CLI surface in `reasons/cli.py` (lines 1219, 1238, 1241, and the flags at 3880–3888 including the `--min-length` default of 12), and the API wrapper in `reasons/api.py` (lines 2828–2839). This cluster has nothing to do with usage quotas, rate limits, or billing.

### The "overage" hits are coverage, not overage

All 8 matches are *overage* inside *coverage*: test tooling artifacts in `tests/conftest.py` (lines 18, 23), "Mutation path coverage" in `tests/test_dependents_integrity.py:130`, a "testing-unit-coverage" fixture node in `tests/test_build_wiki.py` (lines 40–54), and "fuller coverage" in `reasons/ask.py:406`. None is billing overage.

## What the repo *does* have: `reasons/llm.py`'s cost tracker

The nearest analog to billing logic is pure aggregation:

- A module-level `_cost_tracker` dict (`calls`, `input_tokens`, `output_tokens`, `total_cost_usd`, `elapsed_seconds`, `by_model`), guarded by `_cost_lock`.
- `_record_cost()` is the single entry point — it only accumulates; there are no thresholds, tiers, quotas, or overage branches.
- `_parse_cli_json()` is where per-call stats come from, and it's revealing:
  - **Claude:** token counts are summed from `usage` (including `cache_creation_input_tokens` and `cache_read_input_tokens`), but the dollar figure is taken verbatim as `data.get("total_cost_usd", 0.0)`. **The `claude` CLI computes the cost; this repo just records it.** That CLI is the "official source" for whatever math produced that number.
  - **Gemini:** token counts come from `stats.models[*].tokens`, and the cost is **hardcoded to `0.0`**.
- `get_cost_summary()` / `format_cost_summary()` expose the accumulated totals (e.g., `"$0.1234 | 1,234 input + 567 output tokens | 3 call(s)"`).

Crucially, the billing granularity here is **per-call / per-token**, not per-minute — consistent with the zero matches for `per_minute`, `cost_per`, and `minute` in docs.

## What's missing from these observations

- The read of `reasons/llm.py` covered lines 1–200 of 333. Lines ~200–333 presumably contain the `api:`/`vertex:`/`openai:` invocation path (the docstring references `_invoke_api()`), and I can't confirm from these observations how that path records costs. That said, since repo-wide searches for pricing terms and for `round|ceil|floor` both returned zero, we can safely conclude no local price computation or rounding exists even in the unseen portion — only the *mechanism* for recording API-path costs is unverified.
- If "minute multipliers, included quotas, rounding, overage" comes from an external plan or provider spec (telecom-style or LLM rate-limit docs), that spec is not vendored into this repo. You'd need the provider's official pricing/rate-limit documentation.

## Topics to Explore

- [file] `reasons/llm.py` — Read lines 200–333 to see `_invoke_api()` and how `api:`, `vertex:`, and `openai:` models record token counts and costs via LangChain/Langfuse.
- [function] `reasons/llm.py:_record_cost` — The single choke point for all cost data; audit every caller to confirm none computes prices locally.
- [general] `claude-cli-json-cost` — The `--output-format json` schema of the Claude CLI (`total_cost_usd`, `usage` fields), which is the actual origin of the dollar figures this repo records.
- [function] `reasons/check_quotes.py:extract_quotations` — Confirms the entire "quota" hit cluster is about text quotations, letting you rule that feature out of any billing investigation.
- [general] `token-vs-minute-billing` — This repo tracks per-call tokens; if you need per-minute semantics, they belong to an external system, and you should identify which one.

## Beliefs

- `llm-cost-is-cli-reported-not-computed` — `_parse_cli_json` in `reasons/llm.py` records `total_cost_usd` verbatim from the Claude CLI's JSON output; the repo contains no local pricing math.
- `gemini-cli-cost-recorded-as-zero` — For gemini models, `_parse_cli_json` accumulates token counts from `stats.models` but always calls `_record_cost` with a cost of `0.0`.
- `quota-search-hits-are-quotation-substrings` — All 81 "quota" matches are substrings of "quotation" in the quote-verification feature (`reasons/check_quotes.py`, `reasons/cli.py`, `reasons/api.py`); none refer to usage quotas.
- `repo-has-no-rounding-or-minute-pricing` — Repo-wide searches for `round|ceil|floor` and for `pricing|billing|per_minute|cost_per` both return zero matches.
- `cost-tracker-is-aggregation-only` — `_cost_tracker` in `reasons/llm.py` accumulates per-call stats under a threading lock and contains no quotas, tiers, thresholds, or overage logic.
