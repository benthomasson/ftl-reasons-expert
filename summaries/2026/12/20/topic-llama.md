---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Background for why multi-input embedding requests can return altered vectors and why `DEFAULT_BATCH_SIZE` is 1.

# Background: Why Multi-Input Embedding Requests Can Return Altered Vectors — and Why `DEFAULT_BATCH_SIZE = 1`

*(Line numbers below are exact where grep-confirmed — `reasons/embeddings.py:45` and `:303` — and otherwise derived from the partial read; they may be off by one.)*

## The observed phenomenon

The OpenAI-compatible embeddings protocol allows one request to carry many texts: `http_embedder` (`reasons/embeddings.py`, ~line 108) POSTs `{"model": ..., "input": [...]}` to `/v1/embeddings`. The module docstring (lines ~10–17) records what was found in the wild:

> "Some local servers have returned altered vectors for the items of a multi-input request (seen with a llama.cpp server run with more than one slot): the same text came back at a cosine well below 1 against its own embedding taken alone."

That is the entire empirical claim the design rests on: with a llama.cpp server running **more than one slot**, the vectors returned for batched items do not match the vectors the same texts get when embedded alone. Same text, same model, same server — different direction. "Cosine well below 1" rules out floating-point noise; re-embedding the same text should agree to within rounding, which is exactly the assumption `fidelity_check` later codifies.

## Why a server can do this (background beyond the repo)

The repo documents the symptom, not the mechanism, so this part is inference from how llama.cpp works:

- With `--parallel N > 1`, the server divides its context into N slots and uses continuous batching: requests are tokenized into sequences, dispatched to slots, and decoded in unified batches.
- An embedding is produced by **pooling** per-token hidden states (mean or CLS) into one vector per sequence — so sequence boundaries, attention masks, and position offsets must all be tracked correctly per item.
- A multi-item request exercises exactly the machinery a single-item request never touches: the batch must be split into sub-sequences (potentially across slots), and pooling must not span the wrong token range. Bugs there produce responses that are **shape-correct** — right count, indices, dimension — but semantically wrong.

This is why the client can't stop at validating response shape; it must validate content.

## Why the stakes are high in this system

Two properties make silent corruption especially bad here:

1. **Vectors are cached indefinitely.** They're stored in `node_embeddings` keyed by `(node_id, model)` with the text's SHA-256 (`text_hash`, ~line 170); a node is re-embedded only when its text changes. A bad vector is persisted and never re-derived.
2. **Similarities are user-facing.** `cosine_scores` (~line 200) drives search hints. The docstring is careful — "a similarity is a hint... no ground to merge, retract or justify a belief" — but hints still must be *right*. `fidelity_error_message` (~line 254) states the failure mode flatly: "every similarity would be wrong."

Normalization can't rescue this: vectors are L2-normalised on receipt (`normalize`, ~line 183), which fixes scale, not direction. An altered vector survives normalization with its wrong direction intact — hence the fidelity check compares **cosine**, i.e., direction.

## The decision: `DEFAULT_BATCH_SIZE = 1`

`DEFAULT_BATCH_SIZE = 1` (line 45) makes the only empirically-known-safe mode the default. It has exactly one consumer: the `batch_size` parameter of `embed_texts` (line 303). Under it, each text becomes its own POST, sent "strictly in sequence" (docstring) — no client-side concurrency either, keeping the trusted mode maximally deterministic. `test_default_one_text_per_request` (`tests/test_embeddings.py`, ~line 294) pins the contract: 3 nodes → 3 embedder calls, `[len(c) for c in fake.calls] == [1, 1, 1]`. And the `"fidelity": None` in `test_storage_round_trip`'s expected result shows the default path runs **no** fidelity check at all — safety costs zero extra requests.

## The opt-in escape hatch and the fidelity gate

Batching remains available (`--batch-size N`) because it's legitimately faster, but it's gated by `fidelity_check` (~line 216), which tests the *actual server you're pointing at*:

1. Embed each sample text **alone**, one request per text, in sequence.
2. Embed them all in **one** batched request.
3. Require `min(cosine(alone[i], batched[i])) >= DEFAULT_FIDELITY_THRESHOLD` — 0.999 (line 46).

