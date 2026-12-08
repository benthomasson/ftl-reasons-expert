---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: README.md (70ba84e9)

## Step 1: Relevance Check

The diff modifies `README.md`, and the changed text is still present verbatim in the current file content:

> "...a model whose vectors change dimension under the same name is an error in both `embed` and `similar`; embed it under another `--model` name."

The code behavior described by the commit message is also corroborated by current source: `parse_response` lives at `reasons/embeddings.py:143`, and the tests `test_bad_indices_refused` / `test_good_indices_reordered` exist in `tests/test_embeddings.py`. This diff is **relevant**.

## Step 2: Beliefs

The change is more than a doc edit — it encodes three design decisions reachable from the commit message: strict index validation in `parse_response`, dimension-change detection in `embed`/`similar`, and removal of the numpy cosine path. The README update is the user-facing contract for the dimension behavior.

## Beliefs

- `parse-response-requires-exact-indices` — `parse_response` requires each index 0..n-1 to appear exactly once and raises `EmbeddingError` (message matching "index") on duplicate, missing, or out-of-range indices.

- `index-validation-prevents-vector-misassignment` — Strict index validation prevents the endpoint's reordered or malformed response from assigning a vector to the wrong node, which was the failure mode the commit set out to eliminate.

- `dimension-change-is-an-error` — A model that returns vectors in a different dimension under an already-stored model name raises a dimension error in both `embed` and `similar`, instead of being reported as stale vectors with advice that could not fix it.

- `embed-probes-dimension-when-idle` — `embed` probes the endpoint's vector dimension even when no node needs embedding, and `similar` compares the query vector's dimension against the stored vectors' dimension, so a dimension mismatch is detected without requiring an embed run first.

- `cosine-is-plain-python` — Cosine similarity is computed in plain Python only; the former numpy branch was removed because the test extra never exercised it (5000×1024 vectors take ~0.4 s in pure Python).

## Belief Maintenance Signals

- No existing dimension-related beliefs were found via search (`reasons_search` returned "No results found"). However, any belief asserting that a changed embedding dimension surfaces as *stale vectors* should be considered outdated — this commit reclassifies it as a dimension error.
- Any belief stating that cosine similarity has a numpy fast path should be invalidated — the numpy branch was removed as dead code.
- Any belief about `parse_response` tolerating reordered or missing indices (as the prior behavior apparently did) is superseded by the exact-once index contract.
