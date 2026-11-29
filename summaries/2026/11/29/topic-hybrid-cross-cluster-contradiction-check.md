---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Design a two-pass detector that keeps within-cluster checks but adds mixed-cluster representative batches.

## Explanation

The codebase currently has a **semantic contradiction detector**, but it only performs the first half of the requested design: it checks beliefs **within semantic clusters**. There is no existing `two-pass`, `mixed-cluster`, or `representative` detector in the search results, so this is a proposed extension of `detect_contradictions_semantic` in `reasons/contradictions.py`.

### Current behavior

- `detect_contradictions` (`reasons/contradictions.py:122`) takes all IN beliefs, shuffles them, and sends flat batches to the LLM. This can catch cross-cluster contradictions by chance, but it ignores semantic structure.
- `detect_contradictions_semantic` (`reasons/contradictions.py:183`) does the semantic version:
  - Filters to IN beliefs (`reasons/contradictions.py:206-218`).
  - Builds a `{node_id: text}` map (`reasons/contradictions.py:220-223`).
  - Calls `list_clusters` from `reasons.cluster` (`reasons/contradictions.py:225-228`).
  - Iterates each cluster, skips clusters with fewer than 2 members, then chunks cluster members by `CONTRADICTION_BATCH_SIZE` (`reasons/contradictions.py:236-242`).
  - Formats the batch, invokes the LLM, parses results with `valid_ids`, and flushes results incrementally (`reasons/contradictions.py:242-251`).

So today, the semantic detector is effectively **pass 1 only**: within-cluster contradiction checks. A contradiction that spans two clusters will be missed unless those beliefs happen to land in the same cluster.

### Two-pass design

I would keep the existing within-cluster loop as **pass 1** and add a second pass that builds mixed-cluster batches from one or more representatives per cluster.

#### Pass 1: keep within-cluster checks unchanged

Preserve the current loop over `clusters` in `detect_contradictions_semantic`. For each cluster:

1. Extract `cluster_ids` from `cluster["beliefs"]`.
2. Skip only if the cluster has fewer than 2 members for this pass.
3. Chunk into `CONTRADICTION_BATCH_SIZE` batches, where the default is 50 (`reasons/contradictions.py:12`).
4. Run the same prompt/format/parse/flush flow using:
   - `format_beliefs_for_contradiction_check`
   - `CONTRADICTION_PROMPT`
   - `parse_contradiction_response`
   - `_flush_results`

The important part is to extract the repeated “format prompt → invoke model → parse → flush” logic into a small helper, e.g. `_check_contradiction_batch(...)`, so pass 1 and pass 2 share the same error handling and progress logging.

#### Pass 2: add mixed-cluster representative batches

After pass 1, build a representative set from the same `clusters` returned by `list_clusters`:

1. For each cluster, select at least one representative belief ID. A deterministic `random.Random(seed)` is enough and matches the sampling style used elsewhere in `reasons/cluster.py:141` and `reasons/cluster.py:194`.
2. Include singleton clusters here. Pass 1 skips clusters with `< 2` beliefs (`reasons/contradictions.py:238`), but singleton clusters can still represent a domain in mixed batches.
3. Shuffle the representatives and chunk them by `CONTRADICTION_BATCH_SIZE`.
4. Run the same contradiction-check pipeline on each mixed batch.
5. Optionally support multiple mixed rounds, where each round samples a different representative per cluster, bounded by a parameter such as `mixed_rounds` or `max_mixed_batches`.

Because `_auto_k` in `reasons/cluster.py` caps default cluster count at 20, one representative per cluster usually fits in a single 50-belief batch. If `n_clusters` is explicitly overridden above 50, the mixed pass should still chunk by `CONTRADICTION_BATCH_SIZE`.

Pseudo-shape:

```python
# Pass 1
for ci, cluster in enumerate(clusters, 1):
    cluster_ids = [b["id"] for b in cluster["beliefs"]]
    if len(cluster_ids) < 2:
        continue
    for batch in _chunks(cluster_ids, CONTRADICTION_BATCH_SIZE):
        _check_batch(batch, label=f"cluster {ci}")

# Pass 2
rng = random.Random(seed)
reps = []
for cluster in clusters:
    members = [b["id"] for b in cluster["beliefs"]]
    if members:
        reps.append(rng.choice(members))

rng.shuffle(reps)
for batch in _chunks(reps, CONTRADICTION_BATCH_SIZE):
    if len(batch) >= 2:
        _check_batch(batch, label="mixed")
```

#### Deduplication

Pass 2 can rediscover contradictions already found in pass 1. Since `_flush_results` writes incrementally, I would add a `seen` set keyed by normalized claims, e.g.:

```python
key = frozenset(result["claims"])
```

Only flush results whose claim set has not been seen. Otherwise the output file can contain duplicate nogoods across the two passes.

### What is missing from the observations

- There is no existing two-pass/mixed-cluster implementation in the codebase; search terms returned zero matches.
- There is no helper for selecting representatives from `list_clusters` output.
- `list_clusters` returns cluster assignments and metadata, but not embeddings or centroid distances. If “representative” means “nearest centroid”, `reasons/cluster.py:list_clusters` would need to expose that data or a new helper would be needed. If “representative” means “one sampled member per cluster”, the current output is sufficient.
- There is no CLI/API flag to enable/disable the mixed-cluster pass or control how many mixed rounds are run.
- Existing tests cover semantic contradiction detection around `tests/test_contradictions.py:412` and later, but do not cover mixed-cluster representative batches or deduplication.

## Topics to Explore

- [function] `reasons/contradictions.py:detect_contradictions_semantic` — This is the current within-cluster detector that the two-pass design would extend.
- [file] `reasons/cluster.py` — `list_clusters` provides the cluster assignments needed for representative selection; inspect its return shape and `_auto_k` limits.
- [function] `reasons/contradictions.py:_flush_results` — Incremental result writing affects how cross-pass deduplication must be implemented.
- [file] `tests/test_contradictions.py` — Add tests for mixed-cluster batches, singleton clusters, deduplication, and batch-size limits.
- [general] `mixed-cluster-representative-selection` — Decide whether representatives should be random samples or nearest-centroid samples, and how many mixed rounds to allow.

## Beliefs

- `detect-contradictions-semantic-is-within-cluster-only` — `detect_contradictions_semantic` currently checks only within each cluster and skips clusters with fewer than two members.
- `contradiction-batch-size-is-50` — `CONTRADICTION_BATCH_SIZE` defaults to 50 and is used to chunk within-cluster belief IDs.
- `list-clusters-returns-full-cluster-assignments` — `list_clusters` returns all beliefs grouped by cluster, including belief IDs, texts, `n_clusters`, and embedding model metadata.
- `detect-contradictions-flat-randomizes-in-beliefs` — The non-semantic `detect_contradictions` filters to IN beliefs, shuffles them, and batches the flat list.
- `semantic-detector-parses-against-all-valid-in-beliefs` — `detect_contradictions_semantic` passes `valid_ids=set(belief_ids)` when parsing LLM responses.
