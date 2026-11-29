---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Decide whether budget overflow risk warrants a tokenizer-backed estimator in the compaction path

## Decision

**Not warranted as a mandatory change based on the current observations.** The compaction path explicitly implements a *soft* `chars/4` token approximation, and the tests already allow overshoot. A tokenizer-backed estimator would add model-specific dependencies and compatibility costs, while the codebase supports multiple LLM providers whose tokenizers differ.

However, the overflow risk is **not zero**. It becomes material when compacted node text contains content where `chars/4` badly underestimates tokens—code, JSON, URLs, CJK text, emoji, punctuation-heavy text—or when `compact()` output is a hard context-budget boundary rather than a soft summary.

My recommendation: **keep the heuristic by default, add a safety margin and better structural-budget accounting first; make a tokenizer-backed estimator optional/model-aware only if production telemetry shows real overflow or if strict per-model context limits are required.**

## Why

### 1. The current estimator is intentionally approximate

`reasons/compact.py:13` defines:

```python
def estimate_tokens(text: str) -> int:
    """Token estimate using chars/4 heuristic (standard BPE approximation)."""
    return max(1, len(text) // 4)
```

The docstring at `reasons/compact.py:32` also says the budget is a “chars/4 BPE approximation.” So the system is not claiming exact token accounting.

The enforcement is also heuristic:

- `_current_tokens()` at `reasons/compact.py:73` uses `_char_count // 4`.
- `_over_budget()` at `reasons/compact.py:77` compares that estimate plus the next line estimate and a footer reserve against `budget`.

This is sufficient for typical English prose, where `chars/4` is often close. It is not sufficient as a hard guarantee for arbitrary belief text.

### 2. The tests already tolerate overshoot

`tests/test_compact.py:test_budget_respected_across_all_sections` uses `budget=200` and asserts:

```python
actual_tokens = estimate_tokens(result)
assert actual_tokens < 250, ...
```

That is a 25% tolerance, and it still uses the same `chars/4` estimator to measure the result. So the test does **not** validate true tokenizer overflow. It validates that the approximate budget mechanism behaves reasonably under its own approximation.

There are also direct API-shape tests:

- `tests/test_compact.py:TestEstimateTokens.test_uses_char_count_not_word_count`
- `tests/test_compact.py:TestEstimateTokens.test_long_text`

Those assert the exact `len(text)//4` formula. Replacing `estimate_tokens` with a tokenizer-backed implementation would be a behavior/API break unless handled carefully.

### 3. Some structural lines bypass `_over_budget`

The per-item checks are useful, but some lines are appended after only checking earlier content:

- Section headers are checked, but following blank lines are added unconditionally.
- Omitted-count lines such as `"  ... ({remaining} more IN nodes omitted)"` are added without calling `_over_budget`.
- The final token count line at `reasons/compact.py:164` is appended after budget enforcement.

Also, `footer_tokens` at `reasons/compact.py:64` is computed using the literal `budget` value in the placeholder string:

```python
footer_tokens = estimate_tokens(f"Token count: ~{budget} / {budget} budget")
```

That is probably conservative enough in most cases, but it is another approximation rather than a strict guarantee.

So even with an exact tokenizer, the current budget control would need tightening for hard overflow guarantees.

### 4. Multi-provider support makes a single tokenizer unreliable

`reasons/llm.py` supports CLI and API providers including Claude, Gemini, Ollama, OpenAI, Vertex, and generic API models:

- `MODEL_COMMANDS`
- `resolve_model_cmd`
- `_invoke_api`
- `_invoke_openai`

A tokenizer for one model family will not exactly match another. Using `tiktoken` as a proxy may be useful for OpenAI-like models, but it is not exact for Claude or Gemini. A true model-aware estimator would need a mapping from model to tokenizer, plus fallback behavior.

The code currently records provider-reported token counts after the call via `_parse_cli_json`, `_record_cost`, and `get_cost_summary`, but that is post-hoc telemetry. It does not help `compact()` decide pre-call how much text fits.

### 5. The risk depends on missing operational data

The observations do not include:

- actual model context window sizes used with `compact()`
- whether `compact()` output is a hard boundary or only one soft section of a larger prompt
- production overflow/truncation incidents
- content distribution of belief text
- latency/dependency constraints for adding a tokenizer
- how `api.compact` and `mcp_server.compact` call this function

Without that, a tokenizer-backed estimator is a speculative optimization. A cheaper first step is to instrument or compare estimated tokens vs provider-reported tokens and see whether real overflows happen.

## Practical recommendation

1. **Keep `estimate_tokens()` for compatibility**, but consider making its use pluggable or adding an optional conservative mode.
2. **Add a safety margin**, especially for code-like or non-English content. For example, treat the effective budget as slightly lower than the requested budget, or use `ceil(len/3)` for mixed content.
3. **Count structural lines and omission messages explicitly**, or reserve a small allowance for them.
4. **Add telemetry** comparing `estimate_tokens(compacted_output)` with provider-reported input tokens where available.
5. **Only add a tokenizer-backed estimator if required** by strict context-limit use cases; implement it as an optional model-aware strategy with a conservative fallback, not as a global replacement.

## Topics to Explore

- [file] `reasons/compact.py` — Contains the estimator, budget enforcement, footer reservation, and unchecked structural-line behavior.
- [function] `reasons/compact.py:estimate_tokens` — The current `chars/4` heuristic; changing it affects public behavior and tests.
- [function] `reasons/compact.py:_over_budget` — The central budget check, and where structural/omission-line accounting could be tightened.
- [file] `reasons/llm.py` — Multi-provider LLM support explains why one tokenizer would not exactly match all models.
- [general] `compaction-telemetry` — Need production or test-corpus data comparing estimated tokens to provider-reported tokens before deciding on tokenizer complexity.

## Beliefs

- `estimate_tokens-uses-chars-div-4` — `estimate_tokens()` returns `max(1, len(text)//4)`, not a tokenizer-derived count.
- `compact-budget-is-approximate` — `compact()` enforces an estimated token budget, and `tests/test_compact.py` allows up to 25% overshoot in its cross-section budget test.
- `compact-output-token-count-is-post-hoc` — The final `Token count:` line is appended after budget enforcement and is not rechecked against `_over_budget`.
- `compact-has-unchecked-structural-lines` — Blank lines and omitted-count messages are added without `_over_budget` checks.
- `llm-provider-tokenizers-vary` — `reasons/llm.py` supports multiple providers, so a single tokenizer-backed estimator would not exactly match every model.