The threshold is 0.999 rather than 1.0 to absorb rounding ("should be 1 up to rounding") while still catching the observed "well below 1" case, which has a wide margin below it. The check needs ≥ 2 texts (`ValueError` otherwise), since one item cannot exercise multi-input behavior. `FIDELITY_SAMPLE_SIZE = 4` (line 47) and the four `SAMPLE_TEXTS` (~lines 50–55) handle the cold-start case — "the fidelity check when the store has too few texts of its own." Failure is loud and early: `FidelityError` (subclass of `EmbeddingError`, ~line 64) with an actionable message — "Use `--batch-size 1`, or run the server with a single slot (llama.cpp: `--parallel 1`)" — before any bad vector is stored.

## What the tests pin down

`AlteringEmbedder` (`tests/test_embeddings.py`, ~line 45) reproduces the server defect in miniature: when a request carries more than one text, it adds 0.5 to every component. A constant offset rotates the vector, so cosine against the unshifted vector drops below 1 — the exact observed symptom. `test_batches_after_fidelity_check` (~line 299) shows `batch_size=2` takes effect only once the check passes with a faithful embedder.

This sits inside a broader "distrust the endpoint" posture: `parse_response` (~line 143) rejects wrong counts and bad/duplicate/missing indices; `normalize` rejects zero/non-finite norms; `dimension_error` (~line 205) rejects dimension drift (and `test_second_run_embeds_nothing` shows even a no-op run probes the endpoint once to verify dimension). All of those validate the response's **shape**; the fidelity check validates its **content**. Contrast the LLM-calling modules (`contradictions.py`, `propose_update.py`, `review.py`), which batch with plain slicing loops and no fidelity gate — their outputs are text a human reads, not numbers stored forever.

## Gaps in the observations

- **`embed_texts` body (lines 300–452)** — where the fidelity check is invoked, how sample texts are chosen, and how sequential dispatch is enforced. The read stops at the signature.
- **`tests/test_embeddings.py` lines 300–709** — presumably the failure-path tests (`AlteringEmbedder` → `FidelityError`), unread.
- **README lines ~209–214** — only fragments of the user-facing contract around `--batch-size` and `reasons embed --check`.
- **`api.embed_nodes` / `cli.py`** — the plumbing from CLI flags to `embed_texts`, and what `"fidelity"` carries when batching is on.
- **The server-side root cause** — no upstream llama.cpp reference; the mechanism above is inference.

---

## Topics to Explore

- [function] `reasons/embeddings.py:embed_texts` — The unread body (lines 300–452) where the fidelity gate, `FIDELITY_SAMPLE_SIZE` selection, and one-text-per-request dispatch are actually implemented.
- [function] `reasons/api.py:embed_nodes` — The API layer that wires `embedder` and `batch_size` into `embed_texts` and produces the result dict containing the `"fidelity"` key.
- [file] `tests/test_embeddings.py` — Lines 300–709 were not read; they should contain the failure-path tests (`AlteringEmbedder` + `batch_size > 1` → `FidelityError`) and the `reasons embed --check` CLI tests.
- [general] `llama.cpp-parallel-slot-embeddings` — The server-side root cause: slot splitting, continuous batching, and pooling of multi-item `/v1/embeddings` requests; upstream llama.cpp issues on embeddings differing under `--parallel > 1`.
- [file] `README.md` — The full user-facing contract around `--batch-size` and `reasons embed --check` (visible only as fragments at lines 209–214).

## Beliefs

- `embed-texts-defaults-to-one-per-request` — `embed_texts` (reasons/embeddings.py:303) defaults `batch_size` to `DEFAULT_BATCH_SIZE = 1`, so each text is POSTed as its own `/v1/embeddings` request; `test_default_one_text_per_request` pins this as three single-text calls for three nodes.
- `batching-requires-fidelity-pass` — A `batch_size` above 1 is used only after `fidelity_check` passes (min cosine of alone-vs-batched ≥ 0.999 over the sampled texts); otherwise the run stops with `FidelityError`.
- `FidelityError-extends-EmbeddingError` — `FidelityError` (reasons/embeddings.py:64) subclasses `EmbeddingError`, so fidelity failures surface through the same error channel as endpoint misconfiguration and network failures.
- `fidelity-check-requires-two-texts` — `fidelity_check` raises `ValueError` for fewer than two texts, because a single-item request cannot exercise the multi-input behavior being tested.
- `vectors-normalized-before-storage` — Every received vector is L2-normalised before packing and storage (`normalize` raises `EmbeddingError` on zero or non-finite norm), so stored vectors have unit L2 norm — but normalization fixes scale, not direction, so altered vectors remain detectable only via cosine.
