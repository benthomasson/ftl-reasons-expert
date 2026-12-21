---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Investigate whether one covered node can be referenced by multiple summaries and how `summarized_by` supports that.

# Can one covered node be referenced by multiple summaries?

**Yes — and the design of `summarized_by` as a list-valued, append-only metadata field is precisely what enables it.** The one exclusivity rule in the summarize flow applies to *summary IDs*, not to *coverage*. Here's the evidence.

## The mechanism: read-append-write in `Network.summarize`

The critical code is `reasons/network.py:804-809`:

```python
# Mark the summarized nodes as covered
covered = self.nodes[nid].metadata.get("summarized_by", [])  # 806
if summary_id not in covered:                                # 807
    covered.append(summary_id)                               # 808
self.nodes[nid].metadata["summarized_by"] = covered          # 809
```

Every design choice here only makes sense if the field is meant to accumulate multiple summaries:

- **Line 806 — `.get("summarized_by", [])`**: the field is treated as a *collection* with an empty default. The first summary covering `nid` initializes the list; every subsequent summary extends it. A single-summary design would be a plain assignment: `metadata["summarized_by"] = summary_id`.
- **Line 808 — `.append(...)`**: nothing is removed or replaced. If node `"a"` is covered by `"s1"` and later by `"s2"`, the list becomes `["s1", "s2"]` — prior coverage survives.
- **Line 807 — the membership guard**: makes the write idempotent (e.g., if the same node ID appears twice in `over`). This guard is only necessary *because* the container holds multiple entries.
- **What's absent**: there is no `if covered: raise` check and no clobbering assignment. The path is strictly add-only.

## What's exclusive vs. what isn't

The only exclusivity enforced is on summary *identity*: `test_duplicate_summary_raises` (`tests/test_summarize.py`) shows a second `net.summarize("s", ...)` with an existing ID raises `ValueError`. There is no counterpart preventing `summarize("s2", over=["a"])` after `summarize("s1", over=["a"])` — the visible code yields `net.nodes["a"].metadata["summarized_by"] == ["s1", "s2"]`. One caveat: we only see lines 804-809 of the method, so an earlier exclusivity check can't be *fully* ruled out — but such a check would render the guard at line 807 nearly dead code.

## Both backends implement the same semantics

`reasons/pg.py:1788-1791` mirrors the identical read-default / write-list shape in the Postgres path:

```python
covered = meta.get("summarized_by", [])   # 1788
...                                       # 1789-1790 (not shown; presumably guard + append)
meta["summarized_by"] = covered           # 1791
```

`tests/test_pg.py:1180` asserts membership after the PG flow, and `tests/test_summarize.py:157` asserts the list survives a `Storage` save/load round trip. So multi-summary coverage is backend-independent and persistent, not an in-memory quirk.

## How the multi-entry list behaves downstream

Two important consequences:

1. **Truth maintenance never consults `summarized_by`.** Each summary carries its own SL justification over its covered nodes (`test_summary_depends_on_covered_nodes`: `j.type == "SL"`, `antecedents == {"a", "b"}`). If a node is shared by two summaries, both have SL antecedents on it; retracting the node takes *both* summaries OUT via normal justification propagation (`test_summary_out_when_covered_node_out`, `test_summary_restored_when_covered_restored`). Multi-coverage is therefore automatically consistent with no special handling.

2. **`compact()` hides via the *forward* index, not `summarized_by`.** In `reasons/compact.py:116-129`, the hide-set is built from each summary's `summarizes` metadata (`net.nodes["s"].metadata["summarizes"]`, per `test_create_summary`):

   ```python
   covered_by_summary: set[str] = set()                            # 116
   for covered_id in summarizes:                                  # 123
       covered_by_summary.add(covered_id)                         # 124
   ...
   n for n in regular_nodes if n.id not in covered_by_summary     # 129
   ```

   Because it's a set, a node covered by two summaries is added twice and deduped — hiding works regardless of coverage count. Notably, across all gathered usages, **`summarized_by` has no production read site**: the only reads are its own maintenance code and test assertions. It currently functions as a maintained reverse index ("which summaries cover X?") that nothing consumes at runtime.

## What the observations don't establish

- **No test exercises the one-node-two-summaries case.** Every test in `test_summarize.py` uses a single summary. Multi-summary support is an architectural consequence of the list + append + no-exclusivity-check pattern, not a tested guarantee.
- The full `summarize` method body and `pg.py:1789-1790` weren't read; the PG guard/append is inferred from structural parallelism.
- `compact.py` lines 117-122 (the outer loop and any IN/OUT filtering) weren't observed. `test_out_summary_does_not_hide` implies OUT summaries don't hide covered nodes, so with mixed-status coverage ("s1" IN, "s2" OUT over the same node) the natural behavior would be "hidden if any covering summary is IN" — but that's unconfirmed inference.
- No removal/cleanup path is visible: if a summary node can be deleted, stale IDs could accumulate in `summarized_by`.

## Topics to Explore

- [function] `reasons/network.py:summarize` — Read the full method to confirm there's no earlier exclusivity check when a node is already covered by another summary, and to see how `summarizes` metadata and the SL justification are written relative to lines 804-809.
- [file] `reasons/compact.py` — The covered-set construction (lines ~110-130) is only partially visible; check whether it filters to IN summaries and what happens when one node is covered by both an IN and an OUT summary.
- [function] `reasons/pg.py:summarize` — Verify lines 1789-1790 implement the same membership guard and append as network.py:807-808; the observations only show the read (1788) and write (1791).
- [general] `summarized_by-readers` — Search the full repo for consumers of `summarized_by` beyond summarize maintenance and tests; current evidence suggests it's a write-only reverse index.
- [general] `summary-lifecycle` — Whether summaries can be deleted or re-scoped, and whether anything removes their IDs from covered nodes' `summarized_by` lists (stale-entry risk).

## Beliefs

- `covered-node-has-summarized_by-list` — Each covered node stores `metadata["summarized_by"]` as a list of summary IDs (not a single ID), so one node can be referenced by multiple summaries simultaneously.
- `summarize-appends-idempotently` — `Network.summarize` appends the new summary ID to each covered node's existing `summarized_by` list (guarded by the membership check at network.py:807) rather than overwriting it, preserving earlier coverage.
- `duplicate-summary-id-causes-valueerror` — Re-calling summarize with an existing summary ID raises ValueError, but covering an already-covered node with a different summary raises no error in the visible code path.
- `pg-summarize-mirrors-summarized_by-maintenance` — The Postgres path (pg.py:1788-1791) maintains `summarized_by` with the same list-based read-modify-write pattern as the in-memory Network, so multi-summary coverage is backend-independent and survives storage round trips.
- `compact-hides-via-forward-summarizes-index` — `compact()` builds its hide-set from summary nodes' `summarizes` metadata (compact.py:123-124), not from `summarized_by`, leaving `summarized_by` without any production read site in the observed code.
