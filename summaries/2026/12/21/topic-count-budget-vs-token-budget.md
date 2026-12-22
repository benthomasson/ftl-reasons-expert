---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: There are two coexisting budgeting philosophies in this codebase; understanding which commands use which matters for LLM cost predictability.

# Two Budgeting Philosophies: Cap the Input vs. Meter the Output

This codebase splits cost control across two modules with opposite orientations:

1. **Ex-ante input budgeting** in `reasons/derive.py` — caps the size of what goes *into* a prompt before any money is spent.
2. **Ex-post cost metering** in `reasons/llm.py` — records what *came out* of each call after the fact, and never refuses to spend.

The first bounds input tokens; the second measures output tokens and dollars. **Neither bounds output tokens**, and no code in the observed modules ever throttles or refuses a call. That asymmetry is the core of the cost-predictability story.

## Philosophy 1 — Ex-ante input budgeting (`reasons/derive.py`)

`_build_beliefs_section(nodes, derived, agents=None, max_beliefs=300, ...)` (signature ~line 190 of the 697-line file) takes a `max_beliefs` parameter that the docstring literally calls "(budget)". Every belief is rendered as `` `- id`: text[:120] ``, so prompt size ≈ fixed `DERIVE_PROMPT` template + `max_beliefs` × (ID + ~120 chars) — bounded regardless of how large the belief network grows.

The budget is *spent* through three regimes:

