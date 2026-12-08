---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/embeddings.py (c153fde0)

The diff is still relevant: the current `reasons/embeddings.py` contains `DEFAULT_BATCH_SIZE = 1`, `DEFAULT_FIDELITY_THRESHOLD`, `FIDELITY_SAMPLE_SIZE`, `FidelityError`, `normalize`, `fidelity_check`, and the reworked `embed_texts` exactly as introduced here, and callers in `reasons/api.py` and `reasons/cli.py` reference the new parameters. The change's effects remain visible.

Explanation: The commit addresses a real correctness hazard from local OpenAI-compatible servers (notably llama.cpp with multiple slots) that return *altered* vectors for items in a multi-input request — so the same text gets a cosine well below 1 against its own single-text embedding, making all stored similarities wrong. The design response is defensive: default to one text per request (`DEFAULT_BATCH_SIZE = 1`), and only admit batching after a fidelity check (embedding each of up to four texts alone, then all together, and comparing cosines against a threshold of 0.999) that fails *before anything is stored*. Vectors are also L2-normalised on receipt, zero/non-finite norms are rejected, and every vector must match the model's stored dimension. `FidelityError` is a subclass of `EmbeddingError` so callers catch it as an embedding failure; `--no-fidelity-check` skips the check and `embed --check` runs it standalone.

## Beliefs

- `default-batch-size-is-1` — `DEFAULT_BATCH_SIZE` is `1`, so embeddings are sent one text per request strictly in sequence by default, guarding against servers that alter vectors of multi-input requests.
- `fidelity-check-gates-batching` — With `batch_size > 1`, `embed_texts` runs `fidelity_check` on up to `FIDELITY_SAMPLE_SIZE` (4) texts of the first batch and raises `FidelityError` before storing anything when the minimum cosine (alone vs. batched) falls below `fidelity_threshold` (default 0.999).
- `fidelity-error-is-an-embedding-error` — `FidelityError` subclasses `EmbeddingError`, so a failed fidelity check is handled by existing embedding-error paths rather than requiring new handling.
- `vectors-normalized-with-dimension-invariant` — Every stored vector is L2-normalised via `normalize`; a zero/non-finite norm or a dimension differing from the model's stored dimension (`stored_dimension`) raises `EmbeddingError` and the batch is not stored.
- `fidelity-check-can-be-skipped-or-run-alone` — `embed_texts(fidelity=False)` (CLI `--no-fidelity-check`) skips the fidelity check, and `embed --check` runs the check by itself without storing vectors.

## Maintenance signals

- No existing beliefs were found in the store to check against (`reasons.db` absent). Any prior belief stating that embeddings are batched at size 32, or that raw (un-normalised) vectors are stored, or that dimension changes are tolerated, would now be outdated — the default batching, normalization, and dimension invariant have all changed.
