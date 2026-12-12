---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Decide whether `_assign_topics` should normalize input with `topics = list(topics)` or annotate it as a `Sequence`.

## Decision

Prefer **annotating `topics` as a `Sequence`** rather than adding `topics = list(topics)`.

Evidence from the observed call sites:

- `_assign_topics` is defined at `reasons/build_wiki.py:27` as a private helper with no annotation and no normalization.
- The production caller at `reasons/api.py:4070` passes `topics_result["topics"]`.
- `api.topics` is shown by `tests/test_topics.py` to return `"topics"` as a list of topic dicts.
- The tests in `tests/test_build_wiki.py:52`, `:59`, `:64`, and `:68` also pass list values or `[]`.
- Searches show no existing `topics = list(topics)` normalization and no existing `topics: Sequence` annotation.

So the current contract is already “`topics` is a re-iterable sequence of topic records.” Adding `topics = list(topics)` would make an extra copy and broaden the accepted input type without evidence that generator/iterator callers exist. A type annotation such as:

```python
from collections.abc import Sequence

def _assign_topics(node_ids: Sequence[str], topics: Sequence[dict]):
    ...
```

documents the intended contract more clearly. If the function body only iterates over `topics` once, `Iterable` would be even more accurate; if it indexes, calls `len`, or iterates multiple times, `Sequence` is appropriate.

The only missing observation is the body of `_assign_topics`. If the body repeatedly iterates over `topics`, then callers must provide a re-iterable sequence. In that case, `Sequence` is the right annotation; only if the function is intended to accept arbitrary one-shot iterables should it use `topics = list(topics)`.

## Topics to Explore

- [function] `reasons/build_wiki.py:_assign_topics` — Inspect the body to confirm whether it iterates over `topics` once or multiple times and whether it uses indexing/`len`.
- [function] `reasons/api.py:build_wiki` — See how `topics_result` is produced and whether it could ever be a generator or non-list iterable.
- [file] `tests/test_build_wiki.py` — Review the exact assertions around `_assign_topics`, especially lines 52–68, to confirm the expected input shape.
- [function] `reasons/api.py:topics` — Confirm the public return contract of `api.topics`, especially that `result["topics"]` is always a list.
- [general] `iterable-vs-sequence-typing` — Understand when to annotate as `Iterable` versus `Sequence` versus normalizing with `list()`.

## Beliefs

- `assign-topics-has-no-input-normalization` — `_assign_topics` currently does not call `topics = list(topics)` and has no `topics` type annotation.
- `assign-topics-callers-pass-list` — Both the production caller at `reasons/api.py:4070` and the tests in `tests/test_build_wiki.py` pass list-like `topics` values.
- `api-topics-produces-list` — `api.topics` returns a `"topics"` key containing a list of topic dicts, as exercised in `tests/test_topics.py`.
- `assign-topics-is-private` — `_assign_topics` is a private helper in `reasons/build_wiki.py` with only internal and test callers.
- `sequence-annotation-does-not-normalize` — Annotating `topics` as `Sequence` documents re-iterability but does not enforce it at runtime.
