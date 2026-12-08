---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/embeddings.py (70ba84e9)

## Step 1: Relevance Check

The diff is **relevant**. Comparing the diff against the current `reasons/embeddings.py` content shows the changes are still present:

- `parse_response` still has the index-permutation validation block (non-dict check, `type(i) is int`, `sorted(indices) != list(range(expected))`).
- `cosine_scores` is plain Python only; the `_np` import and numpy branch are gone.
- `dimension_error` exists and is used in `embed_texts` (probe and batch loop) as well as `api.py:3569`.
- `embed_texts` still has the probe branch `if dim is not None and not todo and texts:`.
- `fidelity_error_message` still contains the reworded text.

## Step 2: Analysis

**Problem being solved:**
1. A bug where a duplicate/missing/out-of-range `index` in an OpenAI-style response could silently assign a vector to the wrong node. The new validation makes indices an exact permutation of `0..n-1`.
2. A model answering in a new dimension behind a *stored* model name was reported as "stale vectors" with advice that couldn't fix it. The fix probes the endpoint when nothing needs embedding, and `similar` compares query dim vs stored dim, both raising the shared dimension error via `dimension_error`.
3. numpy was removed from cosine computation entirely: it was optional, the test extra never exercised it, and plain Python is fast enough (~0.4s for 5000×1024 on a laptop).

**Design decisions / invariants introduced:**
- Response `index` values must be a permutation of `0..n-1`; items must be dicts; indices must be true `int` (bools excluded via `type(i) is int`).
- Dimension consistency is checked in three places (probe when idle, batch accumulation, `similar` query) with a single unified error message directing the user to a new `--model` name.
- `cosine`/`cosine_scores` have no numpy dependency.
- The probe is deliberately **not stored** — it only confirms the endpoint dimension.

## Beliefs

- `parse-response-requires-index-permutation` — `parse_response` requires the response `data` indices to be exactly a permutation of `0..n-1` (rejecting duplicate, missing, out-of-range, non-int, or non-dict items) before mapping vectors to inputs, so a bad index can never assign a vector to the wrong node.
- `cosine-similarity-is-plain-python` — `cosine`/`cosine_scores` are computed in pure Python with no numpy fallback; the numpy branch was removed because the test extra never ran it and plain Python is fast enough (~0.4 s for 5000 vectors of dim 1024).
- `embed-texts-probes-dimension-when-idle` — When nothing needs embedding but the model has stored vectors and at least one text exists, `embed_texts` embeds one text (without storing it) solely to confirm the endpoint still answers in the stored dimension, raising `dimension_error` on mismatch.
- `dimension-error-advises-new-model-name` — All dimension-mismatch paths (idle probe, batch accumulation, `similar` query) raise `dimension_error`, whose message states the model behind the name has changed and advises embedding under another `--model` name.
- `similar-validates-query-dimension` — `similar` (in `reasons/api.py`) compares the query vector's dimension against the stored dimension and raises `emb.dimension_error(..., what="a query vector")` rather than silently producing scores.

## Belief Maintenance Signals

No existing embedding-related beliefs were found (both `embedding dimension model changed` and `embeddings cosine similarity numpy parse_response vectors` returned no results).

No maintenance signals detected.
