---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/cli.py (70ba84e9)

## Step 1: Relevance Check

The diff touches `cmd_embed` in `reasons/cli.py`, and the observations confirm `cmd_embed` still exists in the current file (defined at line 1433, dispatched from `main` at line 4439). The changed block is the fidelity-check failure message inside `cmd_embed`. The current truncated file doesn't reach that block, but the function is intact and the surrounding behavior (fidelity check, `api.embed_nodes` call) matches. **Relevant.**

## Analysis

The visible hunk is a wording change: the fidelity-check failure message previously asserted that multi-input item alteration is "as llama.cpp does with more than one slot" — phrased as the server's universal behavior. The revised message scopes it to "seen with a llama.cpp server run with more than one slot," i.e., it becomes an observed case rather than a definition. The recommendation (`--batch-size 1`, or `--parallel 1`) is unchanged.

The commit message carries the substantive behavioral changes that this diff is part of:

1. **`parse_response` now enforces exact index coverage.** Each index `0..n-1` must appear exactly once. Duplicates, missing indices, and out-of-range indices are rejected, preventing a vector from being paired with the wrong node. This is an API-contract tightening at the embedding-response parsing layer.
2. **Dimension changes are detected rather than misreported as stale vectors.** When nothing needs embedding, `embed` probes the endpoint's dimension; `similar` compares the query's dimension with the stored one. Both raise the dimension error when the endpoint reports a new dimension under a stored model name. Previously this surfaced as "stale vectors" with unfixable advice.
3. **Cosine is computed in plain Python only.** The numpy branch was removed because the test extra never exercised it, and pure Python is fast enough (~0.4 s for 5000 vectors × 1024 dims).

The diff's message tweak aligns with #2: better diagnostics when the server (specifically a llama.cpp instance with multiple slots) alters batch items.

## Beliefs

- `parse-response-requires-exact-index-coverage` — `parse_response` requires every index `0..n-1` to appear exactly once and rejects duplicate, missing, or out-of-range indices rather than assigning a vector to the wrong node.
- `embed-probes-endpoint-dimension-when-nothing-to-embed` — When no vectors need embedding, the `embed` path probes the endpoint's dimension and raises the dimension error if it differs from the stored model's dimension, instead of reporting stale vectors.
- `similar-compares-query-dimension-to-stored-dimension` — The `similar` command compares the query embedding's dimension against the stored vectors' dimension and raises the dimension error on a mismatch.
- `cosine-uses-pure-python` — Cosine similarity is computed in plain Python only; the numpy branch was removed because the test extra never ran it, and pure Python handles 5000 × 1024 vectors in roughly 0.4 s.
- `fidelity-failure-message-attributes-alteration-to-llama-cpp-multi-slot` — The embed fidelity-check failure message attributes item alteration to a llama.cpp server run with more than one slot (as an observed case, not a universal server property) and recommends `--batch-size 1` or `--parallel 1`.

## Maintenance signals

- `embed-fidelity-check-multi-slot-advice` (hypothetical, if one existed) — The wording/scope of the advice changed from "servers alter multi-input requests (as llama.cpp does)" to "seen with a llama.cpp server run with more than one slot"; any belief asserting the former as a general server trait would need rewording.
- `stale-vectors-signal-dimension-change` (hypothetical, if one existed) — Previously a new endpoint dimension under a stored model name was reported as stale vectors; that behavior is now replaced by a dimension error, so any belief describing the stale-vector diagnosis as the response to a changed dimension is outdated.
- `reasons_search` for "embed fidelity check multi-input requests batch size slots" and for "parse_response … dimension mismatch embed similar cosine" returned **no existing beliefs**, so no stored beliefs are directly invalidated.
