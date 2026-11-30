---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Trace where `ClusterCache` is instantiated so a single cache object survives all `--exhaust` rounds

## Trace

`ClusterCache` is defined at `reasons/cluster.py:34` and loads a `SentenceTransformer` in `__init__`. It also owns `self._cache`, so re-creating it per round would discard cached embeddings and reload the model.

### Production instantiation sites

- **CLI / `--exhaust` path:** `reasons/cli.py:1710` creates `cluster_cache = ClusterCache(...)`. The import is at `reasons/cli.py:1708`, and the `--exhaust` branch appears later at `reasons/cli.py:1748`. This is the intended single cache object for CLI exhaust rounds: it is created before the exhaust round handling.
- **API fallback/separation:** `reasons/api.py:5442` creates `cache = ClusterCache(embedding_model or DEFAULT_MODEL)`. The import is at `reasons/api.py:5428`. This is another production instantiation site; whether it replaces the CLI cache depends on whether callers pass the CLI-created cache down.
- **Cluster helper fallbacks:** `reasons/cluster.py:116`, `:172`, and `:231` instantiate `ClusterCache(model_name)` only when `cache is None`. These are per-call fallbacks. If any `--exhaust` round reaches a cluster helper with `cache=None`, that round gets a fresh cache and reuse is broken.
- **Tests:** `tests/test_cluster.py:74` and `:85` instantiate their own caches, which is expected for unit tests.

### Intended reuse chain

The cache is meant to be threaded through as an optional argument:

1. `reasons/cli.py:1710` creates `cluster_cache` once in `cmd_derive`.
2. Derive functions accept `cluster_cache` for embedding reuse across rounds:
   - `reasons/derive.py:198`
   - `reasons/derive.py:456`
3. Cluster helpers accept an optional cache:
   - `reasons/cluster.py:99` / fallback at `:116`
   - `reasons/cluster.py:212` / fallback at `:231`
4. When the cache is supplied, the helpers call `cache.embed(...)` and do not execute `cache = ClusterCache(model_name)`.

So the condition for one `ClusterCache` surviving all `--exhaust` rounds is: `cmd_derive` must pass the object created at `reasons/cli.py:1710` into every derive/cluster call for every round. Any path that passes `None` or calls the API without the cache can trigger a new instantiation through `reasons/api.py:5442` or the fallbacks in `reasons/cluster.py`.

### What is not fully shown

The observations identify all instantiation sites and the relevant parameter contracts, but they do not include the exact lines in `cmd_derive` between `reasons/cli.py:1710` and `:1748` where `cluster_cache` is passed into each round. They also do not show the enclosing function for `reasons/api.py:5442`. To prove the single-object lifetime end-to-end, inspect those call sites directly.

## Topics to Explore

- [function] `reasons/cli.py:cmd_derive` — Confirms the `--exhaust` round loop and whether `cluster_cache` from line 1710 is passed into every round.
- [file] `reasons/derive.py` — Shows how the `cluster_cache` parameters at lines 198 and 456 reach cluster helpers.
- [function] `reasons/cluster.py:cluster_beliefs` — Demonstrates the `if cache is None` fallback at line 116 and the reuse behavior of `cache.embed`.
- [function] `reasons/cluster.py:cluster_beliefs_intra` — Contains another cluster-cache parameter/fallback path around lines 172 and 212.
- [file] `reasons/api.py` — Contains the separate API-level import and instantiation around lines 5428-5442.

## Beliefs

- `cluster-cache-defined-in-cluster-module` — `ClusterCache` is defined at `reasons/cluster.py:34`.
- `cli-instantiates-cluster-cache-before-exhaust-check` — `reasons/cli.py:1710` creates `cluster_cache` before the `if args.exhaust` branch at `reasons/cli.py:1748`.
- `cluster-helpers-fallback-to-new-cache` — Cluster helper functions instantiate `ClusterCache(model_name)` when `cache is None` at `reasons/cluster.py:116`, `:172`, and `:231`.
- `derive-functions-accept-cluster-cache` — `reasons/derive.py:198` and `:456` declare `cluster_cache` parameters documented for embedding reuse across rounds.
- `api-has-separate-cache-instantiation` — `reasons/api.py:5442` instantiates `ClusterCache(embedding_model or DEFAULT_MODEL)`.
