---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Define whether “mixed” means intra/cross-cluster alternation, random/centroid alternation, or something else; the code does not define it.

## Short Answer

Your instinct is right, but the reality is stranger than an undefined term: **in everything we observed, "mixed" never refers to a clustering/sampling strategy at all.** The 47 code matches for "mixed" (only 30 shown) fall into two unrelated buckets — a `"MIXED"` classification label in a review/conversion workflow, and informal test-fixture naming meaning "a heterogeneous set." Meanwhile, `reasons/cluster.py` defines exactly two samplers — `cluster_beliefs` (cross-cluster spread) and `cluster_beliefs_intra` (per-round intra-cluster focus) — and contains no "mixed" symbol. If a "mixed" cluster *mode* exists (e.g., a `--cluster mixed` flag), its definition lives in derive-pipeline dispatch code the observations never read. What we **can** rule out from the observed code is random/centroid alternation: there is no centroid-based selection anywhere.

## Where "mixed" Actually Appears

**Sense 1 — a review-workflow classification label.** The only production-code occurrences:
- `reasons/api.py:5009` — documents a result dict containing `"convert_mixed": int` alongside `"keep_all"` and `"total_candidates"`
- `reasons/api.py:5033` — `convert_mixed = sum(1 for r in results if r.get("classification") == "MIXED")`
- `reasons/api.py:5040` — returns it; `reasons/cli.py:2892` prints it as `Mixed: {result['convert_mixed']}`

