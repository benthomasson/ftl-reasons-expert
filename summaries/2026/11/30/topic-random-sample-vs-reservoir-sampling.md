---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Useful for understanding the docstring mismatch and the tradeoffs between `random.sample` and true reservoir sampling.

## What the mismatch is

The important mismatch is in `reasons/derive.py:_sample_beliefs`:

- `reasons/derive.py:172` defines `_sample_beliefs(belief_ids, budget, rng=None)`.
- `reasons/derive.py:173` says: “Randomly sample up to budget belief IDs.”
- `reasons/derive.py:175` says: “Uses reservoir sampling to get a uniform random subset.”
- `reasons/derive.py:181` actually does: `return rng.sample(belief_ids, budget)`.

`rng.sample` is `random.Random.sample`, not reservoir sampling. It samples `budget` distinct items without replacement from a materialized population and requires `budget <= len(belief_ids)` unless a guard exists in the unseen lines between 176 and 180. The “uniform random subset” part is generally accurate for `rng.sample`; the “Uses reservoir sampling” claim is not.

The same pattern appears elsewhere:

- `reasons/cluster.py:141` and `reasons/cluster.py:194` use `rng.sample(members, alloc)`.
- `reasons/api.py:4574`, `4715`, `4935`, and `5226` use `random.sample(sorted(candidates.keys()), sample)`.
- The only observed occurrence of “reservoir” is the docstring at `reasons/derive.py:175`; no reservoir implementation is visible.

Also, the observations do not show tests asserting sampling behavior. The sampling test search returned zero matches, and the only nearby test mention is `tests/test_derive.py:498` importing `random`.

## `random.sample` vs true reservoir sampling

| Concern | `random.sample` / `Random.sample` | True reservoir sampling |
|---|---|---|
| Input requirement | Needs a sequence/set with known length, e.g. list, set, sorted keys | Works on any iterable, including generators/streams |
| Memory | Needs the population available; may copy it, e.g. set to tuple | O(k) memory for reservoir of size `k` |
| Time | Built-in and fast for in-memory collections | O(n) single pass, often slower per item in Python |
| `k > len(population)` | Raises `ValueError` | Can return all `n` items |
| Uniformity | Produces a uniform `k`-subset without replacement | Algorithm R can produce a uniform `k`-subset |
| Best use case | Population already in memory and size known | Large, unknown-size, or streaming input |
| Reproducibility | Deterministic with `random.Random(seed)` | Also deterministic with the same seeded RNG, but different output sequence |

The tradeoff in this codebase is straightforward:

- If `belief_ids` and `candidates.keys()` are already materialized in memory, `rng.sample` / `random.sample` is simple and appropriate.
- If the intent is to support huge or streaming populations with bounded memory, the implementation should actually use reservoir sampling.
- `random.sample(sorted(candidates.keys()), sample)` adds an unnecessary `O(n log n)` sort unless stable ordering across dict insertion order is required for reproducible seeded outputs.
- The “up to budget” contract in `reasons/derive.py:173` implies a guard like `min(budget, len(belief_ids))`; the observations do not show lines 176–180, so that guard is not verifiable from the provided data.

Practical recommendation: either change the `_sample_beliefs` docstring to describe `rng.sample` behavior, or replace `rng.sample` with a real reservoir implementation if streaming/large-input support is required. Add tests for empty input, `budget == 0`, `budget >= len(population)`, seeded reproducibility, and the API call sites.

## Topics to Explore

- [function] `reasons/derive.py:_sample_beliefs` — Inspect lines 176–180 to confirm the `budget <= len(belief_ids)` guard and decide whether to fix the docstring or implement reservoir sampling.
- [file] `reasons/api.py` — Review the four `random.sample(sorted(candidates.keys()), sample)` call sites at lines 4574, 4715, 4935, and 5226 for large-candidate performance and clamping behavior.
- [file] `reasons/cluster.py` — Check whether `rng.sample(members, alloc)` at lines 141 and 194 can receive `alloc > len(members)`.
- [file] `tests/test_derive.py` — Locate or add tests around `_sample_beliefs` and `build_prompt(sample=True)`; only an `import random` at line 498 is observed.
- [general] `reservoir-sampling-algorithm-r` — Review the O(k)-memory streaming sampling algorithm and when it is preferable to `random.sample`.

## Beliefs

- `docstring-claims-reservoir-but-uses-random-sample` — `reasons/derive.py:175` says reservoir sampling, while `reasons/derive.py:181` uses `rng.sample`.
- `random-sample-requires-materialized-population` — `reasons/api.py:4574`, `4715`, `4935`, and `5226` sort and materialize candidate keys before calling `random.sample`.
- `reservoir-mention-is-docstring-only` — The only observed “reservoir” occurrence is the docstring at `reasons/derive.py:175`; no reservoir implementation is visible.
- `sampling-has-no-observed-test-matches` — The gathered test search found zero matches for `random.sample|reservoir|sample`; `tests/test_derive.py:498` only imports `random`.
- `rng-sample-is-not-streaming` — The `rng.sample` calls in `reasons/derive.py:181` and `reasons/cluster.py:141,194` are not streaming reservoir algorithms.
