---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Search for `estimate_tokens(` and `_char_count` call sites to see the actual numeric budgets used; missing in observations and essential for identifying which provider's context window the heuristic is sized for.

## Explanation

### What the two searches actually find

**`estimate_tokens(`** — one definition and two sibling implementations:

- `reasons/compact.py:13` — `def estimate_tokens(text: str) -> int:` returns `max(1, len(text) // 4)` (line 15). Classic BPE chars/4 approximation with a floor of 1.
- `reasons/pg.py:1928` — `def _estimate_tokens(text):` — a duplicated private variant inside `pg.py`.
- In both files there is also a **closure** that mirrors the same formula: `_current_tokens()` in `compact.py:73-74` and `pg.py:1939-1940` both do `return max(1, _char_count // 4)`.
- Tests at `tests/test_compact.py:12,21` pin the behavior: `estimate_tokens(text) == len(text) // 4` and empty/1-char inputs return `1`.

So the heuristic itself is not a provider-specific tokenizer; it's a universal **chars/4** approximation applied identically in `compact.py` and `pg.py`.

**`_char_count`** — no definitions (empty `char_count_definition`), meaning it's a **local variable**, not a symbol. It exists only to keep an O(1) running token count so `_current_tokens()` can avoid re-joining `lines` on every iteration:

- `compact.py:66` — `_char_count = sum(len(l) for l in lines) + len(lines) - 1`
- `compact.py:69-71` — `nonlocal _char_count` / `_char_count += 1 + len(line)`
- `compact.py:74` — `return max(1, _char_count // 4)`
- Identical block at `pg.py:1932-1940`.

### The actual numeric budget used

The concrete number is in the `compact()` signature:

```python
def compact(network, budget: int = 500, truncate: bool = True):
```

`reasons/compact.py:20-24`, documented at line 43 as *"Maximum token budget (chars/4 BPE approximation)."* So the default context budget passed into the heuristic is **500 tokens**.

How that 500 is spent:
- A footer is pre-reserved at `compact.py:64`: `footer_tokens = estimate_tokens(f"Token count: ~{budget} / {budget} budget")` — roughly `9` tokens for `budget=500`.
- Each prospective line is tested at `compact.py:77`: `_current_tokens() + estimate_tokens(line) + footer_tokens > budget`. Note the asymmetry: **committed** text uses `_current_tokens()` (running `_char_count // 4`), **prospective** lines use `estimate_tokens(line)`.
- Three sections (Nogoods → OUT → IN) fill the budget, then the trailer is appended at `compact.py:156`.

### Is it sized for a provider's context window?

No. The `numeric_token_window_candidates` search (pattern `8192|16000|32000|32768|64000|100000|128000|200000`) returned **zero matches**. There is no constant anywhere in the searched slice that expresses a Claude/Gemini/OpenAI context window. 500 tokens is a *subsection* budget — the docstring of `compact.py` explicitly frames it as content "suitable for inclusion in CLAUDE.md files or LLM context windows." The heuristic caps the belief-state excerpt, not the whole prompt.

### What is genuinely missing and blocks a firm conclusion

The user's premise ("missing in observations and essential for identifying which provider's context window the heuristic is sized for") is only **partially** satisfiable from these observations:

- **Callers of `compact()` are not in the slice.** The `estimate_tokens(` search only surfaces definitions and internal uses. Any caller that passes an explicit `budget=` (e.g. `compact(net, budget=2000)`) would be the *real* numeric budget, and that call site is not shown. You'd need to grep for `compact(`.
- **The `pg.py` enclosing function is truncated.** `pg.py:1928` shows `_estimate_tokens` but not the enclosing `def` (line numbers 1928–1943 in a large file imply a class method or nested helper). Its default budget is unknown from this slice alone.
- **No config/env override** for `budget` appears; `context_window_budget_constants` hits are all just variable names (`beliefs_context`, `sources_context`) in `ask.py`, not numeric budgets.
- **`reasons/llm.py`** (full source shown) has no budget parameter — it just passes a `prompt: str` to CLI/API. So the token-heuristic lives entirely in `compact.py` / `pg.py`.

**Bottom line:** from the observations the heuristic is sized for a **default 500-token subsection** (`compact.py:20-24`), not any provider's context window. Confirming whether callers raise that above 500 requires a new search for `compact(` call sites and the enclosing function of `pg.py:1928`.

## Topics to Explore

- [function] `reasons/compact.py:compact` — The only place `budget=500` is declared; callers of this symbol are the missing evidence for real-world budgets.
- [file] `reasons/pg.py` — Contains a duplicated `_estimate_tokens` / `_char_count` / `_over_budget` cluster at lines 1928–1943; needs the enclosing function signature.
- [file] `reasons/llm.py` — Confirms the LLM layer has no budget parameter; tokens are produced entirely upstream by `compact()`.
- [file] `tests/test_compact.py` — Pins the chars/4 invariant at lines 12–21; inspect what network sizes tests use to see if 500 is exercised.
- [general] `budget-override-search` — Grep for `compact(` and `budget=` to discover whether any caller replaces the 500 default with a larger value.

## Beliefs

- `estimate-tokens-implements-chars-over-four` — `estimate_tokens` (`reasons/compact.py:13-15`) returns `max(1, len(text) // 4)`, and `tests/test_compact.py:12,16-17` assert this exact formula.
- `compact-default-budget-is-500-tokens` — `compact()` in `reasons/compact.py:20-24` declares `budget: int = 500`, and no larger window constants appear in `numeric_token_window_candidates` (total_count: 0).
- `char-count-enables-o-1-current-tokens` — `_char_count` (`reasons/compact.py:66-71`) is incremented per appended line so `_current_tokens()` at line 74 returns `max(1, _char_count // 4)` without re-joining `lines`.
- `footer-tokens-reserved-before-content` — `footer_tokens` is pre-computed at `compact.py:64` and added to every `_over_budget` check at `compact.py:77`, preventing the trailer from overflowing the budget.
- `pg-py-duplicates-compact-heuristic` — `reasons/pg.py:1928-1943` reimplements `_estimate_tokens`, `_char_count`, and `_over_budget` identically to `compact.py`, so token-budget logic exists in two parallel copies.
