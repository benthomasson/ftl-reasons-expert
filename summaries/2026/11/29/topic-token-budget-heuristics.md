---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Compare the names-only cost formula against real tokenizers and `reasons.compact`'s budget accounting to see where budgets diverge.

# Comparing names-only cost claims vs. real tokenizers vs. `compact` budget accounting

## What each side actually does

### 1. `reasons.compact` budget accounting — pure chars/4

`reasons/compact.py` uses a single hard-coded heuristic:

- `estimate_tokens(text) = max(1, len(text) // 4)` (`compact.py:13-15`, tested at `tests/test_compact.py:11-25`).
- Budget is enforced by `_over_budget(line)` = `_current_tokens() + estimate_tokens(line) + footer_tokens > budget` (`compact.py:76-77`).
- `_current_tokens()` = `_char_count // 4` where `_char_count` tracks cumulative length of every line plus the `\n` separators (`compact.py:65-74`).
- The footer is reserved up front as `footer_tokens = estimate_tokens(f"Token count: ~{budget} / {budget} budget")` (`compact.py:64`) but the *actual* footer written at the end uses `_current_tokens()` (`compact.py:164`).

So every "token" in `compact` is really *characters ÷ 4*, floored to at least 1. The unit `budget` therefore has the same meaning: a 500-token budget is actually ~2000 characters of body text.

### 2. Real tokenizers — provider-reported counts in `reasons/llm.py`

`reasons/llm.py` does not tokenize locally; it asks the provider:

- Claude CLI is invoked with `--output-format json` (`llm.py:44`) and `_parse_cli_json` reads `usage.input_tokens`, `usage.output_tokens`, `usage.cache_creation_input_tokens`, `usage.cache_read_input_tokens` (`llm.py:148-153`).
- Gemini CLI output is parsed via `stats.models[*].tokens.input/candidates` (`llm.py:137-144`).
- These flow into `_record_cost` and `_cost_tracker` (`llm.py:118-135`).

This is the only "real" token measure in the codebase — and it is only applied to LLM *responses*, never to the strings `compact` or names-only produce.

### 3. Names-only — a claim, not a measurement

`reasons/mcp_server.py:258` advertises names-only as `"bare IDs (900x compression)"`. The implementation entry point is `_format_names_only(matched_ids, neighbor_ids)` at `reasons/api.py:3434`, called from `reasons/api.py:3191-3192`:

```python
if format == "names-only":
    return _format_names_only(matched_ids, set())
```

**Gap:** the body of `_format_names_only` is not in the observations, so the actual "cost formula" behind "900x" is not visible. The only observable use is that it returns bare IDs with no context (`api.py:3190-3192` comment: "skip neighbor expansion (flat ID list, no context)").

## Where the three diverge

### Divergence A — `compact` vs. real tokenizer, on the same text

`compact` counts by `len // 4`. Real tokenizers on the same text will disagree in both directions:

| Text sample | chars | `estimate_tokens` | Real tokenizer (typical) |
|---|---|---|---|
| English prose line (`- a: Premise A`) | 14 | 3 | ~4–5 |
| Short ID `a` | 1 | 1 (via `max`) | 1 |
| Compound ID `in-003` | 6 | 1 | 2–3 (`in` `-` `003`) |
| `nogood-a-b` | 11 | 2 | 2–4 (hyphens = own tokens) |
| A 77-char truncated node text | 77 | 19 | ~18–22 |

Two structural effects matter:

1. **Short lines are cheap in `compact` but not in a real tokenizer.** A block of `- a\n- b\n- c\n` costs `max(1, 1//4) × 3 = 3` tokens in `compact`, but a real tokenizer charges a token per `-` plus a token per letter in many vocabularies — likely 6+.
2. **Section headers and truncation markers are pure overhead.** `_add_line("## OUT (retracted)")`, `... (N more OUT nodes omitted)`, `(N nodes hidden by summaries)` (`compact.py:95, 107, 158`) are all counted only for their character length, not for their token cost. In a real BPE that maps `##`, `OUT`, `(`, `retracted`, `)` to distinct tokens, headers are more expensive than `len//4` implies.

### Divergence B — footer reservation is a self-inconsistent estimate

`footer_tokens` is a *forward reservation* built from a string with two literal `"{budget}"` slots (`compact.py:64`). The real footer (`compact.py:164`) is `Token count: ~{_current_tokens()} / {budget} budget`. When `_current_tokens()` has a different digit count than `budget`, the reservation under- or over-estimates the actual footer. This is a genuine accounting bug, independent of tokenizer choice.

