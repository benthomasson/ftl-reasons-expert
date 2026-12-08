---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Review the O(k)-memory streaming sampling algorithm and when it is preferable to `random.sample`.

## Review: O(k)-memory streaming sampling vs. `random.sample`

The codebase points to a reservoir-sampling helper at `reasons/derive.py:172`:

```python
def _sample_beliefs(belief_ids, budget, rng=None):
```

and its docstring at `reasons/derive.py:175` says:

```text
Uses reservoir sampling to get a uniform random subset.
```

That is enough to identify the intended algorithm class, but the observations do **not** include the function body. So we can review the standard O(k)-memory streaming approach and infer the tradeoff, but we cannot confirm the exact implementation details, edge-case handling, or RNG behavior without reading `_sample_beliefs`.

### What reservoir sampling does

A typical reservoir-sampling implementation keeps only `k` items in memory, where `k` is the sample size, often `budget` here. It scans the input once:

1. Fill the reservoir with the first `k` items.
2. For each later item at position `i`, choose a random integer `j` in `[0, i]`.
3. If `j < k`, replace `reservoir[j]` with the current item.
4. Return the reservoir.

Conceptually:

```python
reservoir = []
for i, item in enumerate(stream):
    if i < k:
        reservoir.append(item)
    else:
        j = rng.randrange(i + 1)
        if j < k:
            reservoir[j] = item
return reservoir
```

If implemented correctly, this yields a uniform random sample without replacement. Its key properties are:

- **Memory:** `O(k)`
- **Time:** `O(n)` for `n` stream items
- **Access pattern:** one pass over an iterable
- **No need to materialize or sort the full candidate set**

That makes it suitable when the candidate IDs are large, lazily produced, streamed from a database/cursor, or expensive to sort.

### When `random.sample` is preferred

The observed `random.sample` call sites in `reasons/api.py` look like this at lines `4960`, `5101`, `5321`, and `5612`:

```python
sampled_keys = random.sample(sorted(candidates.keys()), sample)
```

This has different tradeoffs:

- `random.sample` needs an indexable population.
- `sorted(candidates.keys())` materializes all candidate keys into a list.
- Sorting adds `O(n log n)` time and `O(n)` memory for the sorted list.
- The dict `candidates` is already in memory, so the additional keys list may be acceptable for small candidate sets.
- Sorting can make selection deterministic across different dict insertion orders, assuming the RNG is seeded.

`random.sample` is therefore preferable when:

- the candidate set is already small and fully materialized,
- you want simple standard-library behavior,
- you need random access/indexability,
- the added `sorted(...)` allocation and sort cost are acceptable,
- deterministic ordering from sorted keys is useful for reproducibility.

Reservoir sampling is preferable when:

- `budget` is much smaller than the number of candidate belief IDs,
- candidate IDs are available as a stream or iterator,
- you want to avoid `sorted(candidates.keys())`,
- you want bounded `O(k)` auxiliary memory,
- one pass is enough and no full ordering is needed.

### What is missing from the observations

The observations do not show:

- the body of `_sample_beliefs`,
- whether it handles `budget >= len(belief_ids)`,
- how it initializes and uses `rng`,
- whether it validates `budget`,
- whether it converts non-list iterables,
- whether the output order is stable or randomized,
- whether the API call sites could use `_sample_beliefs` instead of `random.sample`.

The tests at `tests/test_derive.py:484`, `490`, and `497` cover under-budget, over-budget, and reproducibility for `_sample_beliefs`, and `tests/test_derive_budget.py:234` and `:246` cover budget and determinism for sample mode. Those tests are the next best place to confirm intended behavior.

## Topics to Explore

- [function] `reasons/derive.py:_sample_beliefs` — Inspect the reservoir loop, RNG usage, budget edge cases, and whether it accepts arbitrary iterables.
- [file] `reasons/api.py` — Review the four `random.sample(sorted(candidates.keys()), sample)` call sites and whether candidate sizes make the sort/materialization expensive.
- [file] `tests/test_derive.py` — Confirm expected under-budget, over-budget, and reproducibility behavior for `_sample_beliefs`.
- [file] `tests/test_derive_budget.py` — Check the sampling budget and determinism tests in `TestSampling`.
- [general] `candidate-key-materialization` — Determine whether `sorted(candidates.keys())` is the dominant memory/time cost in the API sampling paths.

## Beliefs

- `sample-beliefs-defined-in-derive-py` — `_sample_beliefs` is defined in `reasons/derive.py` at line 172.
- `sample-beliefs-docstring-claims-uniform-reservoir-sampling` — The docstring at `reasons/derive.py:175` states it uses reservoir sampling to get a uniform random subset.
- `api-sampling-sorts-candidate-keys-before-random-sample` — Four `random.sample` call sites in `reasons/api.py` pass `sorted(candidates.keys())` as the population at lines 4960, 5101, 5321, and 5612.
- `derive-tests-cover-sample-beliefs-budget-and-reproducibility` — `tests/test_derive.py` has tests for under-budget, over-budget, and reproducible `_sample_beliefs` at lines 484, 490, and 497.
- `derive-budget-tests-cover-sample-mode-budget-and-determinism` — `tests/test_derive_budget.py` has `TestSampling` tests for budget and determinism at lines 234 and 246.
