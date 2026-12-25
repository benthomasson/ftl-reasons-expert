---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: The missing measurement definition: what counts as “intent,” what tokens are dropped, and whether the metric is token-based, character-based, or semantic.

# The Missing Measurement: What the Code Actually Defines (and Doesn't)

**Short answer:** the metric the question presupposes doesn't exist. "Intent" appears **zero times** in code or docs, and a probe for `metric|measurement|fidelity|compress` also returned zero matches. What *does* exist is a **character-based size budget** (`len(text) // 4`, reported as "tokens") enforced by dropping **whole node entries** — never individual tokens — in a `compact()` summarizer. Details below.

| Question | Answer from the code |
|---|---|
| What counts as "intent"? | **Nothing** — zero occurrences of the term anywhere |
| What tokens are dropped? | **No tokens are dropped** — whole node entries are omitted, plus optional character-level truncation of node text |
| Token-, character-, or semantic-based? | **Character-based** (`chars ÷ 4`) wearing a "token" label; explicitly not word-based, and not semantic |

## 1. "Intent" is undefined — that's the finding

Both `find_intent_in_code` and `find_intent_in_docs` returned `total_count: 0`. The broader probe for measurement vocabulary (`metric|measurement|fidelity|compress`) also returned zero — which is itself telling: this codebase's own vocabulary is **"compact"** and **"budget"**, not "compress" or "fidelity" (which is why the regex missed `compact.py` entirely). There is no definition of intent, no operationalization, and no fidelity target. Any claim that the summarizer "preserves intent" is currently untestable against this repo; if a spec defines it, it lives outside the codebase.

## 2. The "drop" hits are red herrings; dropping is node-granular, not token-granular

All six `drop` matches are in unrelated domains: stale line-hash invalidation (`reasons/check_stale.py:123`), search-term relaxation in the API (`reasons/api.py:3186`), nogood filtering, short-quote removal, and wiki rebuild behavior — none drop tokens during summarization.

The only token-budgeted dropping lives in `compact()` in `reasons/compact.py` (note: `reasons_lib/compact.py` is just a 3-line re-export shim for it):

- **Line-granular admission control** at `reasons/compact.py:77`: a candidate line is included only if `_current_tokens() + estimate_tokens(line) + footer_tokens > budget` is false. Lines are admitted or skipped whole — there is no partial admission and no token-level pruning.
- **Section-level omission markers**: once a section's budget is exhausted, `compact()` emits "more IN nodes omitted", "more OUT nodes omitted", or "more nogoods omitted" (pinned by `test_budget_limits_in_nodes`, `test_budget_limits_out_nodes`, `test_budget_limits_nogoods` in `tests/test_compact.py`).
- **Drop priority = dependency importance**: `test_most_depended_on_first` asserts a node with 1 dependent prints before a node with 0 dependents — so when the budget runs out, low-dependency nodes are the ones dropped first.
- **Separate character-level truncation**: with `truncate=True`, long node text is cut and suffixed with `...` (`test_truncates_long_text` vs. `test_no_truncate`). Even this is a character cut, not a token cut.

So the unit of "dropping" is the **whole node entry** (one line), selected by dependent count, under a size ceiling.

## 3. The metric is character-based in a token costume

`reasons/compact.py:13` defines `estimate_tokens`, and the docstring at line 32 admits the approximation: *"chars/4 BPE approximation."*

- `tests/test_compact.py:test_uses_char_count_not_word_count` pins it explicitly: `estimate_tokens(text) == len(text) // 4` and `!= len(text.split())`.
- A floor of 1 token exists (`test_minimum_one_token`: `""` and `"hi"` both estimate to 1).
- The implementation comment at `reasons/compact.py:65` — *"Track total chars to derive tokens in O(1) instead of rejoining"* — confirms the underlying bookkeeping is raw character counting.
- **The output measures itself**: line 164 appends `Token count: ~{_current_tokens()} / {budget} budget`, and even the footer's own cost is pre-estimated from a formatted string (line 64). Since the yardstick and the measured thing are the same heuristic, this is a *size report*, not an independent fidelity check.
- **The budget is approximate**: `test_budget_respected_across_all_sections` tolerates up to ~250 estimated tokens against a 200 budget, with a comment noting headers and omission messages cause minor overshoot.

**Nothing is semantic.** No embeddings, no similarity scoring anywhere in the compaction path. The nearest thing to "semantic" machinery in the repo is `reasons/derive.py:593` (`_tokenize_id`, "Split a belief ID into a set of lowercase tokens") feeding `_jaccard` at line 615 — but that's *lexical* set-overlap used for matching proposals to existing beliefs, a different feature entirely. (The `token` matches in `reasons/hf.py` are HuggingFace auth credentials — pure grep noise.)

## 4. What the observations cannot answer

- **The implementation body of `reasons/compact.py` was never read** — we have only the shim (`reasons_lib/compact.py`), the tests, and grep snippets from lines 13–164. Section budget allocation, the truncation cutoff length, and the exact drop-ordering code are *inferred from tests*, not seen in source.
- **No definition of "intent" exists to explain.** There's nothing to paraphrase; the concept is absent.
- **No fidelity metric exists**: nothing compares `compact(net)` output against the full network to quantify information loss. The only measurement anywhere is the self-reported token count.

## Topics to Explore

- [file] `reasons/compact.py` — The real implementation was never read; lines 13–164 hold the actual admission, ordering, section-budget, and truncation logic that constitutes the de facto drop policy.
- [function] `reasons/compact.py:compact` — The budgeted belief-state summarizer; how it splits the budget across IN/OUT/nogood sections determines what survives.
- [function] `reasons/derive.py:_tokenize_id` — The only tokenization-for-similarity code in the repo; compare its Jaccard matching (line 615) with the chars/4 heuristic to see two different notions of "token."
- [file] `reasons/api.py` — Around line 3186, "Progressive relaxation: drop terms until we find results" is a second, unrelated drop semantics (search terms) worth disentangling from compaction drops.
- [general] `intent-metric-provenance` — Trace where "intent" and any fidelity requirement originate (design docs, issues, external specs), since the repo contains zero occurrences of the term.

## Beliefs

- `estimate-tokens-approximates-bpe-with-chars-div-4` — `estimate_tokens(text)` returns `len(text) // 4` with a floor of 1; it is a character-count heuristic, never a real tokenizer or word count.
- `compact-drops-whole-nodes-not-tokens` — Under budget pressure, `compact()` omits entire node entries (emitting "more IN nodes omitted" markers) rather than pruning tokens from individual entries.
- `compact-orders-nodes-by-dependent-count` — `compact()` lists most-depended-on nodes first, so low-dependency nodes are the ones dropped when the budget runs out.
- `compact-budget-is-approximate` — The line-admission check at `reasons/compact.py:77` permits minor overshoot; tests tolerate ~250 estimated tokens against a 200 budget because headers and omission messages aren't free.
- `intent-term-has-zero-codebase-occurrences` — The strings "intent" and "metric|measurement|fidelity|compress" match nothing in code or docs, so no intent-preservation metric exists in this repo.
