---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: README.md (642159fd)

## Step 1: Relevance Check

The diff is still relevant. The current `README.md` contains the post-change wording verbatim ("Some local servers **have returned** altered vectors ... (seen with one llama.cpp build run with more than one slot, not with a later one)"), and the code the README describes is still present: `embed_nodes` defaults to `batch_size: int = 1` (`reasons/api.py:3400`), the fidelity check exists (`reasons/embeddings.py:216`), and tests like `test_default_batch_size_is_one` and `test_altered_batches_stop_before_storing` still assert the behavior. Nothing has been superseded.

## Step 2: Extraction

This commit is a documentation correction, but it encodes a real epistemic decision about the codebase: the batching hazard behind the `embed` design is a *build-specific observation*, not a guaranteed property of llama.cpp (or of any server). That distinction matters for the code because the safety mechanism (default one-text-per-request plus a fidelity probe) is retained as a general guard rather than as a targeted workaround for one known server. The commit explicitly notes the altered vectors were *not* reproduced on a later llama.cpp build, so a reader should not conclude "multi-slot llama.cpp always corrupts batches."

The underlying problem the code solves: altered batched/concurrent vectors corrupt similarity scores silently — no error is raised — so the design must fail loudly or avoid batching by default.

## Beliefs

- `llama-cpp-batching-hazard-is-build-specific` — The altered-embedding-vector behavior for multi-input and concurrent requests is documented as observed on one llama.cpp build with multiple slots and absent on a later build, not as a universal property of multi-slot servers.
- `embed-defaults-to-batch-size-one` — `reasons embed` sends one text per request in sequence by default (`batch_size: int = 1` in `embed_nodes`), avoiding servers that alter batched or concurrent embedding vectors.
- `embed-fidelity-check-guards-larger-batches` — When `--batch-size` exceeds 1, `embed` first verifies that each sampled text embedded alone and in a batch gives the same vector (cosine ≥ 0.999 by default) and raises `FidelityError` before storing anything.
- `batching-hazard-corrupts-similarity-silently` — Altered batched or concurrent embedding vectors make similarity scores wrong without producing an error, which is the motivating reason for the sequential-embedding default.
- `embed-check-runs-fidelity-probe-alone` — `reasons embed --check` runs only the fidelity probe against the endpoint (comparing single vs batched vectors) and stores nothing.

## Belief Maintenance Signals

- `llama-cpp-multi-slot-always-alters-vectors` — Any belief asserting that llama.cpp (or "local servers") *with more than one slot* unconditionally return altered vectors should be weakened to "has been observed to, on one specific build." The commit message explicitly says the README previously overstated this as a rule ("the README said every such server does it"); search found no existing belief of this form, but if one is later added it should not claim universality.
- No other existing beliefs affected — the observational query returned no matching beliefs, and the code-level behaviors (default batch size, fidelity check) are unchanged by this commit.
