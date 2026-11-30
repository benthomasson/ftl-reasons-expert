---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Callers must batch beliefs externally because `verify_beliefs` builds one unbounded combined prompt.

## Explanation

`verify_beliefs` is a single-shot verifier, not a batching orchestrator.

At `reasons/verify.py:119`, the signature only accepts:

```python
def verify_beliefs(beliefs_with_sources, model="claude", timeout=120):
```

There is no `batch_size`, no chunking, and no per-call limit. Inside the function:

- `reasons/verify.py:131-134` joins **every** `(belief, source)` pair into one `beliefs_text` string.
- `reasons/verify.py:135` substitutes that entire string into the single `VERIFY_PROMPT`.
- `reasons/verify.py:136` calls `invoke_model(...)` exactly once.

So one call to `verify_beliefs` means one combined LLM prompt.

`format_belief_for_verify` at `reasons/verify.py:74-87` embeds the supplied source content directly under `**Source document content:**`. The only truncation in this module is in `read_source` at `reasons/verify.py:69-70`, using `MAX_SOURCE_CHARS = 30_000` at `reasons/verify.py:13`. That caps each individual source if callers use `read_source`, but `verify_beliefs` itself does not cap the aggregate prompt size. With many beliefs, the combined prompt grows with the number of beliefs and the total supplied source text.

The API usage at `reasons/api.py:4293` forwards `beliefs_with_sources` directly:

```python
verdicts = verify_beliefs(beliefs_with_sources, model=model, timeout=timeout)
```

Therefore, if a caller has many beliefs, it must split them into smaller lists, call `verify_beliefs` once per batch, and merge the returned verdict dictionaries. The `timeout` parameter only bounds the LLM call duration; it does not bound prompt size.

Caveat: the observations do not show the code immediately before `reasons/api.py:4293`, so they do not confirm whether `api.py` currently batches. They do confirm that `verify_beliefs` itself does not.

## Topics to Explore

- [file] `reasons/api.py` — Inspect the code around line 4293 to see how `beliefs_with_sources` is assembled and whether batching already happens.
- [function] `reasons/verify.py:verify_beliefs` — Confirm the single-prompt construction and single `invoke_model` call.
- [function] `reasons/verify.py:read_source` — Understand the per-source truncation behavior via `MAX_SOURCE_CHARS`.
- [file] `reasons/contradictions.py` — Contains an existing `batch_size`/loop pattern at lines 123 and 158-161 that could inform external batching.
- [general] `LLM-context-window-limits` — Why aggregate prompt size affects cost, latency, failure modes, and response parsing.

## Beliefs

- `verify-beliefs-requires-external-batching` — Because `verify_beliefs` joins all beliefs/sources into one prompt and calls `invoke_model` once, callers must split large lists and merge results.
- `verify-beliefs-has-no-batch-size-parameter` — The signature at `reasons/verify.py:119` accepts only `beliefs_with_sources`, `model`, and `timeout`.
- `read-source-caps-per-source-only` — `read_source` truncates each source to `MAX_SOURCE_CHARS = 30_000`, but `verify_beliefs` does not cap total combined prompt length.
- `api-verify-call-forwards-list-directly` — `reasons/api.py:4293` passes `beliefs_with_sources` directly to `verify_beliefs`, leaving batching to that caller.
- `parse-verify-response-returns-id-keyed-dict` — `parse_verify_response` returns a dict keyed by belief ID, which is the shape callers must merge across external batches.
