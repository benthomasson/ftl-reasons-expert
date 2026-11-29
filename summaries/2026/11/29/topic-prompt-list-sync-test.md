---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Consider adding a test that asserts every type in `DEFEAT_REASON_TYPES` appears in `CLASSIFY_DEFEAT_REASON_PROMPT` and no unexpected ones do.

## Explanation

The proposed test is a prompt/parser contract test. It would verify that the LLM prompt and the Python-side validator agree about the valid defeat-reason types.

Relevant code:

- `reasons/review.py:85` defines `DEFEAT_REASON_TYPES = [`.
- `reasons/review.py:95` defines `CLASSIFY_DEFEAT_REASON_PROMPT`.
- `reasons/review.py:115` defines `classify_defeat_reason(...)`.
- `reasons/review.py:118` documents that it returns one of `DEFEAT_REASON_TYPES` or `""`.
- `reasons/review.py:130` validates model output with `if result in DEFEAT_REASON_TYPES:`.
- `reasons/review.py:132` also loops over `DEFEAT_REASON_TYPES`, likely for fallback/prose extraction.
- `reasons/review.py:120` formats `CLASSIFY_DEFEAT_REASON_PROMPT`, so the prompt is a template.

The existing tests only check the list itself. In `tests/test_classify_defeaters.py:160-161`, `TestDefeatReasonTypes` asserts the list has length 7 and that each type contains a hyphen. That does **not** verify that the prompt actually tells the model about those types, nor that the prompt avoids stale/unknown types.

The new test should assert the set of type names mentioned in the prompt equals `set(DEFEAT_REASON_TYPES)`. Conceptually:

```python
from reasons.review import (
    CLASSIFY_DEFEAT_REASON_PROMPT,
    DEFEAT_REASON_TYPES,
)

class TestDefeatReasonTypes:
    def test_prompt_lists_all_and_only_known_types(self):
        prompt = CLASSIFY_DEFEAT_REASON_PROMPT

        # Every valid type must be advertised to the model.
        for t in DEFEAT_REASON_TYPES:
            assert t in prompt

        # Also parse the prompt's allowed-type list and ensure no extras.
        prompt_types = set(...)  # exact extraction depends on prompt format
        assert prompt_types == set(DEFEAT_REASON_TYPES)
```

This belongs naturally in `TestDefeatReasonTypes` in `tests/test_classify_defeaters.py`. Note that the current import at `tests/test_classify_defeaters.py:6` imports `classify_defeat_reason` and `DEFEAT_REASON_TYPES`, but not `CLASSIFY_DEFEAT_REASON_PROMPT`, so the import needs extending.

The important subtlety is “and no unexpected ones do.” The observations do not include the actual contents of `DEFEAT_REASON_TYPES` or the full prompt body, so the exact extraction logic cannot be written safely here. If the prompt lists types in backticks, for example, a regex like ``r"`([a-z0-9]+(?:-[a-z0-9]+)+)`"`` could extract them. But if the prompt contains other hyphenated prose, that would be brittle. The best implementation is to parse only the prompt’s canonical allowed-types block, or to generate that block from `DEFEAT_REASON_TYPES`.

Also confirm how `CLASSIFY_DEFEAT_REASON_PROMPT.format(...)` is called at `reasons/review.py:120`. The observations do not show the format arguments. If the type list is interpolated into the prompt dynamically, the test should check the rendered prompt or the interpolation source rather than only the raw template string.

## Topics to Explore

- [file] `reasons/review.py` — Inspect the actual `DEFEAT_REASON_TYPES` entries and `CLASSIFY_DEFEAT_REASON_PROMPT` body to choose a reliable extraction method.
- [file] `tests/test_classify_defeaters.py` — Extend `TestDefeatReasonTypes` and update the import at line 6 to include the prompt constant.
- [function] `reasons/review.py:classify_defeat_reason` — See how model output is validated against `DEFEAT_REASON_TYPES` and used in fallback matching.
- [general] `prompt-type-list-format` — Determine whether the prompt lists type identifiers with backticks, bullets, commas, or another delimiter suitable for exact parsing.
- [general] `prompt-generation-vs-prompt-assertion` — Consider generating the prompt’s allowed-type block from `DEFEAT_REASON_TYPES` instead of maintaining two manual lists.

## Beliefs

- `defeat-reason-types-has-seven-elements` — `DEFEAT_REASON_TYPES` is expected to contain exactly seven entries, as asserted at `tests/test_classify_defeaters.py:160`.
- `classify-defeat-reason-validates-against-defeat-reason-types` — `classify_defeat_reason` accepts only outputs found in `DEFEAT_REASON_TYPES` at `reasons/review.py:130` and also iterates over them at line 132.
- `classify-defeat-reason-prompt-is-a-format-template` — `CLASSIFY_DEFEAT_REASON_PROMPT` is used with `.format(...)` at `reasons/review.py:120`, so it is a template rather than a fully rendered prompt.
- `existing-defeat-reason-type-tests-do-not-check-prompt-alignment` — The current `TestDefeatReasonTypes` checks count and hyphen presence only, not whether the prompt mentions every valid type.
- `new-alignment-test-requires-importing-prompt-constant` — A prompt/list alignment test must import `CLASSIFY_DEFEAT_REASON_PROMPT` in addition to `DEFEAT_REASON_TYPES`.
