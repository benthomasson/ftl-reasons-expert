---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Determine which tokenizer the budget is meant to approximate, since `chars/4` error depends heavily on the model vocabulary.

# Which tokenizer does `chars/4` approximate?

## Short answer

**There is no specific tokenizer named or targeted.** The code says "standard BPE approximation" (`reasons/compact.py:14`, `:32`) — a generic, provider-agnostic heuristic — not an approximation of any concrete encoding. That ambiguity is exactly why the heuristic can be wrong depending on model vocabulary.

## What the code actually does

### Where `chars/4` is used

Three call sites, all doing the same thing:

- `reasons/compact.py:15` — `estimate_tokens(text)` returns `max(1, len(text) // 4)`
- `reasons/compact.py:74` — `return max(1, _char_count // 4)` (same math, pre-computed char count)
- `reasons/pg.py:1929` and `reasons/pg.py:1940` — identical estimates

The docstring at `reasons/compact.py:14` labels it:

> "Token estimate using chars/4 heuristic (standard BPE approximation)."

and `reasons/compact.py:32` labels the budget parameter:

> "budget: Maximum token budget (chars/4 BPE approximation)"

"Standard BPE approximation" is a blanket claim — it is not a reference to `tiktoken`, `transformers`, Anthropic's tokenizer, Gemini's, or any other concrete encoding. A search for tokenizer libraries (`tiktoken|transformers|tokenizer|encoding`) in the observations returns **only** `sentence_transformers` usages in `reasons/cluster.py`, `contradictions.py`, `derive.py`, `cli.py`, and tests — that is for *embedding* models, not for counting prompt tokens. No BPE encoder is actually loaded.

### What the *real* token counts are

The true token count is whatever the provider reports back after a call:

- CLI paths (`claude`, `gemini`) are parsed in `reasons/llm.py:_parse_cli_json` from `--output-format json` / `-o json`.
- API paths (`api:`, `vertex:`, `openai:`) are handled in `_invoke_api` / `_invoke_openai`.
- Both funnel into `_record_cost(...)` and lands in `_cost_tracker["input_tokens"]` / `["output_tokens"]`.

So there are two distinct concepts in the codebase:

1. **Post-hoc actual counts** — from the provider (Claude, Gemini, OpenAI, Ollama all have their own tokenizers).
2. **Pre-prompt estimates** — from `chars/4`, used only to decide *how much prompt to build* before the call. The estimate exists so the prompt doesn't blow past a context window; it is not the number reported to the user.

That gap is the crux: the heuristic is a **proxy for whichever provider is configured at runtime**, but the code cannot know which one at estimate time — `reasons/llm.py` supports at least six model families (claude, claude:submodel, gemini, gemini:submodel, ollama:model, api:model, vertex:model, openai:model), each with a different vocabulary.

### Where the estimate comes from in `derive.py`

Worth flagging a *separate* budget concept in `reasons/derive.py`:

- `_build_beliefs_section(..., max_beliefs=300, ...)` — this is a **count of beliefs**, not a token count.
- Tests in `tests/test_derive_budget.py` (e.g. `TestCountLinearNotQuadratic::test_six_beliefs_one_agent`) assert on `_count_local_shown(output)` and `_count_agent_shown(output)` — i.e. *how many belief IDs* were included, not how many tokens.

So `chars/4` (token estimate) and `max_beliefs` (item count) are two different budgets. If someone says "the budget is meant to approximate X," they usually mean the `chars/4` side (`reasons/compact.py:15,74` and `reasons/pg.py:1929,1940`), not `max_beliefs`.

## Which tokenizer does `chars/4` best match?

Given the docstring says "BPE," the only defensible claim is that the heuristic targets **the average English-prose case common to most modern BPE vocabularies** (GPT-family `cl100k_base`, Claude, Gemini, Llama). For ASCII English at ~4 characters per token, all of those land in 3.5–4.5 chars/token, so `chars/4` is "roughly right" — but only if you stay in that regime.

Known regimes where it *doesn't* work in this codebase if you flip provider:

| Content | Provider tokenizer | `chars/4` result |
|---|---|---|
| CJK, emoji, Cyrillic | Any BPE (Claude, Gemini, tiktoken) | **Underestimates** by 2–4×; `len()` in Python counts code points, not glyphs, so emoji-heavy text is even worse |
| Code, JSON, diffs — the sort of prompt `derive.py` builds | Any BPE | **Underestimates** — short tokens (`{`, `":`, `\n`) inflate token count |
| Long English words / URLs | Any BPE | **Overestimates** slightly |
| Whitespace-padded markdown (like `_build_beliefs_section`) | Any BPE | ~Correct |

