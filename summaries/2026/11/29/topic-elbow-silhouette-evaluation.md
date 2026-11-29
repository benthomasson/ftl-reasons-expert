---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Run an offline experiment comparing `n // 5` against inertia/silhouette-selected `k` on real belief embeddings.

## What this task is really asking

You want to empirically check whether the hardcoded `k = n_beliefs // 5` heuristic in `reasons/cluster.py` picks reasonable cluster counts compared to a data-driven elbow (inertia) or silhouette sweep — on real belief embeddings, not synthetic test data. The codebase gives you most of the plumbing (embedding, cache, KMeans fitting, `n_clusters` override) but **nothing that computes inertia or silhouette today**, and **no offline experiment harness**.

## What already exists

### The `n // 5` baseline

The **observations claim `find_n_div_5` returned 0 matches — that is a false negative.** The pattern `n\s*//\s*5` only matches a bare identifier `n`, but the real code uses `n_beliefs`:

```python
def _auto_k(n_beliefs, n_clusters=None, max_k=20):
    if n_clusters is not None:
        k = max(n_clusters, 1)
    else:
        k = n_beliefs // 5
        k = min(k, max_k)
        k = max(k, 2)
    return min(k, n_beliefs)
```

This lives in `reasons/cluster.py` in `_auto_k` (roughly lines 76–88, between `ClusterCache.embed` and `cluster_beliefs`). So the baseline is:

```
k_baseline = min( max(2, min(n_beliefs // 5, max_k)), n_beliefs )
```

`max_k` is not always 20. Callers pass it in:

- `cluster_beliefs` calls `_auto_k(len(beliefs), n_clusters, max_k=min(budget // 3, 20))`
- `cluster_beliefs_intra` does the same
- `list_clusters` calls `_auto_k(len(beliefs), n_clusters)` (default `max_k=20`, no budget cap)
- `list_clusters` also short-circuits to `k=1` when `len(beliefs) <= 3`

That means the exact baseline value for a given corpus depends on `budget` when going through `cluster_beliefs`. Your experiment needs to fix a `budget`, or report baselines for several budgets.

### Regression tests that pin the heuristic

`tests/test_cluster.py::test_auto_k_defaults` and `test_auto_k_with_max_k` already encode the baseline:

```python
assert _auto_k(100) == 20
assert _auto_k(50) == 10
assert _auto_k(10) == 2
assert _auto_k(5) == 2
assert _auto_k(100, max_k=8) == 8
assert _auto_k(100, max_k=30) == 20
```

Those are the invariants any replacement must match or overturn.

### Embedding source (reusable across k-sweeps)

`find_embedding_access` also returned 0 matches, which is another false negative — embeddings are clearly returned by `ClusterCache.embed`:

```python
ids, embeddings = cache.embed(beliefs)
# ...
new_embeddings = self.model.encode(uncached_texts, show_progress_bar=False)
# ...
return ids, np.array(embeddings)
```

The cache key is `(node_id, sha256(text)[:16])`, so **you can hold one `ClusterCache` for the whole experiment and call `embed` on the same beliefs dict across many `k` values without re-encoding.** That is the cheapest way to make the experiment offline and deterministic.

### How to get "real belief embeddings"

`read_storage_schema` found no persistent embedding schema — **there is no on-disk embedding store**. Real beliefs are markdown files parsed by `reasons/import_beliefs.py`:

- `parse_beliefs(text)` → list of `{id, status, type, text, ...}`
- `import_into_network(network, beliefs_text, ...)` loads into a `Network`

For an offline experiment you can either:

1. Reuse the production path: `parse_beliefs` → `{id: text}` → `ClusterCache.embed`.
2. Or accept any dict of `{id: text}` (matches the shape `cluster_beliefs`/`list_clusters` expect).

You must decide whether to include only `IN` claims (what `cluster_beliefs` receives during derive) or the full corpus. The code path uses `IN non-derived beliefs` per `cluster_beliefs`'s docstring, so filter to `status == "IN"` for a faithful baseline.

### KMeans config you must reproduce for a fair comparison

All three call sites instantiate:

```python
km = KMeans(n_clusters=k, random_state=seed, n_init=10)
```

- `cluster_beliefs`: line ~122
- `cluster_beliefs_intra`: line ~178
- `list_clusters`: line ~237

Use the same `n_init=10`, `random_state=seed`, and default `algorithm`/`init` so the inertia and labels you compute are directly comparable.

## What's missing (what you have to build)

1. **No inertia/silhouette code anywhere in the repo.** A grep for `silhouette`, `inertia` returns only KMeans call sites, not metric computation. You must add `from sklearn.metrics import silhouette_score` and record `km.inertia_` per `k` yourself.
2. **No offline experiment script.** There's no `experiments/`, `scripts/`, or benchmark harness. You'll write a standalone module that imports `_auto_k`, `ClusterCache`, `parse_beliefs`, and `KMeans`.
3. **No corpus of real embeddings checked in.** The tests use templated synthetic texts (`f"Belief number {i}"`). Real beliefs live in `beliefs.md` files outside the code, so the experiment needs a `--beliefs PATH` argument.
4. **No cross-validation or scoring hook** to rank candidate `k` selection strategies. You'll define two: `k_elbow = argmin |Δinertia| dropoff (or `KneeLocator`-style)` and `k_silhouette = argmax silhouette_score`.

## Suggested offline experiment (using only what exists + minimal additions)

A single-file script roughly:

```python
# 1. Baseline config
from reasons.import_beliefs import parse_beliefs
from reasons.cluster import ClusterCache, _auto_k
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score
import random

# 2. Load real beliefs (IN only, to match derive path)
claims = [c for c in parse_beliefs(open(path).read()) if c["status"] == "IN"]
beliefs = {c["id"]: c["text"] for c in claims if c["text"]}

# 3. Embed once — reuse across all trials
cache = ClusterCache()
ids, embeddings = cache.embed(beliefs)
n = len(ids)

# 4. Candidate range (respect production caps to avoid unfair sampling bias)
budget = 32  # example
k_max = min(budget // 3, 20)      # mirror cluster_beliefs' max_k
k_lo, k_hi = 2, min(k_max, n // 2)

# 5. Sweep
records = []
for k in range(k_lo, k_hi + 1):
    km = KMeans(n_clusters=k, random_state=0, n_init=10).fit(embeddings)
    records.append({
        "k": k,
        "inertia": km.inertia_,
        "silhouette": silhouette_score(embeddings, km.labels_),
    })

# 6. Selectors
k_inertia  = pick_elbow(records)          # biggest curvature / dropoff
k_sil     = max(records, key=lambda r: r["silhouette"])["k"]

print("baseline n//5:", _auto_k(n, max_k=k_max), "inertia:", k_inertia, "silhouette:", k_sil)
```

Then report, per corpus:

- `k_baseline`, `k_inertia`, `k_silhouette`
- Silhouette score of the clustering produced by `_auto_k` (i.e., fit with `n_clusters=_auto_k(...)` and call `silhouette_score` on its labels) — this is the "how bad is the heuristic in practice" number.
- Inertia `knee` vs `_auto_k` — does the heuristic overshoot or undershoot?
- Cluster-size distribution skew `max(cluster_sizes) / min(cluster_sizes)` — the derive path allocates `budget // k` per cluster, so a heavily skewed partition starves small clusters.
- Reproducibility: run each `k` twice and assert identical labels for `random_state=0` (KMeans with `n_init=10` is deterministic given the seed and input order).

Two constraints to keep the comparison fair:

- **Use the same `max_k`** the production caller would use (`min(budget // 3, 20)` for `cluster_beliefs`/`cluster_beliefs_intra`, plain `20` for `list_clusters`). Otherwise you're comparing apples to oranges.
- **Filter to `IN` claims** — end–to–end derive only feeds `IN non-derived beliefs` into `cluster_beliefs`.

## Caveats from the observations that could mislead the experiment

- The `find_n_div_5` grep result (0 matches) is **wrong**; the heuristic is in `_auto_k` and covers `n // 5`.
- The `find_embedding_access` grep result (0 matches) is **also wrong**; `ClusterCache.embed` encodes and returns a `np.array` of embeddings, so the parse is available.
- There's **no persisted embeddings table** (see `read_storage_schema` — 0 matches). Do not design the experiment assuming you can read embeddings from a DB. Cache-in-process via `ClusterCache` is the only reuse mechanism.
- `_auto_k` floors at `2` and is capped at `n_beliefs`, so for corpora < 10 beliefs the baseline is always `2` — any silhouette-selected `k` below 2 is invalid, and knee detection on n<10 is unstable.

## Topics to Explore

- [function] `reasons/cluster.py:_auto_k` — The `n // 5` baseline and its `max(2, min(k, max_k))` clamping that your experiment must match or overturn
- [function] `reasons/cluster.py:ClusterCache.embed` — Single-embedding source that makes multi-`k` sweeps cheap and deterministic
- [file] `tests/test_cluster.py` — Existing tests (`test_auto_k_defaults`, `test_auto_k_with_max_k`) pin the baseline; extend here to keep the heuristic's contract visible
- [file] `reasons/import_beliefs.py` — `parse_beliefs` + `import_into_network` is how real markdown corpora become the `{id: text}` dicts the experiment needs
- [general] `inertia-vs-silhouette-selection` — Knee detection strategy and `silhouette_score` sampling (O(n²) on large corpora) that must be designed before use on real belief counts

## Beliefs

- `auto-k-uses-n-div-5` — `_auto_k` defaults to `n_beliefs // 5`, then clamps to `[2, min(max_k, n_beliefs)]`; the runtime `max_k` is `min(budget // 3, 20)` when called from `cluster_beliefs` or `cluster_beliefs_intra`, and `20` when called from `list_clusters`
- `n-clusters-override-bypasses-auto-k` — All three entry points (`cluster_beliefs`, `cluster_beliefs_intra`, `list_clusters`) accept `n_clusters` and short-circuit `_auto_k` when provided
- `cluster-deps-are-optional` — `sentence-transformers` and `scikit-learn` are imported in a `try/except ImportError` block; missing deps set `HAS_CLUSTER_DEPS = False` and cause `_require_cluster_deps` to raise an `ImportError` mentioning `ftl-reasons[cluster]`
- `cluster-cache-keys-on-hash` — `ClusterCache.embed` keys embeddings by `(node_id, sha256(text)[:16])`, so identical texts across rounds/k-sweeps are only encoded once
- `no-silhouette-or-inertia-code-exists` — The repository contains zero calls to `silhouette_score` or reads of `km.inertia_`; offline experiments must compute these metrics in new code
- `embeddings-not-persisted` — Beliefs are parsed from markdown (`reasons/import_beliefs.py`) and embedded in-memory via `ClusterCache`; there is no DB schema or on-disk store for embeddings
