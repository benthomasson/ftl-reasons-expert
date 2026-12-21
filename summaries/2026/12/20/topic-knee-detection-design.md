---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Kneedle vs. largest-gap-in-inertia vs. silhouette-sweep; the choice drives the O(n²) question

# Kneedle vs. largest-gap vs. silhouette: this repo picked door #4

**Short answer:** the codebase implements *none* of the three data-driven k-selection strategies — and that omission is exactly what resolves the O(n²) question. The greps came back empty across the board:

- `kneedle|Kneedle|elbow|inertia` → **0 matches**
- `silhouette` → **0 matches**
- `O\(n|n\^2|quadratic|sweep` → **0 matches**

The only clustering-related doc hit is `CHANGELOG.md:70`, which describes the `deduplicate` command's *Jaccard similarity* clustering — a separate feature, unrelated to KMeans k-selection. So there's no inertia curve, no silhouette computation, and no sweep over candidate k anywhere in the repo. Instead, k is chosen by `_auto_k`, a pure-arithmetic rule pinned down by the last three tests in `tests/test_cluster.py` (≈ lines 150–164).

## Where the code actually lives

`reasons_lib/cluster.py` is a red herring: it's a 3-line backwards-compatibility shim whose entire content is `from reasons.cluster import *`. The real implementation is `reasons/cluster.py` (256 lines), of which the observations only cover the first 40. Those 40 lines are still informative:

- **Lines 12–21:** the only heavy imports are `SentenceTransformer`, `numpy`, and `sklearn.cluster.KMeans`, guarded by try/except with an `HAS_CLUSTER_DEPS` flag. No `kneed`, no `sklearn.metrics.silhouette_score`.
- **Line 23:** `DEFAULT_MODEL = "all-MiniLM-L6-v2"` (384-dim embeddings).
- **Lines 26–31:** `_require_cluster_deps()` raises an ImportError mentioning `ftl-reasons[cluster]` when extras are missing.
- **Lines 34–40:** `ClusterCache`, which caches embeddings "across derive rounds for `--exhaust` mode" (the `sha256` import at line 10 suggests content-keyed caching).

## The actual decision rule: `_auto_k`

From `test_auto_k_defaults`, `test_auto_k_with_override`, and `test_auto_k_with_max_k`:

| Call | Result | Inference |
|---|---|---|
| `_auto_k(100)` | 20 | default ≈ n // 5 |
| `_auto_k(50)` | 10 | consistent |
| `_auto_k(10)` | 2 | consistent |
| `_auto_k(5)` | 2 | floored at 2 (in all tested cases) |
| `_auto_k(100, n_clusters=5)` | 5 | explicit override wins |
| `_auto_k(3, n_clusters=10)` | 3 | override clamped to n |
| `_auto_k(100, max_k=8)` | 8 | cap applies |
| `_auto_k(100, max_k=30)` | 20 | cap above the default is a no-op |

