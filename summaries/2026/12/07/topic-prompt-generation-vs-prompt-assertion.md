---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Consider generating the prompt’s allowed-type block from `DEFEAT_REASON_TYPES` instead of maintaining two manual lists.

# Generating the allowed-type block from `DEFEAT_REASON_TYPES`

## The observation in context

The change being considered is: **stop maintaining two hand-written copies of the same taxonomy — one as a Python constant, one as prose inside the LLM prompt — and instead derive the prompt block from the constant.**

The relevant pieces from `reasons/review.py`:

- `DEFEAT_REASON_TYPES = [` at **line 85** — the canonical list of valid labels.
- `CLASSIFY_DEFEAT_REASON_PROMPT = """\` at **line 95** — the prompt sent to the LLM asking it to pick one of those labels.
- `prompt = CLASSIFY_DEFEAT_REASON_PROMPT.format(` at **line 120** — the template is already formatted, so there is already a placeholder mechanism in place.
- `if result in DEFEAT_REASON_TYPES:` at **line 130** — the *post-hoc* validator that the LLM output must match.
- `for t in DEFEAT_REASON_TYPES:` at **line 132** — likely used to build an error message or fallback.

The concern is that the *same* seven strings are written out twice: once as Python list items, and again as a human-readable "Allowed types:" block inside the triple-quoted prompt at line 95. Adding a new defeat reason therefore requires two synchronized edits, and forgetting the prompt side means the LLM is told a narrower taxonomy than the validator will accept — a silent, hard-to-test drift.

The anti-pattern is visible elsewhere in the codebase too: `reasons/propose_update.py` defines `FAILURE_MODES` (a set) at module top, then repeats each mode name **plus a one-line description** verbatim inside `PROPOSE_UPDATE_PROMPT`. Same for `BASES`. So this is a pattern that has already spread, which is probably why the "should we derive it?" question came up.

## Why deriving is mechanically feasible here

`CLASSIFY_DEFEAT_REASON_PROMPT.format(...)` at line 120 already proves the template supports a placeholder. If that placeholder is currently a raw copy of the types (e.g. `{allowed_types}` filled with a hand-written string), switching to:

```python
allowed = "\n".join(f"- {t}" for t in DEFEAT_REASON_TYPES)
prompt = CLASSIFY_DEFEAT_REASON_PROMPT.format(
    allowed_types=allowed,
    ...
)
```

removes the duplication with zero new infrastructure — one constant, one derivation site, one prompt.

## The non-trivial catch: descriptions

`FAILURE_MODES` and `BASES` in `propose_update.py` are *bare sets* of names. Their prompt counterparts are not bare names — each is followed by a short definition ("smuggled-premise: unstated assumption baked into the claim", etc.). If you naively generate the prompt block from the set, you drop the descriptions and *degrade* the prompt.

That means a pure `list[str]` → prompt derivation is only safe when the prompt block is a bare bullet list. If (as in `propose_update.py`) the block contains per-type explanations, the correct refactor is to store the taxonomy as `dict[str, str]` (name → description) and derive **both** the validation set (`dict.keys()`) and the prompt text from that dict. Otherwise keep the current two lists but add a test asserting the prompt contains every member of the constant.

Also relevant: the test at `tests/test_classify_defeaters.py:160` (`assert len(DEFEAT_REASON_TYPES) == 7`) pins the count but does **not** verify that the prompt mentions all seven. A cheap intermediate step would be to extend that test to check `for t in DEFEAT_REASON_TYPES: assert t in CLASSIFY_DEFEAT_REASON_PROMPT` — that regression guard is what the "derive" refactor would make unnecessary.

## What we cannot confirm from these observations

We do **not** have the literal text of lines 95–117 (the body of `CLASSIFY_DEFEAT_REASON_PROMPT`) or the exact keyword arguments of the `.format(...)` call at line 120. So we can confirm the *shape* of the problem (constant at 85, prompt at 95, formatted at 120, validated at 130), but not whether the prompt block is currently a bare list or a described list. The refactor plan above branches on that.

## Recommendation

- If the prompt lists types as bare bullets → derive directly from `DEFEAT_REASON_TYPES` via `.format(allowed_types=...)`.
- If the prompt attaches descriptions → promote the constant to `{name: description}` and derive both validation and prompt from it.
- In either case, add the `"every type appears in prompt"` assertion to `tests/test_classify_defeaters.py` so the invariant survives even before the refactor lands.

## Topics to Explore

- [file] `reasons/review.py` — Read lines 85–135 to see the exact `DEFEAT_REASON_TYPES` values, the prompt body, and what `.format(...)` is currently passing in
- [function] `reasons/review.py:classify_defeat_reason` — The function at line ~118 whose docstring names the constant; see how the prompt and validator interact end-to-end
- [file] `reasons/propose_update.py` — The `FAILURE_MODES` / `BASES` / `PROPOSE_UPDATE_PROMPT` trio shows the same duplication with descriptions, which informs the right data structure
- [file] `tests/test_classify_defeaters.py` — The `assert len(DEFEAT_REASON_TYPES) == 7` test is the natural place to add a prompt-consistency assertion
- [general] `prompt-constant-duplication` — Survey other modules (`derive.py`, `import_agent.py`) for other prompt blocks that repeat module-level lists verbatim

## Beliefs

- `defeat-reason-types-is-source-of-truth` — `DEFEAT_REASON_TYPES` at `reasons/review.py:85` is the canonical list used both for post-LLM validation (line 130) and for the loop at line 132
- `classify-prompt-is-formatted` — `CLASSIFY_DEFEAT_REASON_PROMPT` is invoked via `.format(...)` at `reasons/review.py:120`, so a placeholder-driven allowed-type block is mechanically possible today
- `prompt-and-constant-can-drift` — The prompt body at `reasons/review.py:95` is maintained separately from the constant at line 85, allowing the two to diverge without a test failure
- `failure-modes-has-same-duplication` — `FAILURE_MODES` and `BASES` in `reasons/propose_update.py` are duplicated inside `PROPOSE_UPDATE_PROMPT` with per-value descriptions, so a naive "generate from set" refactor would lose the descriptions
- `test-only-pins-length` — `tests/test_classify_defeaters.py:160` asserts the list has exactly 7 entries but does not verify that every entry appears in the prompt text
