---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: How to cap `m` and stratify by cluster so silhouette remains O(m²) not O(n²)

# Capping `m` and stratifying by cluster so silhouette stays O(m²)

## The honest headline first

**The silhouette machinery doesn't exist yet.** Three separate probes came back empty:

- `silhouette` → 0 matches anywhere in the repo
- `sample_size|max_points|_cap|sample(` → 0 matches (no sampling/cap infrastructure)
- `pairwise_distances|cdist|pdist|n_jobs` → 0 matches (no pairwise-distance helpers)

So this is a design walkthrough, not a code tour. The scaffolding it plugs into lives in `reasons/cluster.py` — of which only lines 0–49 of 256 were observed (the docstring, imports, `DEFAULT_MODEL`, `_require_cluster_deps`, and the start of `ClusterCache`). The bodies of `cluster_beliefs`, `list_clusters`, and `_auto_k` are in the **unobserved** range (lines ~50–255), but their contracts are pinned down by `tests/test_cluster.py`, which was read in full.

## What's already in place (and why it matters)

From `reasons/cluster.py` lines 0–49 and the tests:

- **Embeddings with cross-round reuse** — `ClusterCache.embed(beliefs)` returns `(ids_list, embeddings_array)` "ordered consistently" and caches across `--exhaust` derive rounds. `test_cluster_cache_incremental` confirms the cache grows by *exactly* the number of new beliefs. This is what makes per-round silhouette rescoring cheap: embeddings are amortized, so the only per-round cost is the distance computation.
- **Auto-k heuristic** — `_auto_k(n, n_clusters=None, max_k=None)`: default is `n // 5` clamped to a floor of 2 and to `max_k`; an explicit `n_clusters` overrides the heuristic but is clamped to `n` (`test_auto_k_defaults`, `test_auto_k_with_override`, `test_auto_k_with_max_k`: `_auto_k(100)==20`, `_auto_k(5)==2`, `_auto_k(3, n_clusters=10)==3`, `_auto_k(100, max_k=8)==8`).
- **Stratified-by-cluster selection is already a tested contract** — `cluster_beliefs(beliefs, budget, seed, n_clusters)` returns `(selected, stats)`, and `test_cluster_beliefs_cross_domain` asserts a budget-20 selection from two semantic domains includes **both** domains. Per-cluster representation already exists for *selection*; silhouette sampling should mirror it.
- **Seeded reproducibility is a hard invariant** — `test_cluster_beliefs_reproducible` and `test_list_clusters_reproducible_with_seed` assert exact-equality of outputs for equal seeds.
- **Optional deps done right** — the module imports cleanly without sentence-transformers/sklearn (guarded by `HAS_CLUSTER_DEPS` / `_require_cluster_deps()`), which is why the `test_auto_k_*` tests run *without* `@skip_no_cluster`. New pure functions should get the same dependency-free tests.

## Why naive silhouette is O(n²)

s(i) = (b(i) − a(i)) / max(a(i), b(i)) needs, per point, the mean intra-cluster distance a(i) and the minimum mean inter-cluster distance b(i). sklearn's `silhouette_score` materializes the full pairwise distance matrix: **O(n²) time and O(n²) memory**. At n = 50k beliefs that's 2.5B distances (~200 GB as float64) — and n grows every `--exhaust` round, which is precisely why `ClusterCache` exists. Meanwhile k stays tiny (`_auto_k` + `max_k` tests put k in the ~8–30 range). That asymmetry — n unbounded, k small — is what makes subsampling the right tool.

## The fix in three moves

### 1. Cap m

`m = min(n, CAP)`. Once n ≥ CAP, silhouette cost is **constant** — CAP² distances, independent of n. Pick CAP by memory: the distance matrix is m² × 8 bytes, so CAP = 2000 → ~32 MB (fine); CAP = 10000 → ~800 MB (not fine). Follow the `_auto_k` contract shape — heuristic default, explicit override, clamps — and keep it a pure function:

```python
SILHOUETTE_CAP = 2_000   # 2000² × 8B ≈ 32 MB distance matrix

def _auto_m(n, n_clusters, sample_size=None, cap=SILHOUETTE_CAP):
    if sample_size is not None:                  # explicit override, like n_clusters= for _auto_k
        return max(2, min(n, sample_size))
    return min(n, max(2 * n_clusters, cap))      # floor: every cluster contributes ≥2 probes
```

### 2. Stratify by cluster

Capping alone gets you O(m²), but with **uniform** sampling the estimate degrades under imbalance — and nothing here promises balance (`stats["cluster_sizes"]` is just a list; `test_cluster_stats_shape` only asserts it sums to n). A uniform subsample can leave a small cluster with 0–1 sampled members; sklearn assigns s(i) = 0 to singleton sampled clusters, silently dragging the mean toward 0.

So allocate **proportionally with a floor of 2 per cluster** (a(i) needs ≥2 same-cluster points to be defined), trimming the largest quotas when floors overflow the cap:

```python
def _stratified_indices(labels, m, seed):
    rng = random.Random(seed)                    # module already imports random (line ~8)
    by_cluster = {}
    for i, c in enumerate(labels):
        by_cluster.setdefault(c, []).append(i)
    if len(by_cluster) < 2:
        return None                              # silhouette undefined for k == 1
    n = len(labels)
    quota = {c: max(2, round(m * len(v) / n)) for c, v in by_cluster.items()}
    while sum(quota.values()) > m:               # floors overran the cap → shave big clusters
        biggest = max(quota, key=quota.get)
        if quota[biggest] <= 2:
            break
        quota[biggest] -= 1
    picked = []
    for c in sorted(by_cluster):                 # sorted → deterministic iteration order
        picked.extend(rng.sample(by_cluster[c], min(quota[c], len(by_cluster[c]))))
    return sorted(picked)
```

Two determinism details, both required by the existing test contract: a seeded RNG (the `seed=42` convention) and `sorted()` iteration so results never depend on dict/set ordering. The module's `sha256` import suggests the codebase already leans on content hashing — likely `ClusterCache` keys — for the same reason.

### 3. Compute on the subsample only — the load-bearing line

```python
def evaluate_silhouette(embeddings, labels, seed=42, sample_size=None):
    _require_cluster_deps()
    from sklearn.metrics import silhouette_score
    labels = list(labels)
    m = _auto_m(len(labels), len(set(labels)), sample_size)
    idx = _stratified_indices(labels, m, seed)
    if idx is None:
        return None
    X = np.asarray(embeddings)[idx]     # slice FIRST: sklearn never sees n points
    y = np.asarray(labels)[idx]
    return float(silhouette_score(X, y, metric="cosine"))   # O(m²), not O(n²)
```

The two mistakes to avoid:

1. **Don't pass full arrays with `sample_size=m`.** sklearn's `sample_size` also restricts computation to the subset (so it's O(m²) too), but it samples **uniformly at random** — it can't use your stratified indices. You've done the smart sampling; hand sklearn the sliced arrays and no `sample_size`.
2. **Don't compute "m probe points against all n points" either.** That's the tempting middle ground for a lower-variance estimator (exact a(i)/b(i) against full clusters), but it's O(m·n) and reintroduces n into the cost. Subsample-only silhouette is the consistent estimator you want.

Then wire it into the existing stats contract inside `cluster_beliefs` (body unobserved): `stats["silhouette"] = evaluate_silhouette(X, labels, seed=seed)` alongside the existing `n_clusters` / `cluster_sizes` / `embedding_model` keys.

## Cost accounting

| Step | Cost | Bounded by |
|---|---|---|
| Group indices by label | O(n) | n |
| Stratified draw | ~O(m log k) | m |
| Pairwise distances | O(m² · d), d = 384 (MiniLM-L6) | **CAP** |
| Embedding | amortized via `ClusterCache` | round delta |

KMeans itself is already O(n·k·d), so if the pipeline tolerates KMeans over n, the subsampled silhouette is strictly cheaper than the clustering it scores. (An even cheaper proxy is silhouette on the k centroids — O(k²) with k ≤ max_k — but it measures cluster separation, not point cohesion; useful as a complement, not a replacement.)

## Edge cases with receipts from the tests

- **k = 1 happens.** `test_cluster_beliefs_under_budget` (5 beliefs, budget 10) reports `n_clusters == 1` even though `_auto_k(5) == 2` — strong evidence `cluster_beliefs` short-circuits when n ≤ budget and skips KMeans entirely. Silhouette is undefined there; return `None` and make the stats consumer handle it.
- **m < 2k** — if the cap can't give every cluster 2 probes, raise m to `min(n, 2k)` or accept sklearn's s=0 for singletons, deliberately.
- **Genuinely singleton clusters** — a KMeans cluster with one member can't meet the floor; take the 1 point.
- **Metric choice** — MiniLM embeddings are usually compared with cosine; the observed KMeans import is plain (euclidean). Either is O(m²); pick one and record it in stats next to `embedding_model` so the number is interpretable.

## What the observations can't tell you

- **Lines 50–255 of `reasons/cluster.py`** — most importantly, *how `budget` is allocated across clusters* inside `cluster_beliefs`. If it's already proportional-with-floor, `_stratified_indices` should reuse that helper instead of duplicating it.
- **The caller side** — nothing observed shows where `cluster_beliefs` is invoked in the derive pipeline or how `stats` surfaces, which determines whether silhouette is user-facing or an internal k-selection signal.
- **Shim re-exports** — `reasons_lib/cluster.py` (3 lines) does `from reasons.cluster import *`, which skips underscore names unless `__all__` exists. A public `evaluate_silhouette` flows through the shim automatically; `_auto_m`/`_stratified_indices` won't — fine, since tests import from `reasons.cluster` directly.

---

## Topics to Explore

- [file] `reasons/cluster.py` — Lines 50–255 were never read; they hold the `cluster_beliefs`, `list_clusters`, and `_auto_k` bodies where the sampler must be added, including the existing budget-allocation logic that stratification should reuse.
- [function] `reasons/cluster.py:cluster_beliefs` — Its per-cluster budget allocation is the closest existing analogue to stratified sampling, and its inferred n ≤ budget short-circuit (per `test_cluster_beliefs_under_budget`) is the path where silhouette must return None.
- [repo] derive-pipeline-caller — Where `cluster_beliefs` stats are consumed in `--exhaust` mode; determines whether silhouette is a user-facing metric or drives `n_clusters` selection.
- [general] sklearn-silhouette-subset-semantics — Verify how `silhouette_score(sample_size=...)` subsets data, how `silhouette_samples` treats singleton clusters (s=0), and cosine vs euclidean for MiniLM embeddings.
- [file] `tests/test_cluster.py` — Template for dependency-free tests of `_auto_m`/`_stratified_indices`, following the `test_auto_k_*` pattern that runs without `@skip_no_cluster`.

## Beliefs

- `cluster-module-lacks-silhouette-and-sampling-helpers` — Repo-wide greps for `silhouette`, `sample_size|max_points|_cap|sample(`, and `pairwise_distances|cdist|pdist|n_jobs` all return zero matches; the O(m²) machinery must be built from scratch.
- `auto-k-clamps-n-div-5-between-floor-2-and-max-k` — `_auto_k(n)` returns `n // 5` clamped to a floor of 2 and to `max_k`, while an explicit `n_clusters` overrides the heuristic and is clamped to n, per `test_auto_k_defaults`, `test_auto_k_with_override`, and `test_auto_k_with_max_k`.
- `cluster-beliefs-short-circuits-when-n-under-budget` — `cluster_beliefs` with 5 beliefs and budget 10 selects all beliefs and reports `n_clusters == 1` despite `_auto_k(5) == 2`, implying an early-exit path where silhouette is undefined.
- `cluster-selection-requires-seed-reproducibility` — Equal seeds produce exactly equal selections and orderings from `cluster_beliefs` and `list_clusters` (two dedicated tests), so any sampler added to this module must be seeded and iteration-order deterministic.
- `cluster-cache-enables-incremental-embedding-reuse` — `ClusterCache.embed` embeds only unseen beliefs (the cache grows by exactly the number of new texts per `test_cluster_cache_incremental`), so per-round silhouette rescoring costs only the O(m²) distance computation.