- **Proportional-with-floors** (plain/sampled path): `agent_budget = max(5, int(max_beliefs * len(agent_beliefs) / total_all))` per agent, agents processed largest-first, then locals receive `remaining = max(5, max_beliefs - count)`. The observed window (lines 0–300) ends *exactly* at `count += len(belief_ids)` (~line 299) — the `remaining` line sits just beyond it, but `tests/test_derive_budget.py` documents it verbatim.
- **Random sampling**: `_sample_beliefs(belief_ids, budget)` (~line 170) returns a uniform random subset when over budget (docstring says "reservoir sampling," a slight misnomer — it's `random.Random().sample`, optionally seeded).
- **Clustering** (`cluster=True` / `intra_cluster=True`): the budget is handed to `reasons/cluster.py` with different allocation semantics — no per-agent proportional floors; grouping happens after selection.

Crucially, this budget has **tested invariants**. `tests/test_derive_budget.py` (282 lines, issue #23) pins: count accumulates linearly (N, not the old N² bug where `count += len(belief_ids)` sat inside the per-belief loop), `agent_shown + local_shown <= max_beliefs`, and locals always get ≥ 5. The observed code shows the *fixed* version.

One nuance: the budget is a **soft cap**. The floors (`max(5, ...)`) can push the total above `max_beliefs` — `test_floor_applies_with_large_agent_set` itself documents 19 agent + 5 local = 24 beliefs against a budget of 20.

## Philosophy 2 — Ex-post cost metering (`reasons/llm.py`)

The module docstring (lines 1–11 of 327) states the philosophy outright: *"Cost tracking: CLI models use --output-format json to capture token counts and costs."* The machinery is a process-global, lock-guarded `_cost_tracker` fed by `_record_cost()` (implying concurrent calls exist somewhere), surfaced via `reset_cost_tracker()`, `get_cost_summary()`, and `format_cost_summary()`.

The intake valve is `_parse_cli_json()` (~line 115), and its coverage is wired per-provider in `MODEL_COMMANDS` / `resolve_model_cmd`:

| Provider | JSON flag | Tokens recorded | Dollars recorded |
|---|---|---|---|
| `claude` / `claude:*` | `--output-format json` | input (incl. cache-creation + cache-read) + output | **Yes** — the CLI's own `total_cost_usd` |
| `gemini` / `gemini:*` | `-o json` | input + candidates from `stats.models` | **No — hard-coded `0.0`** |
| `ollama:*` | none | **none** | **none** — output fails JSON parse, `_record_cost` never called |
| `api:*` / `vertex:*` | n/a (LangChain) | unknown — `_invoke_api()` is in unobserved lines 200–327 | unknown |

Key properties:

- **No limits anywhere in the observed code**: no `max_tokens`, no call cap, no spend threshold, no refusal path. Claude's command is just `["claude", "-p", "--output-format", "json"]` — no token-limit flags.
- **Metering is best-effort**: `_parse_cli_json` falls back to raw output on parse failure, silently skipping `_record_cost`. And `format_cost_summary()` returns `""` when `calls == 0` — an all-ollama run prints nothing, which reads as "free" but actually means "unmetered."
- **Dollar accuracy is delegated**: for claude, cost comes from the CLI's self-reported `total_cost_usd`, so the app's figures are only as current as the local claude CLI's pricing.

## Why the split matters for cost predictability

- **Input predictability exists only where philosophy 1 applies.** Commands whose prompts route through `_build_beliefs_section` have bounded input cost regardless of network size — a 10,000-belief network and a 400-belief network produce roughly the same prompt at `max_beliefs=300`.
- **Output cost is never bounded, only measured** — and output tokens are typically the expensive side.
- **Budgets are per-invocation, not per-run.** The `round_num` and `cluster_cache` parameters imply a multi-round derive loop (in the unobserved lines 300–697), so run cost ≈ rounds × (bounded input + unbounded output).
- **Even retrospective totals are incomplete**: `format_cost_summary()`'s dollar figure covers claude CLI calls only.

| Flow | Input budgeted? | Output metered? | $ tracked? |
|---|---|---|---|
| Derive (`build_prompt` → `_build_beliefs_section`) | Yes (`max_beliefs`, default 300) | Yes, via CLI JSON | Claude only |
| Other `llm.py` callers (e.g., the "import-agent" flow credited in derive.py's docstring) | No budget evidence in observations | Same | Claude only |
| `ollama:*` | — | No | No |
| `api:*` / `vertex:*` | — | Unknown (unobserved) | Unknown |

## What the observations can't tell you (and one artifact to ignore)

**The greps in this observation set are broken — disregard them.** `grep_budget_references_in_code` reports zero matches for `[Bb]udget`, yet `reasons/derive.py` — read in the same set — contains `agent_budget`, a `budget` parameter, and "(budget)" in a docstring. Likewise the `cost` grep returns zero in a module built entirely around cost tracking. Therefore `grep_cli_for_budget_wiring` returning zero for `budget|max_|llm` is a **false zero, not evidence of absence** — do not conclude the CLI lacks budget wiring from it.

Genuinely missing:

- **The CLI entry module** — never read; command names and flag wiring can't be enumerated, so "which commands use which" can only be answered for the derive flow.
- `reasons/derive.py` **lines 300–697** — the local-beliefs `remaining` logic, the no-agent fallback, `build_prompt`, and the likely round loop.
- `reasons/llm.py` **lines 200–327** — `_invoke_api()`, subprocess execution, timeouts, and whether API providers feed usage into `_record_cost`.
- `reasons/api.py` and `reasons/cluster.py` (both exist per imports).

The safe summary: **every command building prompts through derive.py gets a bounded input and a metered output; every command calling llm.py directly gets only the meter; nothing in the observed code gets a limit.**

## Topics to Explore

- [function] `reasons/derive.py:build_prompt` — Assembles `DERIVE_PROMPT` with the budgeted beliefs section; defined in the unobserved lines 300–697, it is where philosophy 1 hands off to the llm.py invocation and where the round loop likely lives.
- [file] `reasons/llm.py` — Lines 200–327 contain `_invoke_api()` and the subprocess runner; they determine whether `api:*`/`vertex:*` providers are metered at all and whether any timeout or token limit exists.
- [general] `cli-command-wiring` — Locate the CLI entry point (not in the observations) to map command names to `max_beliefs`/`sample`/`cluster` flags; the budget-wiring grep returned a false zero, so this must be read manually.
- [file] `reasons/cluster.py` — `cluster_beliefs` / `cluster_beliefs_intra` consume the same `max_beliefs` budget but with different allocation semantics (no per-agent proportional floors), changing which beliefs spend the budget.
- [diff] `issue-23-count-inflation-fix` — The fix behind `tests/test_derive_budget.py`; reviewing it shows which budget invariants the team treats as load-bearing and how budget regressions are tested.

## Beliefs

- `derive-implements-max-beliefs-input-budget` — `_build_beliefs_section` in reasons/derive.py caps prompt contents at `max_beliefs` beliefs (default 300), truncates each belief text to 120 characters, and allocates the cap proportionally across agents with a floor of 5 per agent.
- `llm-module-meters-cost-without-limiting` — reasons/llm.py's `_cost_tracker` accumulates per-call tokens and dollars via `_record_cost`, but the observed module contains no spend, token, or call-count ceiling that blocks a call.
- `gemini-produces-zero-dollar-cost-records` — `_parse_cli_json` records `cost_usd=0.0` for gemini models (token counts only), so the dollar total in `format_cost_summary()` reflects claude CLI calls exclusively.
- `ollama-command-format-prevents-cost-capture` — `resolve_model_cmd` builds ollama commands without a JSON output flag, so their responses fail JSON parsing and never reach `_record_cost`, making ollama calls invisible to the cost tracker.
- `max-beliefs-is-soft-cap` — The `max(5, …)` floors on agent and local allocations can push total displayed beliefs above `max_beliefs`; the floor test itself yields 19 agent + 5 local = 24 beliefs against a budget of 20.
