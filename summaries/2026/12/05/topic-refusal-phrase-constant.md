---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Decide whether to hoist the duplicated refusal phrase into a single module constant to eliminate drift at the source.

## Decision: hoist it, but scope it to `reasons/ask.py` (and let tests import it)

### Where the duplication actually lives

The phrase `"I don't have enough beliefs in the network to answer this question."` is a **protocol string** — it is the exact text the prompt instructs the model to emit verbatim. It appears three times in `reasons/ask.py`, once in each prompt template:

- `ASK_PROMPT` — under the "respond EXACTLY with" rule
- `FINAL_ASK_PROMPT` — same rule
- `SIMPLE_ASK_PROMPT` — same rule

Each template currently spells it out inline as a two-line string:
```
- If the beliefs are insufficient to answer, respond EXACTLY with:
  "I don't have enough beliefs in the network to answer this question."
```

It appears **twice more** in `tests/test_ask.py:182` and `tests/test_ask.py:190`, each as a local `refusal = "..."` variable, then used as the mocked return value:

```python
refusal = "I don't have enough beliefs in the network to answer this question."
with patch("reasons.ask.invoke_model", return_value=refusal):
```

That's five copies of the same literal across two files. The template copies and the test copies are all "the same string on purpose," which is exactly the drift condition.

### Why hoisting is worth it here

1. **It's an instruction the model is told to obey verbatim.** Unlike a log message, this string is a contract: the prompt says "respond EXACTLY with" this text. If one template drifts (a typo, changing "beliefs" → "claims", dropping a word), that prompt's behavior silently diverges from the other two, and the model emits a refusal that no longer matches the other prompts.
2. **Three producers + two consumers = five places to keep in sync.** A single `REFUSAL_PHRASE` constant in `reasons/ask.py` collapses the three template copies. The tests should then `import` it (`from reasons.ask import REFUSAL_PHRASE` or `ask.REFUSAL_PHRASE`) so the mock returns the exact same bytes the prompt tells the model to produce.
3. **The templates already use `.format()`.** Adding `{refusal_phrase}` to each template and passing it through `build_ask_prompt`, `build_final_prompt`, and `build_simple_prompt` is a small, mechanical change — no f-string rework, no escaping pain.

Concretely:

```python
REFUSAL_PHRASE = "I don't have enough beliefs in the network to answer this question."
```

…then in each template body: `respond EXACTLY with:\n  "{refusal_phrase}"`, and in each builder pass `refusal_phrase=REFUSAL_PHRASE`. Tests import the constant rather than re-declaring it.

### Important caveat: do NOT unify the *other* refusal strings

The broader `find_common_refusal_phrases` scan surfaces unrelated phrases:

| File | Line | Text | Meaning |
|---|---|---|---|
| `tests/test_classify_defeaters.py` | 44 | `I cannot classify this` | different subsystem |
| `tests/test_research.py` | 348 | `I cannot decide` | different subsystem |
| `tests/test_api.py` | 868 | `Sorry, I cannot do that.` | different subsystem |
| `tests/test_classify_defeaters.py` | 148 | `I don't know` | different fixture |

These are **distinct fixtures testing distinct code paths**, not duplications of the ask refusal. Hoisting only the ask phrase is correct; cramming these into one "REFUSAL" constant would be wrong (they aren't the same protocol).

### What's missing before this becomes urgent

The observations only show `reasons/ask.py` lines 1–300 of 566. The three prompt templates are visible, but the **downstream ask pipeline (lines ~300–566)** is not. Whether a `REFUSAL_PHRASE` constant is a *correctness* fix versus a *consistency* fix depends on that remainder:

- If code compares returned LLM text against the refusal string (e.g. `if answer == REFUSAL_PHRASE`, or a `is_refusal` / `startswith` guard), then drift would actually break behavior, and hoisting is high-value.
- If nothing compares — the phrase just steers the model's wording — then hoisting is still worthwhile (prompt consistency + deduping tests), but lower urgency.

Also not visible: the test method names / assertions around `test_ask.py:182` and `:190`, i.e. whether they assert on the exact string or just presence/behavior.

### Verdict

**Hoist it.** Put `REFUSAL_PHRASE` in `reasons/ask.py`, thread it into `ASK_PROMPT`, `FINAL_ASK_PROMPT`, and `SIMPLE_ASK_PROMPT` via their `.format(...)` calls, and import it in `tests/test_ask.py` at the two local-variable sites (lines 182, 190). Don't fold in the other `I cannot…` / `I don't know` fixtures — they belong to different subsystems.

## Topics to Explore

- [file] `reasons/ask.py` — Read lines 300–566 to check whether any downstream code compares LLM output against the refusal phrase (determines how critical the constant is vs. just consistency).
- [function] `reasons/ask.py:build_ask_prompt` — The `.format()` call that would need `refusal_phrase=` threaded through, alongside `build_final_prompt` and `build_simple_prompt`.
- [file] `tests/test_ask.py` — Look at the test methods around lines 182 and 190 to see exactly what they assert on the mocked refusal.
- [general] `prompt-protocol-strings` — How other exact-match instruction strings (e.g. tool-call JSON format) are factored across templates, to apply a consistent pattern.
- [file] `tests/test_classify_defeaters.py` — Confirm the `I cannot classify this` / `I don't know` fixtures belong to an unrelated code path and must not be merged.

## Beliefs

- `refusal-phrase-appears-in-three-ask-prompts` — The literal `"I don't have enough beliefs in the network to answer this question."` appears in `ASK_PROMPT`, `FINAL_ASK_PROMPT`, and `SIMPLE_ASK_PROMPT` in `reasons/ask.py`.
- `refusal-phrase-duplicated-in-test-ask` — `tests/test_ask.py:182` and `tests/test_ask.py:190` each declare a local `refusal` variable with the same phrase used in the prompts.
- `ask-prompt-builders-use-format` — `build_ask_prompt`, `build_final_prompt`, and `build_simple_prompt` all render their templates via `str.format(...)`, so a `{refusal_phrase}` placeholder can be threaded through without rewriting the templates.
- `other-refusal-phrases-are-distinct-fixtures` — The `I cannot classify this`, `I cannot decide`, `Sorry, I cannot do that.`, and `I don't know` strings in other tests test different subsystems and are not duplicates of the ask refusal.
- `ask-module-lines-300-566-not-observed` — The observations cover only the first 300 of 566 lines of `reasons/ask.py`, so any runtime comparison against the refusal phrase is unconfirmed.