So "MIXED" is one value of a `classification` field on review candidates. Two caveats: the observations never show the code that *assigns* the label (only where it's counted), so even this sense is half-defined; and test names only hint at its meaning — `test_mixed_deleted_and_changed` (`tests/test_check_stale_issue25.py:69`), `test_parse_mixed` (`tests/test_review_justifications.py:66`, with `:239` asserting `convert_mixed == 0`), and `"mixed real and fake"` (`tests/test_contradictions.py:116`) all suggest "an item containing more than one disposition/kind."

**Sense 2 — test-fixture shorthand for heterogeneity.** The remaining matches are local naming conventions: `_setup_mixed_db` (`tests/test_hide_out.py:6`, reused at `:21`, `:27`, `:63`, `:69`) builds a DB mixing hidden/"out" notes with regular ones; the `mixed` fixture writing `mixed.db` (`tests/test_lookup_id_and_hidden_out.py:64–65`) is used across a dozen hidden-out filtering assertions; plus `test_mixed_in_out` (`tests/test_export_card.py:123`), `test_mixed_outlist_defeater_and_regular` (`tests/test_export_markdown.py:100`), and `test_mixed_batch` (`tests/test_api.py:1915`). "Mixed" here means "contains both kinds" — fixture vocabulary, not a system concept.

**What's absent is just as telling:** `find_mixed_mentions_in_docs` returned **zero** matches — no documentation defines "mixed" in any sense — and no grep hit touches `reasons/cluster.py`, `reasons_lib/cluster.py` (a 3-line re-export shim), or any derive code.

## What `reasons/cluster.py` Actually Defines

The module (256 lines; first 200 observed, so positions below are approximate) implements exactly two strategies:

1. **`cluster_beliefs` (~line 90) — cross-cluster spread.** KMeans-clusters embeddings, then divides the budget across clusters: `base_per = budget // k`, with the remainder going to the largest clusters first (labels sorted by descending size), and members drawn within each cluster via `rng.sample(members, alloc)`. The module docstring frames this as "cross-cluster sampling in the derive pipeline."

2. **`cluster_beliefs_intra` (~line 150) — intra-cluster focus with round rotation.** Same clustering, but selects one focus cluster per round via `focus_idx = round_num % k` over size-sorted labels and samples the *entire* budget from that cluster — "giving the LLM topically adjacent beliefs that are more likely to combine."

Supporting machinery: `ClusterCache` (~line 34; docstring: "Cache embeddings across derive rounds for --exhaust mode"), `_auto_k` (~line 79; `k = n // 5` clamped to `[2, max_k]`), and `list_clusters` (in the unread tail, lines ~200–256). Note the ImportError message in `_require_cluster_deps` mentions "--cluster mode" — confirming that cluster **modes** are selected at the CLI/derive layer, outside this module.

## Testing Your Three Hypotheses

| Hypothesis | Verdict from the observations |
|---|---|
| Intra/cross-cluster alternation | **Plausible but unconfirmed.** These are the only two implemented samplers, and `cluster_beliefs_intra` already takes a `round_num` parameter — a natural hook for alternating strategies across rounds. But no dispatch code was observed, so this remains inference. |
| Random/centroid alternation | **Ruled out as written.** Within-cluster selection is uniformly `rng.sample(...)` — random. `km.cluster_centers_` is never accessed; there is no nearest-centroid selection anywhere, so there is no centroid half to alternate with. |
| Something else | **This is what "mixed" actually is** — a review classification (`api.py:5033`) and test-fixture shorthand — unless a mixed mode string exists in the unobserved dispatch code. |

## Why the Observations Can't Settle It

1. **The dispatch layer was never read.** Something invokes `cluster_beliefs` / `cluster_beliefs_intra`. The derive command's mode parsing — wherever `--cluster` is defined — is exactly where a "mixed" value would acquire meaning. The only `api.py` region observed (~5009–5040) is review code; the only `cli.py` line observed (2892) prints review output.
2. **The grep is truncated**: `total_count: 47`, but only 30 matches shown. The 17 unshown matches could theoretically hide a derive-mode string.
3. **`reasons/cluster.py` lines ~200–256 are unread** — the tail of `cluster_beliefs_intra` plus `list_clusters`. A third sampler could live there, though the test imports give no hint of one.
4. **The `find_related_sampling_terms` search is unreliable**: it reports 0 matches for `intra|cross|centroid|random|strateg`, yet `reasons/cluster.py` plainly contains "intra", "cross", and "random". That search was evidently mis-scoped (perhaps docs-only); don't draw conclusions from its zero.
5. **Zero documentation.** No doc mentions "mixed" — and if the related-terms search was docs-scoped, docs are silent on the *entire* clustering vocabulary, which is probably why the term feels undefined.

**Bottom line:** the observed code defines a two-strategy taxonomy (cross-cluster diversity vs. intra-cluster coherence with round rotation), and "mixed" is defined nowhere in connection with it. Before relying on the term, grep the derive pipeline for callers of the two samplers and for the `--cluster` flag's accepted values — that's the only place the word could acquire a sampling meaning, and if it exists there, intra/cross alternation is the only mechanically supported reading.

## Topics to Explore

- [general] `cluster-mode-dispatch` — Find the derive-pipeline code that calls `cluster_beliefs` and `cluster_beliefs_intra`; this dispatch layer is where a "mixed" mode string would be parsed and is the single biggest gap in the observations.
- [file] `reasons/cli.py` — Locate the `--cluster` / `--exhaust` argument definitions referenced by `reasons/cluster.py` docstrings; the argparse choices are the authoritative list of valid cluster modes.
- [file] `reasons/cluster.py` — Read the unread tail (lines ~200–256): the end of `cluster_beliefs_intra` and `list_clusters`, to confirm no third sampler or "mixed" helper exists in the module.
- [function] `reasons/cluster.py:cluster_beliefs_intra` — Study the `round_num % k` rotation contract; any intra/cross alternation would branch on this parameter, and the function currently has zero coverage in `tests/test_cluster.py`.
- [general] `mixed-classification-origin` — Trace where the `"MIXED"` classification is assigned (upstream of `reasons/api.py:5033`) to pin down its review-workflow meaning and confirm it is unrelated to sampling.

## Beliefs

- `cluster-module-defines-exactly-two-samplers` — `reasons/cluster.py` implements exactly two sampling strategies — `cluster_beliefs` (cross-cluster budget spread) and `cluster_beliefs_intra` (per-round single-cluster focus) — and contains no symbol or string named "mixed".
- `within-cluster-selection-is-random-not-centroid` — Both samplers draw members with `rng.sample(...)` seeded via `random.Random(seed)`; `km.cluster_centers_` is never accessed, so no centroid-based selection exists in the observed code.
- `cluster-beliefs-intra-rotates-focus-by-round` — `cluster_beliefs_intra` selects its focus cluster as `sorted_labels[round_num % k]` (clusters sorted by descending size) and spends the entire budget inside that one cluster.
- `mixed-classification-belongs-to-review-pipeline` — The only production-code "mixed" occurrences (`reasons/api.py:5009/5033/5040`, `reasons/cli.py:2892`) are a `"MIXED"` value of a review-candidate `classification` field, counted into `convert_mixed` — unrelated to cluster sampling.
- `cluster-beliefs-intra-lacks-test-coverage` — `tests/test_cluster.py` imports and exercises `cluster_beliefs`, `list_clusters`, `ClusterCache`, and `_auto_k`, but never imports or tests `cluster_beliefs_intra`, even though cross-cluster behavior is pinned by `test_cluster_beliefs_cross_domain`.