So: **k = clamp(n // 5, floor 2, ceiling max_k), with an `n_clusters` override that never exceeds the point count.** O(1), deterministic, no data inspection. Two corroborating signals:

1. The three `_auto_k` tests carry no `@skip_no_cluster` decorator (every other test does), and `reasons/cluster.py` imports successfully even without sklearn/numpy because its imports are guarded. `_auto_k` must therefore be pure Python — it *can't* be touching numpy or sklearn.
2. Callers layer guards on top of `_auto_k`: `test_list_clusters_small_set` (2 beliefs → 1 cluster) and `test_cluster_beliefs_under_budget` (5 beliefs, budget=10 → `stats["n_clusters"] == 1`) both yield k *below* `_auto_k`'s floor of 2. So `list_clusters`/`cluster_beliefs` apply small-n and/or budget-aware adjustments — exact logic is in the unread lines 41–256.

## Why the choice drives the O(n²) question

Let n = number of beliefs, d = embedding dim (384), K = number of candidate k values in a sweep:

| Strategy | KMeans fits | Extra data required | Cost beyond the fits |
|---|---|---|---|
| Largest-gap-in-inertia | K | inertia per fit (free — `KMeans.inertia_`) | O(K) to diff the curve |
| Kneedle | K | same inertia curve | O(K) to normalize + find max distance to the chord |
| Silhouette-sweep | K | **pairwise point-to-cluster distances per k** | **O(n²·d) per candidate k** (or O(n²) time + O(n²) memory if the distance matrix is cached) |
| `_auto_k` (this repo) | **1** | nothing | O(1) |

Three points that make this ledger concrete:

1. **Only silhouette is intrinsically quadratic.** Silhouette needs a(i) (mean intra-cluster distance) and b(i) (min over other clusters of mean distance to that cluster) for every point — which is the n×n distance matrix in disguise: ~n²/2 distance evaluations, and ~800 MB at float64 for 10k beliefs. Per candidate k. (sklearn's `silhouette_score` has a `sample_size` subsampling escape hatch; irrelevant here since it's never called.) Kneedle and largest-gap, by contrast, read inertia that sklearn computes anyway during the fit — their post-processing is O(K). They differ only in the *decision rule* on the same curve: largest-gap takes argmax Δinertia (scale-sensitive, biased toward small k because inertia decreases convexly), while Kneedle normalizes both axes to [0,1] and finds the max-curvature point (scale-free, more robust, needs the `kneed` package or ~20 hand-rolled lines — neither present at `reasons/cluster.py:12-21`).

2. **Any sweep multiplies fit cost by K.** Even the "cheap" elbow methods mean K KMeans fits instead of one. This repo does exactly one fit at the auto-k value.

3. **The subtle quadratic the n/5 rule hides.** KMeans' assignment step is O(n·k·d) per iteration. With k = n/5, that's O(n²d/5) — **the quadratic sneaks back in through k, not through the selection method.** A fixed cap restores linearity, and `max_k` already exists as a parameter (`_auto_k(100, max_k=8) == 8`), but the default `max_k` is in the unread code, so whether production paths cap k is unknown.

In practice the wall-clock boss is embedding, not clustering: MiniLM forward passes are O(n) with a hefty constant, and `ClusterCache` (`reasons/cluster.py:34-40`) amortizes them across `--exhaust` rounds — `test_cluster_cache_reuse` shows re-embedding the same beliefs doesn't grow the cache, and `test_cluster_cache_incremental` shows incremental beliefs add only their own entries. So adding a silhouette sweep would introduce the *only* genuinely n² term in the whole path, on top of an embedding cost that's already been engineered down.

## Why elbow/silhouette likely never came up

The module docstring (`reasons/cluster.py:3-4`) states the purpose: clustering "to enable **cross-cluster sampling** in the derive pipeline." This is coverage, not structure recovery. k is a *sampling-resolution knob*: with k ≈ n/5 clusters and a budget-limited draw (`cluster_beliefs(50 beliefs, budget=20)` selects 20 in `test_cluster_beliefs_selects_budget`), selection across clusters guarantees the budget hits every region of belief space. You don't need the "true" k for that — you need enough buckets. `test_cluster_beliefs_cross_domain` only asserts both domains survive selection, not that k matched the underlying structure.

The design also buys determinism: k is a stable function of n, and `seed` threads through everything (`test_cluster_beliefs_reproducible`, `test_list_clusters_reproducible_with_seed`). Data-driven k can jump discontinuously as beliefs accumulate across derive rounds; `_auto_k` moves smoothly and predictably. And the `n_clusters` parameter is the escape hatch (`test_cluster_n_clusters_override`, `test_list_clusters_n_clusters_override`): run your own elbow or silhouette analysis externally, pass k in, and the library's selection stays O(1).

## What the observations can't tell us

- **`reasons/cluster.py` lines 41–256 are unread.** `_auto_k`'s exact formula, the small-n/budget guards, KMeans hyperparameters (`n_init`, `random_state` wiring, algorithm), the default `max_k`, and the budget-sampling rule all live there. The test-derived contract is strong (8 assertions on `_auto_k` alone), but the "none of the three strategies exist" conclusion rests on greps whose scope isn't stated — the zero hits for `silhouette`/`inertia` alongside a docs-grep hit in `CHANGELOG.md` suggest broad coverage, but reading the file settles it definitively.
- **No design rationale in docs.** The only clustering mention is the unrelated Jaccard `deduplicate` entry. Why n/5 was chosen over an elbow method is unrecorded in the observations.

## Topics to Explore

- [function] `reasons/cluster.py:_auto_k` — Confirm the inferred `n//5` rule, its floor/ceiling clamps, and the small-n and budget-aware guards that `test_list_clusters_small_set` and `test_cluster_beliefs_under_budget` hint at but don't fully specify.
- [file] `reasons/cluster.py` — Lines 41–256 hold `cluster_beliefs`, `list_clusters`, the budget-sampling logic, and KMeans hyperparameters (`n_init`, `random_state`, default `max_k`) — everything that determines real-world cost.
- [function] `reasons/cluster.py:ClusterCache` — How embeddings are keyed (the `sha256` import at line 10 suggests content hashing) and amortized across `--exhaust` rounds; this is the dominant cost that frames whether an O(n²) term would even matter.
- [general] `k-selection-complexity-tradeoffs` — Compare `kneed`, raw inertia-gap, and `sklearn.metrics.silhouette_score` (especially its `sample_size` subsampling) to quantify what adding each would cost at this pipeline's typical belief counts.
- [diff] `reasons/cluster.py` — Dig into git history for the commit that introduced `_auto_k`; the docs record no rationale, so the diff is the only place a considered-and-rejected elbow/silhouette approach might be visible.

## Beliefs

- `auto-k-implements-arithmetic-k-selection` — `reasons/cluster.py` picks k via `_auto_k`, a pure-Python O(1) rule (default ≈ n//5, floored at 2 in all tested cases, capped by `max_k`, with the `n_clusters` override clamped to n); the repo contains zero references to kneedle, elbow, inertia, or silhouette.
- `auto-k-prevents-pairwise-distance-matrix` — Because no silhouette or inertia code exists anywhere in the repo, k-selection never materializes an n×n distance matrix; super-linear work in the clustering path is confined to the single KMeans fit and the (cached) embedding pass.
- `auto-k-proportional-rule-causes-quadratic-assignment` — Since default k scales linearly with n (`_auto_k(100) == 20`), the single KMeans assignment step is O(n·k·d) = Θ(n²·d); `max_k` is the existing parameter that restores linear-in-n scaling.
- `n-clusters-override-bypasses-auto-k` — Both `cluster_beliefs` and `list_clusters` accept an explicit `n_clusters` that takes precedence over the automatic rule (clamped to the belief count), letting callers run external elbow/silhouette analysis without library changes.
- `reasons-lib-cluster-is-a-backwards-compat-shim` — `reasons_lib/cluster.py` is a 3-line shim whose entire content is `from reasons.cluster import *`; the 256-line implementation lives in `reasons/cluster.py`, which the tests import directly.
