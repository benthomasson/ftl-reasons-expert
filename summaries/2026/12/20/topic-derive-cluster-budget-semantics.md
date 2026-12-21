---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Clustering selects IDs globally before grouping by agent, so per-agent quotas may not apply in that path.

# Why per-agent quotas don't survive the `--cluster` path

*(Line numbers below follow the 0-indexed reads in the observations — `start_line: 0` is the first line of each file — so add 1 when opening these files in a 1-indexed editor.)*

## TL;DR

`cluster_beliefs()` in `reasons/cluster.py` is **agent-blind by construction**. It receives one flat `{node_id: text}` pool plus a single scalar `budget`, picks winning IDs by *semantic topic cluster*, and returns a flat list of node IDs. Any grouping-by-agent happens later in the derive pipeline, operating on a selection that is already fixed. If the default selection path applies a quota per agent *before* choosing IDs, the `--cluster` path swaps in a global topic-diversity rule instead — per-agent balance becomes an emergent property of the KMeans clusters, not a guarantee.

## 1. The clustering API has no agent dimension

The signature at `reasons/cluster.py:89-90` is:

```python
def cluster_beliefs(beliefs, budget, seed=None, n_clusters=None,
                    cache=None, model_name=DEFAULT_MODEL):
```

The docstring pins the input contract: `beliefs: {node_id: text} for IN non-derived beliefs` (line 94) — one merged pool, no per-agent sub-pools — and `budget: max beliefs to select` (line 95) — one global number.

The greps confirm this isn't just about the two functions we read:

- `agent` across the cluster files: **0 matches** (`grep_agent_grouping_in_cluster`)
- `per_agent|per-agent` repo-wide: **0 matches** (`grep_per_agent_logic`)
- `quota` repo-wide: only "quotation" hits in `reasons/check_quotes.py`, `reasons/api.py:2828`, and `reasons/cli.py` — nothing about selection quotas

So "per-agent quota" describes *caller-side behavior*, not a named concept in this code. The clustering module structurally cannot enforce a quota it never sees: agent identity never enters the function.

## 2. What the selection actually optimizes for

Inside `cluster_beliefs`:

```python
# reasons/cluster.py:117-140
ids, embeddings = cache.embed(beliefs)              # everything embedded together (117)
k = _auto_k(len(beliefs), n_clusters, max_k=min(budget // 3, 20))   # (119)
labels = KMeans(n_clusters=k, random_state=seed, n_init=10).fit_predict(embeddings)  # (121-122)
...
base_per = budget // k                              # (131) budget split by TOPIC cluster
remainder = budget % k                              # (132)
sorted_labels = sorted(clusters, key=lambda c: -len(clusters[c]))   # (135)
for i, label in enumerate(sorted_labels):
    alloc = base_per + (1 if i < remainder else 0)  # (138) remainder to largest clusters first
    alloc = min(alloc, len(members))                # (139)
    selected.extend(rng.sample(members, alloc))     # (140) uniform random within cluster
```

The only allocation criterion is **topic diversity**: every KMeans cluster gets `budget // k`, and the remainder is handed to the *largest* clusters first — a slight bias toward dominant topics, the opposite of minority protection. Two consequences worth noting:

- **No redistribution loop.** When a cluster is smaller than its allocation, the `min` clamp at line 139 silently drops the shortfall. `len(selected)` can end up *below* `budget` even when the pool is large enough. Nothing tops it up from other clusters, let alone from a particular agent.
- **Within-cluster choice is uniform random** (`rng.sample`, line 140) — there is no hook for agent weighting even if a caller wanted one.

The early-exit path (line 107, `if len(beliefs) <= budget`) returns *all* IDs — also agent-agnostic, though moot since everything gets selected.

## 3. The `--exhaust` variant concentrates even harder

`cluster_beliefs_intra` (starting at line 149) spends the **entire budget on a single cluster per round**:

```python
# reasons/cluster.py:186-193
focus_idx = round_num % k
focus_label = sorted_labels[focus_idx]
members = clusters[focus_label]
alloc = min(budget, len(members))
selected = rng.sample(members, alloc)
```

`ClusterCache`'s docstring (line 34) ties this to `--exhaust` mode across derive rounds. If one agent's beliefs dominate the focused topic cluster, that agent dominates the round — by design, since the goal is giving the LLM topically adjacent beliefs.