Nothing in `reasons/compact.py`, `reasons/pg.py`, `reasons/derive.py`, or the CLI wiring (`reasons/cli.py:3485`, `:3775`, `:3792`, `:3883`, `:4052`) selects a tokenizer per model. The heuristic is unconditional.

## Verdict

The `chars/4` budget approximates **"whatever BPE tokenizer the configured LLM uses, as applied to English prose"** — not a specific tokenizer. The docstring's phrasing ("standard BPE approximation") is a generic claim, and there is no code path that loads a tokenizer to validate it. The error surface is therefore vocabulary-dependent in the way the observation warns: fine for Claude/Gemini/GPT on English, off by multiples on CJK/emoji/code/JSON, and completely unable to distinguish between the configured providers.

### What's missing to answer this more precisely

- **The budget's actual numeric values at each call site.** `estimate_tokens` is a pure function in `reasons/compact.py`; we don't see who passes what budget into `truncate_to_budget` (or equivalent) and where the caller sets it. If the default is, say, 100k, then the heuristic is tuned to a ~400k-char prompt — likely meant for Claude 200k context or Gemini 1M context; if it's 8k, it may be aimed at a smaller local model via `ollama:`.
- **`_char_count`'s origin at `reasons/compact.py:74` and `reasons/pg.py:1940`.** Both call `max(1, _char_count // 4)` on a parameter rather than `len(text)` — likely the caller passes a pre-measured char count (perhaps from a DB column). We don't see the caller, so we can't tell whether the char count includes the same "4 chars per token" assumption or whether it's a different measure (e.g., UTF-8 bytes, bytes/4 is a different heuristic that would approximate tiktoken better for CJK).
- **Whether any caller switches estimators per `model`.** A search for `estimate_tokens` call sites, not just the definition, would tell us whether the intent is "one heuristic for all" (current code implies yes) or "provider-specific" (nothing suggests this).

## Topics to Explore

- [file] `reasons/compact.py` — Where `estimate_tokens` and the budget parameter live; confirm no provider switch exists and see what `_char_count` refers to at line 74.
- [function] `reasons/llm.py:_parse_cli_json` — Shows how actual input/output token counts are captured per provider (Claude vs Gemini JSON shapes), which is the ground truth the `chars/4` estimate is trying to approximate.
- [function] `reasons/derive.py:_build_beliefs_section` — The separate "belief count" budget in `max_beliefs`; useful to distinguish from the token budget so the two aren't conflated.
- [file] `tests/test_compact.py` — `test_compact.py:12` asserts `estimate_tokens(text) == len(text) // 4` directly, proving the contract is *the floor math*, not a specific tokenizer.
- [general] `budget-call-sites` — Search for `estimate_tokens(` and `_char_count` call sites to see the actual numeric budgets used; missing in observations and essential for identifying which provider's context window the heuristic is sized for.

## Beliefs

- `chars-per-token-is-hardcoded-to-four` — `reasons/compact.py:15`, `:74` and `reasons/pg.py:1929`, `:1940` all divide by exactly 4 with no configuration or per-model branch.
- `token-estimate-is-provider-agnostic` — The docstring at `reasons/compact.py:14` calls chars/4 a "standard BPE approximation," and no tokenizer library (`tiktoken`, `transformers`, provider SDKs) is imported for estimation anywhere in the observations.
- `actual-token-counts-come-from-provider-json` — `reasons/llm.py:_parse_cli_json` and `_invoke_api` extract real `input_tokens`/`output_tokens` from provider responses and record them via `_record_cost`, so the estimate and the truth are separate paths.
- `max-beliefs-is-a-count-not-a-token-budget` — `reasons/derive.py:_build_beliefs_section(max_beliefs=...)` and the assertions in `tests/test_derive_budget.py` count belief IDs (`showing N`), not tokens.
- `estimate-token-floor-prevents-zero` — `max(1, ...)` is applied at `reasons/compact.py:15`, `:74` and `reasons/pg.py:1929`, `:1940`, so the heuristic never returns 0 for empty/short text.
