---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Commit history and PR discussion may reveal whether the absence of caching was deliberate or incidental.

# Commit history and PR discussion may reveal whether the absence of caching was deliberate or incidental

## The short answer

The observations **cannot confirm or deny** this directly — there are zero commit messages, PR bodies, or review comments in the gathered data. What they *do* provide is a set of strong circumstantial signals that the caching work was **deliberate and planned as a named feature branch**, plus one documentation gap (`CHANGELOG.md`) that only commit/PR history can explain. The claim is testable, but the evidence needed to test it was not collected.

## What the observations actually contain (direct evidence)

The only artifacts that are literally history, as opposed to current source, are Git refs:

- `.git/packed-refs:26` — `4af7e26754d8cd7d567b327dcb9ed56fe8271c54 refs/remotes/origin/feature/network-cache`
- `.git/FETCH_HEAD:27` — the same SHA for `branch 'feature/network-cache' of github.com:benthomasson/ftl-rea`

A remote branch named **`feature/network-cache`** is a fairly loud signal: someone created a branch specifically to add caching to the network layer. Branches don't get named that by accident, and `feature/` implies an intentional feature-scoped effort rather than a drive-by edit. This tilts the hypothesis toward *deliberate*.

But note what this does **not** tell us:
- Whether that branch was merged, rebased, abandoned, or superseded by the current implementation.
- What the commit messages on that branch say (no `.git/logs`, no `git log` output).
- Whether the PR that carried it had discussion about trade-offs (invalidation strategy, memory, mtime checks).

## Indirect evidence: the cache is heavily and specifically tested

`tests/test_network_cache.py` (214 lines) is not the kind of file that appears incidentally. Its tests encode design intent that only makes sense if caching was consciously thought through:

| Test | Line-ish | What it demonstrates |
|---|---|---|
| `test_read_populates_cache` | ~20 | Reads warm the cache keyed by db path |
| `test_cached_read_skips_storage` | ~35 | `net1 is net2` — identity reuse, not just equality |
| `test_write_loads_fresh` | ~50 | `_with_network(db, write=True)` deliberately bypasses the cache |
| `test_external_modification_invalidates_cache` | ~85 | mtime-based invalidation via `os.utime` |
| `test_write_exception_does_not_poison_cache` | ~135 | Dirty network must not enter `_network_cache` on exception |
| `test_what_if_retract_does_not_corrupt_cache` | ~175 | `what_if_*` mutates a copy, not the cached original |

The module docstring itself — *"Tests for the in-memory network cache in `_with_network`"* — names the integration point. This is a designed contract (read-shared/write-fresh, mtime invalidation, copy-on-read for simulations), not an accidental `functools.lru_cache` sprinkled somewhere. Deliberate.

## Indirect evidence: contrast with the embedding cache in `reasons/cluster.py`

The cluster cache shows what an *explicitly documented* cache decision looks like in this codebase:

- `reasons/cluster.py:41` — `self._cache = {}`
- `reasons/cluster.py:44` — docstring: *"Embed belief texts, using cache for previously seen beliefs."*
- `reasons/cluster.py:53–68` — explicit `uncached_ids` / `uncached_texts` batching, then a single `self.model.encode(uncached_texts, ...)` call — i.e. caching exists to batch and avoid repeated embedding calls, not just avoid repeats.
- `reasons/cluster.py:91, 99` — `cache=None, model_name=DEFAULT_MODEL` parameter documented as *"optional ClusterCache for embedding reuse"*.
- `reasons/cluster.py:115–118` and `:171–174` — when `cache is None`, a `ClusterCache(model_name)` is constructed on demand.

So caching in this project is **opt-in via a `None` default**, with the decision documented inline. If the same style was followed for the network layer, the absence of a cache in `reasons/network.py` (the class holds only mutable state: `nodes`, `nogoods`, `repos`, `log`, `meta`) is likely because caching was moved to the API boundary (`reasons.api._with_network`) rather than baked into the core class — a deliberate layering choice, consistent with `Network._rebuild_dependents` being documented as *"the single canonical implementation"* (a strong invariant that a cache must not violate).

## Counter-evidence / gaps in the observations

Two things cut the other way and are exactly why commit/PR history is needed:

1. **`CHANGELOG.md` has no caching entry.** The file covers 0.1.0 → 0.18.0 (140 lines) and lists features like access tags, `--any` justifications, `import-agent`, and `deduplicate` — but nothing about a network cache, despite `tests/test_network_cache.py` existing. Either the cache shipped under a differently-worded entry, was merged after 0.18.0, or the changelog was never updated. Only `git log CHANGELOG.md` can distinguish these.
2. **No in-code acknowledgement of a decision.** The `design_decision_terms` search (`deliberate|incidental|performance|memoize|TODO|FIXME`) found only 8 matches, and **none** are about caching: four are git hook sample boilerplate, and the rest are incidental occurrences of the word "performance" inside test belief *text* (`tests/test_cluster.py:60`, `tests/test_api.py:1162,1178,1186`). There is no `# TODO: add cache`, and equally no `# deliberate: no cache here` comment. Absence of a marker is compatible with *either* deliberate deferral *or* oversight.
3. **The `cach` grep is mostly noise.** The pattern produced 365 matches, but the first seven are `.git/hooks/*.sample` files matching `--cached` (a Git flag), plus `.gitignore` `__pycache__/` and `.pytest_cache/`. The substantive matches are confined to `reasons/cluster.py` and `tests/test_network_cache.py`. So "365 cache mentions" is not evidence of broad caching; it's evidence of two caching subsystems.

## What is missing to actually settle the question

To test the claim properly, the following should be collected (none are present in the observations):

- `git log --all --oneline --grep=cach` and `git log --all -S"_network_cache"`
- `git show --stat 4af7e26754d8cd7d567b327dcb9ed56fe8271c54` and the diff `main...feature/network-cache`
- `git log -p -- reasons/cluster.py` around the `ClusterCache` introduction
- The PR body/review thread for whichever PR merged `_network_cache` (CHANGELOG references PR numbers like `#38`, `#42`, `#16`, `#17` elsewhere, so the project does use PR numbers — the cache PR's number could be recovered from the merge commit)
- Whether `feature/network-cache` is stale (compare its commit date to `origin/main`)

**Verdict from the available evidence:** *probably deliberate* — a named feature branch and a dedicated, contract-heavy test file are not incidental artifacts — but the changelog gap and the total silence of the codebase on *why* the cache lives in `reasons/api.py` instead of `reasons/network.py` mean the reasoning itself is only recoverable from commit messages and PR discussion.

## Topics to Explore

- [general] `git log --all --grep=cache --oneline` — Surfaces the commit messages and dates for both `feature/network-cache` and `ClusterCache`; the fastest way to confirm whether the cache work was deliberate and when it landed.
- [repo] `feature/network-cache@4af7e26754d8cd7d567b327dcb9ed56fe8271c54` — Diff this remote branch against `main` to see the intended scope of network caching and whether it was fully merged.
- [function] `reasons/api.py:_with_network` — The actual cache integration point (imported by `tests/test_network_cache.py`); contains the read-shared/write-fresh and mtime logic that the tests assert on.
- [file] `reasons/cluster.py` — `ClusterCache` (lines 41–74) is the codebase's model for a documented, opt-in cache; use it as the stylistic baseline when judging whether the network cache was equally considered.
- [file] `CHANGELOG.md` — Explains the documentation gap: determine whether the cache was omitted from release notes because it postdates 0.18.0, was undocumented, or shipped under different wording.

## Beliefs

- `network-cache-lives-in-api-layer` — Network caching is implemented in `reasons.api` (`_network_cache`, `_with_network`, `clear_network_cache`), not inside the `Network` class in `reasons/network.py`.
- `write-context-prevents-cache-poisoning` — `test_write_exception_does_not_poison_cache` asserts that a `_with_network(db, write=True)` context raising an exception leaves the prior cached network intact.
- `cache-invalidation-requires-mtime-change` — `test_external_modification_invalidates_cache` asserts the cache entry's stored mtime differs after `os.utime`, meaning invalidation is mtime-based rather than content-based.
- `what-if-copies-protect-cache` — `what_if_retract` and `what_if_assert` operate on a network copy, leaving the cached originals' truth values at `IN` (`test_what_if_retract_does_not_corrupt_cache`).
- `cluster-cache-is-opt-in` — Both cluster entry points default `cache=None` and construct `ClusterCache(model_name)` on demand (`reasons/cluster.py:115-116` and `:171-172`).
- `changelog-omits-network-cache` — No entry in `CHANGELOG.md` through version 0.18.0 mentions a network cache.