## 4. No per-agent variant hides behind the shim

`reasons_lib/cluster.py` is a 3-line backwards-compatibility shim (`from reasons.cluster import *`). Both import paths — legacy and current — hit the same global-selection implementation. There is no agent-aware clustering alternative anywhere in the observed code.

## 5. The tests encode the topic contract, not agent fairness

`tests/test_cluster.py::test_cluster_beliefs_cross_domain` builds 25 "auth" + 25 "db" beliefs, selects 20, and asserts both domains appear. That matches the module's stated purpose (docstring, lines 0-3: *"Semantic clustering for cross-domain belief selection … to enable cross-cluster sampling in the derive pipeline"*). Note the coupling: cluster sampling only *looks like* per-agent balance when agent identity happens to align with topic clusters. The code neither knows nor enforces that alignment. No test in the file mentions agents.

## Putting it together

```
Default path (presumed):  pool → group by agent → per-agent quota → select → prompts
Cluster path (observed):  pool → global KMeans → budget across topic clusters
                                → flat ID list → THEN group by agent downstream
```

Because selection precedes agent grouping in the cluster path, per-agent quotas cannot constrain the outcome — the caller can only regroup a finished selection. The one lever the caller retains is the `budget` scalar itself.

## What the observations cannot confirm

Only half the claim is proven by what we've read:

- ✅ **"Clustering selects IDs globally"** — fully confirmed by `reasons/cluster.py`, corroborated by greps and tests.
- ⚠️ **"before grouping by agent, so per-agent quotas may not apply"** — plausible but *not observed*. Missing: (a) the call site of `cluster_beliefs` (likely somewhere in the large `reasons/api.py` or a derive module); (b) how `budget` is computed (per-agent quota × agent count, or a standalone global cap?); (c) the default selection path where per-agent quotas presumably live; (d) whether the caller re-balances the returned IDs per agent afterward.

Also note the observation of `reasons/cluster.py` was truncated at 200 of 256 lines — `cluster_beliefs_intra`'s return statement is cut mid-dict, and `list_clusters` (imported and tested in `tests/test_cluster.py`) was never shown at all.

---

## Topics to Explore

- [file] `reasons/api.py` — Likely home of the derive pipeline; find the call site of `cluster_beliefs`/`cluster_beliefs_intra`, how `budget` is computed, and whether the returned IDs are regrouped by agent for prompt construction.
- [file] `reasons/cli.py` — The `--cluster` and `--exhaust` flag definitions; shows how the CLI routes derive into the clustering path and what budget/seed values it passes through.
- [general] `non-cluster-selection-path` — The default belief-selection logic (where per-agent quotas presumably live) — needed to confirm the contrast the claim asserts.
- [function] `reasons/cluster.py:list_clusters` — Imported and tested in `tests/test_cluster.py` but located past line 199 in the observed read; the last ~56 lines of the module are unobserved.
- [general] `budget-computation-for-cluster-mode` — Whether `budget` is derived from a per-agent quota × agent count or is a standalone global cap determines whether any per-agent fairness survives the cluster path.

## Beliefs

- `cluster-beliefs-allocates-budget-per-semantic-cluster` — In `cluster_beliefs` (reasons/cluster.py:131-140), the budget is split as `budget // k` plus remainder across KMeans clusters sorted by size descending, with no agent dimension anywhere in the allocation.
- `cluster-module-has-zero-agent-references` — A grep for "agent" across `reasons/cluster.py` and `reasons_lib/cluster.py` returns no matches; the entire API operates on flat `{node_id: text}` dicts plus a scalar global budget.
- `cluster-beliefs-underfills-budget-on-small-clusters` — When a cluster has fewer members than its allocation, `alloc = min(alloc, len(members))` (reasons/cluster.py:139) drops the shortfall without redistribution, so the returned selection can be smaller than the requested budget.
- `cluster-beliefs-intra-spends-full-budget-on-one-cluster` — `cluster_beliefs_intra` selects up to the entire budget from a single focus cluster chosen via `round_num % k` (reasons/cluster.py:187-193).
- `repo-grep-finds-no-explicit-quota-or-per-agent-identifiers` — Grep for `per_agent|per-agent` returns zero matches repo-wide, and `quota` matches only "quotation" strings in check_quotes.py, api.py, and cli.py — so any per-agent quota logic lives under different names in files not yet observed.
