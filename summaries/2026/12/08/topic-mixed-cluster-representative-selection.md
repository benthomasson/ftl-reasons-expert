---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Decide whether representatives should be random samples or nearest-centroid samples, and how many mixed rounds to allow.

## Decision summary

Based on the observed code, **representatives are currently random samples, not nearest-centroid samples**. There is also **no implemented “mixed rounds” knob** in the observed clustering code. The only similar setting is `--max-rounds` for `derive --exhaust`, which defaults to `10` and is unrelated to representative selection.

**Recommendation:** keep random sampling for now, and do not introduce a separate mixed-rounds default until “mixed” is defined. If a new knob is required, the nearest existing precedent is `--max-rounds` default `10`, but that is for exhaust derive rounds, not cluster representative rounds.

## Evidence

### Representative selection is random within clusters

`reasons/cluster.py:cluster_beliefs` performs:

1. `KMeans(...).fit_predict(embeddings)` to label beliefs.
2. Grouping node IDs by cluster label.
3. Allocating budget across clusters via `base_per` and `remainder`.
4. Selecting members with:

```python
selected.extend(rng.sample(members, alloc))
```

So the selected “representatives” are **uniform random samples within each cluster**, seeded by `random.Random(seed)`.

`reasons/cluster.py:cluster_beliefs_intra` does the same kind of random sampling, but focuses the budget on one cluster per round:

```python
focus_idx = round_num % k
focus_label = sorted_labels[focus_idx]
members = clusters[focus_label]
...
selected = rng.sample(members, alloc)
```

This rotates focus clusters by `round_num`, but still **does not rank members by distance to a centroid**.

### No nearest-centroid selection is implemented

The observation `find_representative_mentions` returned **zero matches** for `representative|representatives`. The `find_centroid_mentions` results are unrelated:

- `reasons/api.py:3521` — semantic search “nearest in meaning”
- `reasons/check_stale.py:96-116` — nearest moved line
- `reasons/cli.py:1179,3968` — similar-search CLI text
- `tests/test_check_stale_pinned_lines.py:184` — stale-line test

None of those implement nearest-centroid selection inside clustering. The shown sampling functions in `reasons/cluster.py` also do not reference `km.cluster_centers_` or compute distances from members to centroids.

If nearest-centroid sampling were added, it would need to use the KMeans centroids, e.g. Euclidean distance to `km.cluster_centers_[label]`, because KMeans itself uses Euclidean distance. Cosine similarity would be a different semantic and could mismatch KMeans labels.

### Existing tests assume random, seeded sampling

`tests/test_cluster.py` has tests such as:

- `test_cluster_beliefs_selects_budget` — selected count equals budget.
- `test_cluster_beliefs_reproducible` — same seed gives same selection.
- `test_cluster_beliefs_cross_domain` — random cluster sampling includes both auth and db domains.

These tests do not assert centroid proximity. Switching to nearest-centroid would be a behavioral change and would require new tests for distance ranking and tie-breaking.

### “Mixed rounds” is not present in the observed code

The search for `mixed|n_rounds|rounds` found several distinct concepts, but none is a mixed representative-round setting:

- `reasons/api.py:5009,5033,5040` — `convert_mixed`, a classification count for `MIXED` results.
- `reasons/cli.py:1775-1852` — exhaust report round records.
- `reasons/cli.py:1923-1947` — `max_rounds` loop for `--exhaust`.
- `reasons/cli.py:3665-3666` — CLI argument:

```python
p.add_argument("--max-rounds", type=int, default=10,
               help="Maximum rounds for --exhaust (default: 10)")
```

That default `10` applies to `--exhaust`, which stops early on saturation or after max rounds. It is not a “mixed rounds” parameter for cluster representatives.

### Practical recommendation

For `cluster_beliefs`, keep **random sampling** unless the product requirement is explicitly “most prototypical member per cluster.” Random sampling better preserves diversity and fits the existing cross-domain coverage test. Nearest-centroid would tend to pick central, similar beliefs and could reduce the novelty that clustering is meant to surface.

For `cluster_beliefs_intra`, random sampling is also preferable because the function rotates focus clusters by `round_num % k`. If it always picked nearest-centroid members, repeated rounds in the same cluster would tend to select the same top-budget nodes, reducing round-to-round variation.

For mixed rounds: there is **not enough evidence to choose a mixed-rounds count**. If the intended semantics are “visit every focus cluster once,” `cluster_beliefs_intra` needs at least `k` rounds because it uses `round_num % k`. But that is different from the `--exhaust` default of `10`. Define the mixed-round semantics first, then either reuse the exhaust cap or add a separate parameter.

## Topics to Explore

- [file] `reasons/cluster.py` — Full clustering implementation, including any later `list_clusters` code not shown, to confirm no centroid-selection helper exists.
- [file] `reasons/derive.py` — How `cluster_beliefs`, `cluster_beliefs_intra`, `round_num`, and `ClusterCache` are wired into derive rounds.
- [file] `reasons/cli.py` — The `--max-rounds` exhaust loop and report-round handling around lines 1923-1947 and 3665-3666.
- [file] `tests/test_derive.py` — Round-count expectations for exhaust derive, including tests asserting `report["rounds"]` lengths.
- [general] `mixed-round-semantics` — Define whether “mixed” means intra/cross-cluster alternation, random/centroid alternation, or something else; the code does not define it.

## Beliefs

- `representatives-are-random-samples` — `cluster_beliefs` and `cluster_beliefs_intra` select cluster members with `rng.sample(...)`, not centroid-distance ranking.
- `nearest-centroid-sampling-not-implemented` — The shown clustering sampling functions do not use `km.cluster_centers_` or any distance-to-centroid selection.
- `cluster-sampling-is-seeded-and-reproducible` — Both sampling functions use `random.Random(seed)` and KMeans uses `random_state=seed`, and tests assert reproducible selections.
- `cluster-beliefs-intra-rotates-focus-cluster` — `cluster_beliefs_intra` sets `focus_idx = round_num % k`, so visiting every cluster once requires at least `k` rounds.
- `max-rounds-defaults-to-10-for-exhaust` — The CLI `--max-rounds` argument defaults to `10` at `reasons/cli.py` lines 3665-3666 and controls the `--exhaust` loop at line 1929.
