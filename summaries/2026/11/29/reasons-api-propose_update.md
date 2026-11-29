---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Function: propose_update in reasons/api.py

# `propose_update` — Explanation

## Purpose

`propose_update` is a **batch LLM-analysis entrypoint** in the `reasons` functional API. It loads the current belief network, filters to eligible IN beliefs, sends the surviving set to an LLM (via `reasons.propose_update.propose_updates`), and returns the LLM's structured suggestions ("update" / "retract") together with the **cascade impact** of retracting each proposed node.

Despite the name (and despite being in the same family as `propose_retraction`, `propose_supersession`, `propose_addition`, `propose_nogood`), it **does not create any row in the `proposals` table**. It only produces a *candidate list*. Persisting happens later through `store_llm_proposals`, which converts the output of this function into concrete pending proposals.

It exists to separate two concerns:
1. "What does an LLM think should change?" (this function).
2. "Record that suggestion operationally so a human can accept/reject it" (`store_llm_proposals` + `propose_*`).

## Contract

- **Preconditions**: A readable database exists at `db_path` (or the caller accepts the exceptions from `export_network`). The environment can talk to the chosen LLM (`model`) within `timeout`.
- **Postconditions**:
  - The network and the `proposals` table are **unchanged**.
  - The returned dict contains an LLM proposal list, a cascade dict keyed by proposed node ID, the count of reviewed beliefs, and a timestamp.
  - `reviewed == len(sorted(candidates))` after all filters.
- **Invariants**:
  - Only beliefs with `truth_value == "IN"` in the exported network are eligible candidates (even when `belief_ids` names OUT nodes — they are silently dropped).
  - Every entry in `cascades` has a key that is present in the exported `nodes` map; missing/hallucinated IDs from the LLM are skipped from cascade computation but **not** removed from `proposals`.

Assumptions not enforced by the type system:
- `_propose` is assumed to return `list[dict]` where each element has an `"id"` key.
- `export_network` is assumed to include `truth_value` and `metadata` for each node.
- `stale_reason` being set in metadata is assumed to mean "stale" — no schema enforces it.
- The LLM is assumed to return IDs that actually exist in the network (the function is defensive about it but does not validate coherently across `proposals` and `cascades`).

## Parameters

