---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Why chars/4 approximates BPE tokens and where it is known to break (code, CJK, emoji).

# Why chars/4 Approximates BPE Tokens — and Where It Breaks

## Where the heuristic lives in this codebase

Exactly one module estimates LLM tokens: `reasons/compact.py`. Don't be misled by the 193 grep hits for "token" — most refer to different concepts entirely: HuggingFace auth tokens (`reasons/hf.py:14-23`), SQLite FTS tokenizer config (`reasons/storage.py:21,78`), or belief-ID word-splitting for Jaccard similarity (`reasons/derive.py:593`). Even the CLI reports prompt size in *characters*, never tokens (`reasons/cli.py:1745`).

Within `compact.py`, the heuristic appears at every budgeting decision point:

- `estimate_tokens()` (lines 13–14) — docstring: *"Token estimate using chars/4 heuristic (standard BPE approximation)"*
- The `budget` parameter (line 32) and the 80-char node truncation (line 33)
- A running char total with the comment *"Track total chars to derive tokens in O(1) instead of rejoining"* (line 65)
- The admission gate: `_current_tokens() + estimate_tokens(line) + footer_tokens > budget` (line 77)
- The footer print with a deliberate `~`: `Token count: ~{...} / {budget}` (line 164)

## Why 4 is the right number for English

Modern LLM tokenizers (GPT-2/cl100k lineage, Claude's, Llama's SentencePiece variants) use **byte-level BPE**: start from raw bytes, greedily merge the most frequent adjacent pairs, trained on web corpora that are overwhelmingly English. Three consequences:

1. **Zipf's law favors short frequent words.** " the", " and", " is" become single tokens including their leading space — roughly 4–5 chars each.
2. **Rarer words decompose into frequent substrings/morphemes**, chunks averaging 3–4 chars.
3. Averaged over English prose, mean token length converges to ≈ 4 chars. This is OpenAI's own published rule of thumb (1 token ≈ 4 chars ≈ ¾ word) — hence "standard BPE approximation."

But 4 is an **empirical mean of a wide distribution**, not a constant. The heuristic also has a property the code depends on: it's *additive* — `estimate(a) + estimate(b) == estimate(a+b)`. Real BPE is **not** additive (merges cross string boundaries). That additivity is exactly what makes the O(1) running-total trick at line 65 and the incremental gate at line 77 work. Swap in a real tokenizer and this design breaks — you'd have to re-encode the joined text each iteration.

## Where it breaks — and in which direction

| Content class | True chars/token | chars/4 says | Error direction |
|---|---|---|---|
| English prose | ~4 | ~4 | calibrated |
| Source code | ~2.5–3.5 | 4 | **underestimates** 15–60% |
| CJK | ~0.7–1.5 | 4 | **underestimates ~3–6×** |
| Emoji / ZWJ sequences | ~0.3–1.5 | 4 | **underestimates, worst-case** |
| Whitespace runs, repetition | 6–15+ | 4 | overestimates (safe) |

**Code:** camelCase/snake_case identifiers split at every case/underscore boundary; operators, brackets, and digits tend to be individual tokens; numbers chunk in ~3-digit groups. Relevant here since `compact.py:33` truncates node text to 80 chars and belief text may embed code snippets.

**CJK — the worst common case:** a hanzi or kana is *one* Python "char" (`len()` counts code points) but typically 1–2 tokens due to sparse vocab coverage. A 400-char Chinese belief is estimated at 100 tokens but is really 300–400.

**Emoji — two failure layers:** supplementary-plane emoji count as 1 Python char but often encode to multiple tokens; ZWJ sequences (a family emoji = 7 code points) can run 5–10+ tokens against an estimate of ~2.

**Direction matters.** The gate at line 77 admits lines while the *estimated* total fits the budget. Underestimates (code, CJK, emoji) let the summary exceed the *true* budget. Since `compact.py:1` states the summary is for **context injection**, that's a real prompt-overflow risk, not cosmetic — compacting a network of CJK or Cyrillic beliefs could inject ~4× the intended tokens. (Cyrillic fails the same way; the repo handles Cyrillic docs in `tests/test_check_quotes.py:41`, but only for quote checking, never token estimation.)

