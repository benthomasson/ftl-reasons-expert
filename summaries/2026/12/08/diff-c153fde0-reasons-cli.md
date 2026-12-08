---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/cli.py (c153fde0)

## Step 1: Relevance Check

The diff IS still relevant. Comparing the diff to the current `reasons/cli.py`:

- `cmd_embed` (current lines 1433–1485) still contains the `if args.check:` branch calling `api.embed_check`, the fidelity-printing logic, and the `fidelity=not args.no_fidelity_check` / `fidelity_threshold=args.fidelity_threshold` arguments to `api.embed_nodes`.
- The `--batch-size` default was changed from 32 to 1, and the `--no-fidelity-check`, `--fidelity-threshold`, and `--check` flags are still present.

The current code has extended the diff (adding `status=args.status` and `visible_to=_parse_visible_to(args)` to both API calls, and slightly reworded the failure message), but the core changes introduced here remain intact. So this diff is relevant.

## Step 2: Extraction

The commit addresses a real correctness problem: some OpenAI-compatible local servers (llama.cpp with >1 slot) don't return stable per-item vectors in a multi-input request — the same text embedded alone vs. batched yields a cosine well below 1. The chosen design is conservative: default to `batch_size=1` (strict sequencing), and when batching is requested, gate it behind an upfront fidelity check that embeds up to four texts both alone and together and refuses to store anything if the cosine drops below a threshold. `embed --check` exposes this check as a standalone probe.

## Beliefs

- `embed-defaults-batch-size-to-1` — The `embed` command and `similar --embed-missing` default `--batch-size` to 1 (previously 32), because some OpenAI-compatible local servers (llama.cpp with more than one slot) return altered vectors for the items of a multi-input request.
- `embed-runs-fidelity-check-when-batching` — When `--batch-size` is above 1, `embed_nodes` first embeds up to four texts (via `emb.FIDELITY_SAMPLE_SIZE`) alone and together, and aborts before storing anything if the lowest cosine falls below `--fidelity-threshold` (default 0.999); `--no-fidelity-check` skips this.
- `embed-check-runs-fidelity-alone` — `embed --check` calls `api.embed_check`, which selects up to four store texts (falling back to `emb.SAMPLE_TEXTS` when fewer than two exist), prints each text's cosine and a PASS/FAIL verdict, and stores nothing.
- `embed-normalizes-and-validates-vectors` — Vectors are L2-normalized before storage; a zero vector or one whose dimension differs from the model's stored vectors is treated as an error.
- `fidelity-failure-is-embedding-error` — A failed fidelity check raises `FidelityError` (a subclass of `EmbeddingError`), which `cmd_embed` catches and reports with exit code 1.

## Maintenance Signals

No maintenance signals detected (the prior belief search for embedding batch/fidelity/normalization concepts returned no results).