| Name | Type | Default | Meaning | Edge cases |
|---|---|---|---|---|
| `belief_ids` | `list[str] \| None` | `None` | Subset restriction. | Empty list is **falsy** → no filtering happens. Passing `[]` means "process all IN beliefs", **not "process none"**. |
| `model` | `str` | `"claude"` | LLM model name passed through. | Unknown values are the LLM layer's problem. |
| `timeout` | `int` | `600` | LLM timeout in seconds. | `600` matches the "large batch" nature of this function (bigger than `review_beliefs`'s `300`). |
| `stale_only` | `bool` | `False` | Restrict to `metadata.stale_reason` nodes. | Checked via `(v.get("metadata") or {}).get("stale_reason")` — requires a truthy value. |
| `namespace` | `str \| None` | `None` | Namespace filter (prefix match). | `""` is special: means "non-namespaced" (`":" not in id`). `None` disables filter entirely. |
| `sample` | `int \| None` | `None` | Random subsample size. | `random.sample(...)` (no seed) — **non-deterministic**. Sample only applies when `len(candidates) > sample`. `sample=0` returns `{}`? Actually: `if sample is not None and len(candidates) > sample` → with `sample=0`, slice to `random.sample(keys, 0)` = empty list. |
| `on_batch` | `Callable \| None` | `None` | Progress callback passed to the LLM layer. | Signature is defined by `_propose`, not by this function. |
| `db_path` | `str` | `DEFAULT_DB` | Path to the SQLite DB. | Postgres is **not** supported here — no `pg_conninfo` parameter, unlike most sibling functions. |

## Return Value

```python
{
    "proposals": [...],        # LLM output: dicts with 'id', 'action', etc.
    "cascades": {node_id: <what_if_retract result>},
    "reviewed": int,           # len(review_ids)
    "timestamp": str,          # local-time ISO8601, seconds precision
}
```

The **docstring only documents `proposals`, `reviewed`, `timestamp`** — `cascades` is present but undocumented. Callers who care about impact analysis must read `result["cascades"]`.

Each `cascades[id]` value is what `what_if_retract` returns:
```python
{"node_id": ..., "already_out": bool, "retracted": [...],
 "restored": [...], "total_affected": int}
```

Note: the cascade is computed even for **update** proposals, not just retractions. The analysis reflects "what if you retracted the old belief," which is the first half of supersede's effect. For a pure update, you also need to think about the new node's outlist interactions — not captured here.

## Algorithm

1. **Lazy import** of `propose_updates as _propose` from `.propose_update`. Local import keeps import-time cost low and avoids a circular import (`propose_update` needs network definitions).
2. **Export the network**: `export_network(db_path=db_path)` returns a serializable dict with all nodes. This is a **read-only** path through `_with_network` (cacheable).
3. **Filter to IN beliefs only**: `{k, v for ... if v["truth_value"] == "IN"}`. OUT beliefs are unconditionally excluded — `belief_ids` can't override this.
4. **Apply `belief_ids` subset**: `if belief_ids:` (recall: `[]` is falsy → no-op).
5. **Apply `stale_only`**: `metadata.stale_reason` truthy check.
6. **Apply `namespace`**: `""` → non-namespaced; other string → `id.startswith(f"{ns}:")`.
7. **Apply `sample`**: `random.sample(sorted(candidates.keys()), sample)` — sorted so member selection is deterministic given the random seed, but the sample itself is nondeterministic.
8. **Sorted `review_ids`** for deterministic downstream ordering.
9. **Enrich every exported node with `dependents`**: `export_network` does **not** include reverse edges, but the LLM prompt benefits from knowing how many beliefs rest on each candidate. Opens a **second** `_with_network(db_path)` context — cheap because of the module-level cache, but this could surprise someone reading for performance.
10. **Delegate to `_propose(...)`**: batches the LLM call, honoring `model`, `timeout`, `on_batch`.
11. **Per-proposal cascade**: for each LLM proposal, if the proposed `id` exists in `nodes`, run `what_if_retract` and store. Swallows `KeyError` — so a hallucinated ID is quietly omitted from cascades (but remains in `proposals`).
12. **Stamp local time** with `datetime.now().isoformat(timespec="seconds")` — note this is **naive local time**, unlike `propose_retraction`/`propose_supersession` which use `datetime.now(timezone.utc)`. Minor inconsistency worth knowing.
13. Return the wrapped dict.

## Side Effects

- **Reads** the database multiple times: once inside `export_network`, once inside the `_with_network` block for dependents, once per proposal inside `what_if_retract`. The mtime-keyed `_network_cache` deduplicates the actual disk I/O when the file is unchanged.
- **Calls the LLM** (external network I/O) via `_propose`.
- **Writes to `stderr`** indirectly — `_propose` (via the LLM runner) prints per-batch progress, as seen elsewhere in the file.
- **Mutates the local `nodes` dict** in place: `nodes[nid]["dependents"] = sorted(...)`. This is the caller's copy, not shared state.
- **No DB writes** — no `Storage.save`, no `INSERT`, no proposals-table touch.

## Error Handling

| Source | Behavior |
|---|---|
| `export_network` with missing DB | Propagates — caller sees `sqlite3.OperationalError` / `Storage` error. No pre-check. |
| `_propose` LLM failure | Propagates. No try/except. |
| LLM returns `id` not in `nodes` | `if p["id"] not in nodes: continue` → omitted from `cascades`. **Not removed from `proposals`.** Caller must handle. |
| `what_if_retract` raising `KeyError` (node disappeared between export and call) | Silently swallowed. |
| Other `what_if_retract` exceptions | Propagate. |
| Empty candidate set | Still calls `_propose(nodes, belief_ids=[], ...)` — behavior depends on the LLM layer. It does **not** short-circuit to an empty result. |

There is no validation that `proposals` and `cascades` reference consistent IDs. `store_llm_proposals` will independently skip invalid IDs (raising `KeyError`/`ValueError` from `propose_retraction`/`propose_supersession`), so bad LLM suggestions fail safe downstream — but the caller of `propose_update` alone sees inconsistent keys.

## Usage Patterns

Typical flow:

```python
out = propose_update(
    stale_only=True,
    namespace="agent-x",
    model="claude",
    db_path="reasons.db",
)
# → review out["proposals"] and out["cascades"]

stored = store_llm_proposals(out, proposer="agent-x")   # writes pending proposals
# → list_proposals / show_proposal / accept_proposal / reject_proposal
```

Caller obligations:
- Check `out["cascades"][id]["total_affected"]` before trusting an LLM proposal — a "retract" of a hub node can cascade hundreds of beliefs.
- Do **not** treat `propose_update` output as state — persist it via `store_llm_proposals` if you want it to survive.
- Guard the `[]` vs `None` distinction for `belief_ids`.
- For batch runs, pass `on_batch` to surface progress to a UI/CLI.

## Dependencies

Internal:
- `reasons.api.export_network` — full network serialization.
- `reasons.api._with_network` — read-only cached network context.
- `reasons.api.what_if_retract` — cascade impact simulation (also read-only).
- `reasons.propose_update.propose_updates` — LLM batching + prompt construction (lazy import).

External:
- `datetime.datetime` (module-level import).
- `random` (local import in the sample branch).
- The `sqlite3` DB at `db_path` (via `Export`/`_with_network`, no direct import here).

Downstream consumers (not dependencies, but worth knowing):
- `reason.api.store_llm_proposals`, `propose_retraction`, `propose_supersession`.

## Topics to Explore

- [file] `reasons/propose_update.py` — The actual LLM prompt, batching, and response parsing that `propose_update` delegates to; where model/timeout/on_batch are consumed.
- [function] `reasons/api.py:store_llm_proposals` — The bridge that turns this function's output into rows in the `proposals` table; contains the action-dispatch and skip logic that pairs with this function's output shape.
- [function] `reasons/api.py:what_if_retract` — The cascade simulator invoked per proposed node; understand `retracted` vs `restored` and its cost model.
- [function] `reasons/api.py:accept_proposal` — The end-to-end terminal state after a proposal moves from "proposed" to "applied"; shows drift detection and re-validation semantics.
- [general] `naive-vs-utc-timestamps-in-reasons` — `propose_update` writes local naive timestamps while `propose_retraction` writes UTC; a comparison of how the two coexist in one DB is worth a grep.

## Beliefs

- `propose-update-does-not-write-proposals` — `propose_update` never inserts into the `proposals` table; it must be followed by `store_llm_proposals` for persistence.
- `propose-update-filters-to-in-truth-value-only` — Any node whose `truth_value != "IN"` is unconditionally excluded before LLM evaluation, even if named explicitly in `belief_ids`.
- `propose-update-requires-what-if-retract-for-cascades` — Cascade impact is produced exclusively by calling `what_if_retract` on each LLM-proposed node ID.
- `propose-update-empty-belief-ids-means-all-in-nodes` — Because the check is `if belief_ids:` (falsy test), passing an empty list is equivalent to `None`, processing every IN belief.
- `propose-update-enriches-export-with-dependents` — The function mutates the local `nodes` dict to add a `dependents` list before invoking the LLM, because `export_network` does not include reverse edges.