### Divergence C — budget overshoot from late structural lines

Look at the `_over_budget(line)` → `break` pattern in every section (`compact.py:86-90, 106-110, 152-156`):

```python
if _over_budget(line):
    remaining = len(network.nogoods) - added_nogoods
    _add_line(f"  ... ({remaining} more nogoods omitted)")
    break
```

The "omitted" line is written **after** the budget check fails — it's never re-checked. Same for `(N nodes hidden by summaries)` at line 158. The test at `tests/test_compact.py:110-121` acknowledges this explicitly:

```python
# Budget is approximate; structural lines may cause minor overshoot
assert actual_tokens < 250, f"output ({actual_tokens}) far exceeds budget 200"
```

So a 200-token budget is accepted to be ~250. That 25% overshoot is entirely structural (headers + truncation markers), even before real tokenizer drift is added.

### Divergence D — "900x" is a length ratio, not a token ratio

The `"900x compression"` claim in `reasons/mcp_server.py:258` compares default output to names-only output. Two problems:

1. **No tokenizer is involved.** No code in the observations computes this ratio, and no code compares `_format_names_only` output to `usage.input_tokens` from `llm.py`. It's a prose claim.
2. **Character compression ≠ token compression.** Compression ratios compress faster than token ratios because short strings and structural separators (commas, newlines, hyphens, brackets) still cost 1 token each even when there are very few characters. If the default format produced ~900× more characters than bare IDs for a large result set, the *token* ratio a real tokenizer reports would typically be far smaller — 50–200× — because names-only output is dominated by tokenization overhead (per-ID, per-newline) that doesn't scale with character count.

## What's missing from the observations

To finish this comparison, the following are not visible:

- The **body of `_format_names_only`** (`reasons/api.py:3434`) — the actual "names-only cost formula" cannot be read from the observations. The 72 hits for `names-only` are all *call sites*, not measurements.
- **Any test** that runs names-only output through `estimate_tokens` or a real tokenizer, or that asserts the 900x figure. `tests/test_compact.py` covers `compact` only.
- **Any benchmark wiring** connecting `_cost_tracker` (llm.py) to `compact(...)` or `_format_names_only(...)` output — i.e., a place where "real token count of a compact/names-only payload" is actually compared.
- **The exact vocabularies** in use (Claude tokenizer, Gemini tokenizer) — `llm.py` just reads provider-reported counts and never calls `tiktoken` or similar.

## Topics to Explore

- [function] `reasons/api.py:_format_names_only` — The body is not in the observations; without it, "names-only cost formula" is unverifiable and the 900× claim can't be reproduced.
- [function] `reasons/compact.py:estimate_tokens` — Central heuristic; every `compact` budget number and the footer reservation trace back to this single floor-div.
- [file] `reasons/llm.py` — The only place real tokenizer counts exist (`usage.input_tokens`, `stats.models[*].tokens`); the natural place to add ground-truth measurement of `compact`/names-only payloads.
- [file] `tests/test_compact.py` — Shows how the overshoot is tolerated today (`assert actual_tokens < 250` for a 200 budget); a good template for adding a "real tokenizer vs. estimate" regression test.
- [general] `names-only-900x-claim-provenance` — Search for where "900x" originated (benchmark, docstring, comment) to determine whether it's meant as a character ratio or a token ratio.

## Beliefs

- `compact-token-accounting-is-chars-div-four` — `reasons/compact.py:13-15` defines `estimate_tokens` as `max(1, len(text)//4)` and every budget comparison in `compact` uses it, including `_current_tokens` at `compact.py:73`.
- `compact-budget-overshoots-via-unaccounted-truncation-markers` — Lines written inside the `if _over_budget(line)` branch (`compact.py:86-90, 106-110, 152-156, 158`) are not re-checked, so the final output can exceed `budget`; the test at `tests/test_compact.py:110-121` allows up to 250 for a 200 budget.
- `compact-footer-reservation-uses-budget-not-current-tokens` — `footer_tokens` is estimated from a string containing `{budget}` twice (`compact.py:64`) while the actual footer uses `_current_tokens()` (`compact.py:164`), so the reservation and the emitted footer can disagree.
- `real-token-counts-only-arrive-via-llm-provider-json` — All genuine token numbers come from `_parse_cli_json` in `reasons/llm.py:127-155` reading Claude `usage` and Gemini `stats`; no local tokenizer is used anywhere in the observed code.
- `names-only-compression-claim-has-no-tokenizer-backing` — The "900x compression" text at `reasons/mcp_server.py:258` is prose; no observed code computes it, and no observed test asserts it.
