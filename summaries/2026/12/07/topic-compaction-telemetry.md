---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Need production or test-corpus data comparing estimated tokens to provider-reported tokens before deciding on tokenizer complexity.

## Why "Need production or test-corpus data" is the right framing

The codebase currently runs on **two disconnected token-counting systems**:

1. **Estimates** used to enforce budgets in the CLI-facing summaries:
   - `reasons/compact.py:13` — `estimate_tokens(text)` returns `max(1, len(text) // 4)` (a chars/4 BPE approximation).
   - Used inside `compact()` at `reasons/compact.py:64` (footer), `:77` (`_over_budget`), and `:164` (final line).
   - `reasons/pg.py:1928` re-implements the same heuristic as `_estimate_tokens`, consumed at `:1931`, `:1943`, `:2029`.

2. **Ground truth** captured from providers:
   - CLI path: `reasons/llm.py:149-153` in `_parse_cli_json` reads `usage.input_tokens` (plus `cache_creation_input_tokens` / `cache_read_input_tokens`) and `usage.output_tokens` for Claude; the Gemini branch aggregates `stats.models[*].tokens`.
   - API path: `reasons/llm.py:269-270` reads `response.usage.input_tokens` / `output_tokens` from LangChain responses.
   - Both flow into `_record_cost` and the `_cost_tracker` dict (`reasons/llm.py:~40-60`, `:98-113`).

**The two systems never meet.** Nothing in the codebase compares `estimate_tokens(prompt)` against `usage.input_tokens` for the same prompt/response. That comparison is exactly what "production or test-corpus data" would provide, and it is the evidence needed to decide whether the chars/4 heuristic is good enough or whether a real tokenizer is justified.

### What the existing tests actually prove (and don't)

The token-related tests are **self-referential**, not accuracy tests:

- `tests/test_compact.py:12` — `assert estimate_tokens(text) == len(text) // 4` — verifies the implementation matches its own formula.
- `tests/test_compact.py:13` — `assert estimate_tokens(text) != len(text.split())` — verifies it is *not* word-count, not that it is *close to* provider truth.
- `tests/test_compact.py:16-17` — pure rounding edge cases (`""`, `"hi"`).
- `tests/test_compact.py:108` — `actual_tokens = estimate_tokens(result)` — compares estimate to a budget, again estimate-vs-estimate.

Similarly, `tests/test_llm.py:342` uses a hardcoded `{"input_tokens": 100, "output_tokens": 50}` to exercise `_record_cost`. It never pairs that 100 with any estimate on the same text, so it proves recording works, not accuracy.

### Why a corpus is required before adding tokenizer complexity

The chars/4 heuristic is well known to drift by provider and content type:

- **Claude vs Gemini vs OpenAI vs Ollama** tokenize differently (and `resolve_model_cmd` at `reasons/llm.py` supports all of them). Error will be provider-specific.
- **Code, JSON, and IDs** (e.g., belief node IDs like `agent-a:derived-1`, nogood IDs) tokenize very differently than prose. `compact()` emits lots of identifiers and punctuation (`reasons/compact.py:126` `- {node.id}: {_text(node)}{deps}...`), which is exactly where chars/4 is weakest.
- **Footer and formatting overhead** — `footer_tokens = estimate_tokens(f"Token count: ~{budget} / {budget} budget")` at `reasons/compact.py:64` — is itself only an estimate.
- **Cache tokens** — `_parse_cli_json` adds `cache_creation_input_tokens` and `cache_read_input_tokens` to `input_tokens` (`reasons/llm.py:150`). Those are provider-side accounting units, not obviously comparable to an estimate of the prompt string. This affects how you'd even define "target" for a comparison.

### What is missing to make the decision

1. **A corpus of `(prompt_or_summary, provider, provider_input_tokens)` triples.** Today `_cost_tracker` records only aggregate integers, and `reset_cost_tracker` (`reasons/llm.py`) discards them; there is no persisted text→token pairing.
2. **Bias/direction data.** Chars/4 can over- or under-estimate; whether it *overflows* the budget adversarially matters more than MAE. `compact.py:77` `_over_budget` silently drops content, so a systematic underestimate is a correctness bug in the summary, not just a cosmetic one.
3. **Per-provider breakdown.** A test on `ollama:` would be meaningless for tuning `api:` behavior; the tokens-per-char ratio for Claude vs Gemini vs `ollama:gemma3:4b` should be reported separately.
4. **Content-type breakdown.** Prose vs. code vs. ID-heavy lines. `compact()` includes both; a tokenizer decision might be "use chars/4 for prose, more precise for the IN-node section" rather than a global switch.
5. **Statistics beyond mean.** P50/P95/p99 absolute and relative error, and the fraction of outputs where the estimate underestimates by >5%. These determine whether a targeted patch (e.g., a clamp/scale factor per provider) suffices, or a full tokenizer is required.

Without those numbers, adding `tiktoken` or a provider tokenizer is speculation — it adds a dependency, a startup cost, and version drift risk (tokenizers change between model releases), for an unknown accuracy gain. The stated need is therefore correct: get the comparison data first, then size the fix (heuristic tuning vs. per-provider scaling vs. full tokenizer).

## Topics to Explore

- [file] `reasons/compact.py` — The estimator and every budget-enforcement site (`:64`, `:77`, `:164`) where estimation error silently drops content.
- [function] `reasons/llm.py:_record_cost` — Shows exactly what provider-token data is persisted, and why it can't currently be joined to an estimate.
- [function] `reasons/llm.py:_parse_cli_json` — The one place provider `usage` is parsed from CLI output; the natural hook for a comparison harness.
- [file] `tests/test_compact.py` — Confirms the current tests are self-referential (asserting the formula equals the formula), not accuracy tests.
- [general] `token-estimator-accuracy-corpus` — Design the missing harness: which prompts to sample (prose vs. ID-heavy `compact()` output), which providers to cover, and which error statistics to report.

## Beliefs

- `token-estimation-uses-chars-4-heuristic` — `estimate_tokens` (compact.py:13) and `_estimate_tokens` (pg.py:1928) both return `max(1, len(text) // 4)`.
- `token-estimation-tests-are-tautological` — `tests/test_compact.py:12` asserts `estimate_tokens(text) == len(text) // 4`, testing the implementation rather than provider agreement.
- `cost-tracker-lacks-estimate-linkage` — `_cost_tracker` stores only aggregate provider integers, not source text or estimated tokens, so offline estimate-vs-provider comparison is impossible today.
- `provider-token-extraction-is-two-pronged` — CLI tokens come from `_parse_cli_json` (llm.py:149-153) including cache counters, while API tokens come from `response.usage` (llm.py:269-270).
- `estimate-token-budget-consumed-by-compact-over-budget` — `_over_budget` (compact.py:77) uses `estimate_tokens`, so estimation bias directly controls which beliefs are omitted from the summary.
