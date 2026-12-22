---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Determine whether `sorted(candidates.keys())` is the dominant memory/time cost in the API sampling paths.

# Is `sorted(candidates.keys())` the dominant cost in the API sampling paths?

**Short answer: No — and more fundamentally, the expression doesn't appear to exist in this codebase at all.** A cost that doesn't exist can't dominate anything. Here's the evidence, what the sampling paths *actually* do, and where the real costs live.

## The premise fails on the evidence

Two independent searches came back empty:

- `locate_sorted_candidates_calls` (pattern `sorted\(candidates`): **0 matches**
- `find_candidates_construction` (pattern `candidates\s*=`): **0 matches**

So no `candidates` dict is constructed or sorted anywhere the greps covered. Meanwhile, the `sampl` grep (147 total matches) shows sampling logic concentrated in exactly three files — `reasons/derive.py`, `reasons/cluster.py`, and `reasons/mcp_server.py` — none of which reference a `candidates` variable. Note that `reasons_lib/api.py` and `reasons_lib/llm.py` are 3-line re-export shims; the real API is `reasons/api.py` (6,702 lines, of which only the first 200 were read).

## What the API sampling paths actually do

1. **Entry points:** `reasons/mcp_server.py:270` declares `sample: int = 0` ("Randomly sample N beliefs (0 for all)", line 282). `reasons/derive.py:438` declares `build_prompt(..., budget=300, sample=False, seed=None, cluster=False)`, passing the flags through at line 532 and recording them in stats at line 580.
2. **The choke point:** all random sampling funnels through `_sample_beliefs` (`reasons/derive.py:172`), which at line 181 does `rng.sample(belief_ids, budget)`. Call sites: line 289 (agent budget), line 306 (remaining local budget), and line 325, where flattened `(key, text)` pairs in `all_items` are sampled, reduced to a `sampled_keys` set, and used to filter `groups[prefix]` at line 328.
3. **Cluster variant:** with `cluster=True` (`derive.py:195`), `reasons/cluster.py` runs KMeans (seed documented at `cluster.py:97`) and does per-cluster `rng.sample(members, alloc)` at lines 141 and 194.

Crucially, sorting isn't even *on* the sampling path: `derive.py:193` documents the **default** behavior as "alphabetical truncation" (i.e., sort + slice), and `sample=True` *replaces* that with `rng.sample` (`derive.py:288-289`). The RNG is only constructed when sampling (`derive.py:206`).

## Where the cost actually lives

Ranked by likely dominance (static analysis — no profiling data was gathered):

1. **Whole-network load and retention.** `reasons/api.py`'s `_with_network` loads the full `Network` via `Storage.load()` and parks it in `_network_cache: dict[str, tuple[float, Network]]`, keyed by `(db_path, mtime)`. Read-only calls reuse the cached graph. This is the elephant: the entire belief graph held in RAM across calls.
2. **Write-path snapshots.** With pubsub subscribers, `_Ctx.__enter__`/`__exit__` build two O(n) dicts of `{node_id: truth_value}` (`_before` and `after`).
3. **Pool materialization before sampling.** `_sample_beliefs` requires fully materialized inputs — `belief_ids` lists, and especially `all_items` at `derive.py:325`, which pairs every belief key with its text. That flatten is O(total belief text) in memory *before* sampling even starts. `sampled_keys` is only O(k).
4. **`rng.sample` itself.** Expected O(k) extra memory/time when the population is large (index-rejection sampling); it copies the population (O(n) memory) only when you're sampling a large fraction of a small population. Cheap relative to items 1–3.

Even hypothetically, a `sorted(d.keys())` would be O(n log n) time / O(n) memory — the same order as the materialized pools and dominated by the network load. "Dominant" was never plausible for it here.

## One discrepancy worth flagging

`_sample_beliefs`'s docstring (`derive.py:175`) claims "Uses reservoir sampling," but line 181 is `rng.sample(belief_ids, budget)`. Reservoir sampling would permit O(k) memory over a stream; the actual implementation requires the full input list to exist. If anyone's cost model assumes "sampling is O(k) memory," that's the docstring talking, not the code.

## What the evidence doesn't show

- Only 200 of `reasons/api.py`'s 6,702 lines were read. The API-level derive function — where an MCP `sample: int` gets translated into derive's `sample: bool` — is unobserved.
- The `sampl` grep found 147 matches but displayed only a subset; sampling sites inside `reasons/api.py` itself (if any) weren't enumerated.
- No general `sorted(` search was run — only `sorted(candidates`. If the underlying concern is "is key-sorting a bottleneck anywhere," sort sites haven't been enumerated.
- `reasons/pg.py` (`PgApi`, reached via `_pg_dispatch` in `reasons/api.py`) is unobserved; the Postgres backend may implement sampling with entirely different costs.
- No runtime measurements exist. "Dominant" is ultimately an empirical claim.

**Verdict:** `sorted(candidates.keys())` is not the dominant cost in the API sampling paths — it doesn't exist in the searched code. The plausible dominators are the cached full-`Network` load in `reasons/api.py` and the O(total-text) belief-pool materialization at `reasons/derive.py:325`, with `rng.sample` itself a minor linear cost.

## Topics to Explore

- [file] `reasons/api.py` — 6,702 lines with only the first 200 read; the API-level derive/sampling functions and the MCP-to-derive parameter translation live in the unread bulk, and would settle whether any candidate-set construction happens there.
- [function] `reasons/derive.py:_sample_beliefs` — The single choke point for all random sampling; verify the docstring-vs-implementation mismatch (reservoir vs `rng.sample` at line 181) and measure its actual cost.
- [function] `reasons/api.py:_with_network` — The network load/cache lifecycle; likely the true dominant memory holder on every API call, including sampling paths.
- [file] `reasons/mcp_server.py` — Lines 270–282 expose `sample: int = 0`; trace how an integer count maps onto derive's boolean `sample` flag (`derive.py:438`) — a potential contract mismatch.
- [general] `profiling-sampling-paths` — No timing or memory data exists in these observations; profile derive with `sample` on/off to empirically confirm what dominates.

## Beliefs

- `codebase-lacks-sorted-candidates-keys` — Greps for `sorted(candidates` and `candidates =` returned zero matches, so no `candidates` dict is constructed or sorted in the searched code.
- `sampling-replaces-alphabetical-truncation` — When `sample=True`, the derive pipeline replaces the default sorted "alphabetical truncation" (`derive.py:193`) with `rng.sample` (`derive.py:288-289`, `305-306`), so sorting is absent from sampling paths.
- `sample-beliefs-docstring-contradicts-implementation` — `_sample_beliefs` (`derive.py:172`) claims reservoir sampling in its docstring (line 175) but implements `rng.sample(belief_ids, budget)` at line 181, requiring the full input list in memory.
- `network-cache-retains-full-network-across-calls` — `reasons/api.py`'s `_with_network` stores the entire loaded `Network` in `_network_cache` keyed by `(db_path, mtime)` and reuses it for read-only calls while the DB file is unmodified.
- `mcp-sample-count-diverges-from-derive-sample-flag` — `reasons/mcp_server.py:270` declares `sample: int = 0` while `reasons/derive.py:438` declares `sample=False` (bool), so the MCP layer and derive layer use different types for the sampling parameter.
