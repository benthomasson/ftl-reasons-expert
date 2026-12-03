---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Should all six provider prefixes produce a `by_model` entry with at least `calls` and `elapsed_seconds`, even when tokens/cost are unknown? Decide the invariant before patching

## Decision: Yes — make `by_model` a successful-invocation ledger

The clean invariant is:

> For every **successful** `invoke_model(...)` call, regardless of provider prefix, ensure `by_model[model]` exists and increment both `calls` and `elapsed_seconds`. Token and cost fields are best-effort and may stay `0` when the provider does not report usage.

That means all six namespaces should behave consistently: `claude`, `gemini`, `ollama`, `openai`, `api`, and `vertex` — including their colon forms such as `claude:sonnet`, `ollama:gemma3:4b`, `api:...`, etc.

Why this is the right invariant:

- `by_model` already has a schema with `calls` and `elapsed_seconds` (`reasons/llm.py:111-116`).
- `invoke_model()` already tries to update per-model elapsed time (`reasons/llm.py:323-326`), but only if the model entry already exists.
- Without this invariant, a call can increase global `elapsed_seconds` but not create a `by_model` entry, so the summary becomes internally inconsistent.

With this invariant, you should be able to assert:

```text
sum(by_model[m]["calls"]) == global calls
sum(by_model[m]["elapsed_seconds"]) == global elapsed_seconds
```

for successful invocations.

## Current behavior does not satisfy that invariant

Today, entries are created only by `_record_cost()` at `reasons/llm.py:111-116`. That function is called from:

- `_parse_cli_json()` for `claude` / `claude:*` and `gemini` / `gemini:*`
- `_invoke_openai()` for `openai:*`

But it is **not** called from:

- `_invoke_api()` for `api:*` and `vertex:*` — it returns `response.content` without recording anything.
- The `ollama:*` path in `invoke_model()` — it returns early after stripping thinking output, so it never reaches `_parse_cli_json()` or `_record_cost()`.

Meanwhile, `invoke_model()`’s `finally` block always increments global elapsed time (`reasons/llm.py:324`) and only increments per-model elapsed if the entry exists (`reasons/llm.py:325-326`). So `api:*`, `vertex:*`, and `ollama:*` can increase global elapsed time without increasing global `calls` or creating a `by_model` entry.

The current tests reflect the gap: `tests/test_llm.py:445-452` asserts `by_model` entries for `claude` and `gemini`, and `tests/test_llm.py:434` asserts an empty `by_model` after reset, but the provided test excerpt does not show equivalent assertions for `ollama`, `openai`, `api`, or `vertex`.

## Patch implication

Do not patch provider-by-provider blindly. First enforce “exactly one successful-call accounting point.”

A minimal approach that preserves the existing `_record_cost()` contract is:

- For `api:*` / `vertex:*`, call `_record_cost(model, 0, 0, 0.0)` after a successful `_invoke_api()` response.
- For `ollama:*`, call `_record_cost(model, 0, 0, 0.0)` after a successful subprocess response before returning.
- For CLI JSON parse fallback, consider recording `(0, 0, 0.0)` before returning raw output, because the invocation succeeded even though usage is unknown.
- Avoid double-counting if you instead centralize call accounting inside `invoke_model()`.

Also clarify failure semantics: `invoke_model()` currently increments global elapsed in `finally` even when the call raises. If the invariant is “successful calls only,” that needs a success guard or a separate attempted-call metric.

## Topics to Explore

- [file] `reasons/llm.py` — Review the full invocation/cost-tracking flow, especially `_record_cost`, `_parse_cli_json`, `_invoke_api`, `_invoke_openai`, and `invoke_model`.
- [function] `reasons/llm.py:_record_cost` — The only function that currently creates `by_model[model]` entries; confirm whether it should remain the single accounting entry point.
- [function] `reasons/llm.py:invoke_model` — Contains the provider dispatch and the `finally` block that updates global/per-model elapsed time.
- [file] `tests/test_llm.py` — Extend tests to assert `by_model` entries for `ollama:*`, `openai:*`, `api:*`, and `vertex:*`, including zero-token/zero-cost cases.
- [general] `cost-tracking-invariant` — Decide and document whether `by_model` is a token/cost ledger or a successful-call ledger; the current code mixes both models.

## Beliefs

- `by-model-entry-created-by-record-cost` — `_record_cost()` is the only function that creates `_cost_tracker["by_model"][model]` entries.
- `api-and-vertex-skip-cost-recording` — `_invoke_api()` returns response text without calling `_record_cost()`, so `api:*` and `vertex:*` currently produce no `by_model` entry.
- `ollama-skips-cost-recording` — `invoke_model()` returns `ollama:*` output before `_parse_cli_json()` or `_record_cost()` can run.
- `per-model-elapsed-requires-existing-entry` — `invoke_model()` updates `by_model[model]["elapsed_seconds"]` only when `model` already exists in `by_model`.
- `global-elapsed-updates-in-finally` — `invoke_model()` always increments global `elapsed_seconds` in `finally`, including when the invocation raises.