## What the repo acknowledges — and what it doesn't

The code is honest about approximation in four places: the docstrings (lines 14, 32), the `~` in the footer (line 164), and the test comment at `tests/test_compact.py:109` (*"Budget is approximate (chars/4 heuristic); structural lines"* — tests assert structure, not counts). But **nowhere in the observed code is there script-specific handling or even a comment about CJK/emoji/code breakage**, and no test feeds `compact()` non-ASCII content.

Contrast the sibling mechanism: `reasons/derive.py:_build_beliefs_section` budgets by belief **count** (`max_beliefs`, floor of 5 — see `tests/test_derive_budget.py`), which is exact and immune to the chars/4 error, at the cost of ignoring text size per belief. The repo thus contains both strategies: approximate-and-cheap (`compact.py`) and exact-but-coarser (`derive.py`).

## Gaps in the observations

- **The body of `estimate_tokens` was not captured** (only signature + docstring). It's almost certainly `len(text) // 4` — line 65's O(1) trick requires linearity — but whether it divides *code points* or *UTF-8 bytes* changes the CJK error ~3×. (The repo hashes UTF-8 bytes elsewhere, e.g. `reasons/merkle.py:14`, so both regimes exist in the codebase.)
- `reasons/llm.py` itself wasn't read (only the shim `reasons_lib/llm.py`); if any exact tokenizer exists in the repo, it would be there.
- No evidence of which model/tokenizer the budget targets — chars/4 is model-agnostic by construction, but true ratios differ across cl100k, o200k, Claude, and Llama tokenizers.

## Topics to Explore

- [function] `reasons/compact.py:estimate_tokens` — Read the implementation body to confirm whether it divides code points or UTF-8 bytes by 4, and how it rounds — this determines the CJK error magnitude.
- [file] `reasons/compact.py` — The full `compact()` loop: how the running char total is maintained, how the footer is pre-estimated at line 64 versus printed at line 164, and how the 80-char truncation interacts with the budget.
- [function] `reasons/derive.py:_build_beliefs_section` — The alternative budgeting strategy: counts beliefs (`max_beliefs`, floor 5) instead of estimating tokens, sidestepping the chars/4 error entirely; `tests/test_derive_budget.py` documents its N²→N count-bug history.
- [file] `reasons/storage.py` — Contrast tokenization regimes: FTS5 `porter unicode61` (lines 21, 78) is a *search* tokenizer with its own CJK limitations, entirely unrelated to BPE cost estimation.
- [general] `exact-tokenizer-integration` — What swapping tiktoken (or an Anthropic tokenizer) in for `estimate_tokens` would cost: the additivity assumption behind `compact.py:65` breaks, and per-model calibration changes the budget's meaning.

## Beliefs

- `estimate-tokens-is-additive-in-chars` — `reasons/compact.py:estimate_tokens` maps text to tokens as a linear function of character count, which is what makes the O(1) running-total accounting at `compact.py:65` valid; a real BPE tokenizer would break this because merges cross string boundaries.
- `compact-budget-gate-uses-only-estimates` — The budget gate at `reasons/compact.py:77` compares `_current_tokens() + estimate_tokens(line) + footer_tokens` against `budget` without invoking any real tokenizer, so enforcement error equals the heuristic's error exactly.
- `chars-4-underestimates-cjk-tokens` — For CJK text, chars/4 understates true BPE token count roughly 3–6× because each ideograph is one Python character but typically 1–2 tokens, so a compacted summary of CJK beliefs can exceed its nominal token budget.
- `derive-budget-counts-beliefs-not-tokens` — `reasons/derive.py:_build_beliefs_section` budgets by belief count (`max_beliefs` with a floor of 5), not by token estimate, making derive prompts immune to the chars/4 approximation error.
- `compact-output-is-for-context-injection` — `reasons/compact.py:1` states the summary is for context injection, so token underestimation on code/CJK/emoji content translates into real prompt-size overflow risk rather than a cosmetic display error.
