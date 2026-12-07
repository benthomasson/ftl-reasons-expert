---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Function: summarize in reasons/network.py

## `summarize` (in `reasons/network.py`)

### Purpose

`Network.summarize` creates a new node that *abstracts over* an existing set of nodes. The summary node's meaning is expressed as a single **SL justification** whose antecedents are exactly the nodes being summarized. This gives the summary an automatically maintained truth value — it is `IN` iff every covered node is `IN` — and it registers as a dependent of each covered node so that propagations flow into it.

It also writes a back-reference (`metadata["summarized_by"]`) onto each covered node so consumers can later decide which nodes to elide in a compact representation (saving tokens while keeping the high-level picture). In the TMS formalism, this is a derived node rather than a premise.

### Contract

**Preconditions (enforced):**
- Every ID in `over` must exist in `self.nodes` (checked before any mutation).
- `summary_id` must *not* exist in `self.nodes`.

**Preconditions (not enforced):**
- `over` need not be non-empty. An empty `over` is accepted and produces a summary whose SL justification is trivially valid (`all([])` is `True`), i.e. the summary is `IN` from creation.
- Duplicate entries in `over` are not rejected; they are repeated in the antecedents list (harmless for `all(...)` checks) but deduplicated in `summarized_by` by the `if summary_id not in covered` guard during the same call — actually no, duplicates would result in the guard succeeding once and failing on the second pass, so only one entry is appended per call. Fine.
- Caller's `over` list is defensively copied via `list(over)` for the antecedent list and metadata, so later mutation of the caller's list won't be reflected in the new node.

**Postconditions:**
- A new `Node` exists in `self.nodes[summary_id]` with one `SL` justification: `antecedents == list(over)`, `outlist == []`, `label == "summarizes"`, and `metadata["summarizes"] == list(over)`.
- The new node is registered as a dependent of each `over` node (via `add_node`), so future truth changes on any antecedent will trigger `_propagate` to recompute the summary.
- Each `over` node's `metadata["summarized_by"]` contains `summary_id` (appended if not already present).
- The new node's `truth_value` is `"IN"` if every `over` node was `"IN"` (or `over` is empty), else `"OUT"`.

**Invariants relied on but not enforced:**
- `metadata["summarized_by"]` is assumed to be a `list[str]`. If a prior caller (or import) left it as a string/tuple, `.append(...)` will raise.
- Because the SL justification has an empty `outlist`, the summary can only go `OUT` when an antecedent goes `OUT`; it cannot be independently retracted by an outlist mechanism.

### Parameters

| Name | Type | Meaning | Edge cases |
|---|---|---|---|
| `summary_id` | `str` | Unique ID for the new summary node | Raises `ValueError` if already present |
| `text` | `str` | Human-readable body of the summary | Empty string is allowed |
| `over` | `list[str]` | Node IDs being summarized (become SL antecedents in order) | Empty ⇒ trivially `IN`; unknown ID ⇒ `KeyError`; duplicates preserved in antecedents |
| `source` | `str = ""` | Optional source attribution forwarded to `add_node` | Affects `_entrenchment` (adds +50 to score) |

### Return value

A `dict`:
```python
{
    "summary_id": str,      # same as argument
    "over": list[str],      # equal to list(over) at call time
    "truth_value": str,     # "IN" or "OUT" as computed by add_node
}
```
The returned `over` is a snapshot, not a live view of `over`. Callers must handle a returned `"truth_value"` of `"OUT"` — this is not an error; it just means at creation time at least one covered node was already OUT.

### Algorithm

1. **Validate antecedents.** Iterate `over`; raise `KeyError(f"Node '{nid}' not found")` on the first missing ID. This is done *before* any mutation so no partial state is left behind.
2. **Validate ID uniqueness.** Raise `ValueError` if `summary_id` already exists. (Redundant with the check inside `add_node`, but placed here so no `metadata["summarized_by"]` writes happen when the ID collides — and importantly, `add_node` also has its own check that raises the same message.)
3. **Delegate creation.** Call `self.add_node(...)` with:
   - `id=summary_id`, `text=text`, `source=source`,
   - one `Justification(type="SL", antecedents=list(over), label="summarizes")`,
   - `metadata={"summarizes": list(over)}`.
   Inside `add_node`:
   - `summary_id` is added to `self.nodes[ant].dependents` for each antecedent present.
   - `created_at`/`updated_at` are auto-populated if absent.
   - Merkle `text_hash`/`content_hash` are computed lazily (imports `reasons.merkle`).
   - `_inherit_access_tags` merges the antecedents' `access_tags` into the summary.
   - `_compute_truth` evaluates the SL justification: valid iff all antecedents are `IN` and all outlists are `OUT`. Outlist is empty, so it reduces to `all(over IN)`. If valid ⇒ `truth_value = "IN"` and `supporting_justification = 0`; else `"OUT"`.
   - `_log("add", summary_id, truth_value)` is appended to `self.log`.
4. **Back-reference.** For each `nid` in `over`, read `metadata["summarized_by"]` (default `[]`), append `summary_id` if not already present, and write it back. Note this re-reads the metadata list on each iteration, but there is no aliasing hazard because each node has its own list (unless the caller/import has shared the same list object across nodes, which would be a data-model bug elsewhere).
5. **Return** the summary descriptor.

### Side effects

- Mutates `self.nodes` (new entry).
- Mutates each `over` node's `dependents` set (inside `add_node`).
- Mutates each `over` node's `metadata["summarized_by"]`.
- Appends to `self.log` (one `"add"` entry).
- Lazy-imports `reasons.merkle` for hashing.
- Sets `node.supporting_justification` on the new node as a side effect of `_compute_truth`.

No I/O. No external service calls.

### Error handling

| Exception | When |
|---|---|
| `KeyError` | Any ID in `over` is not in `self.nodes`. |
| `ValueError` | `summary_id` already exists (raised both here and inside `add_node`). |

No errors are swallowed. Validation order ensures the `over`-node mutations (the `summarized_by` appends) never happen when the summary ID is invalid — so a failed call is effectively a no-op.

### Usage patterns

- Called by higher-level tooling (CLI, compact renderers) when it wants to condense a group of related nodes into a single displayable unit.
- Callers typically pick a deterministic ID such as `f"summary-{hash_of_over}"` or `"summary-<topic>"`; the method provides no ID derivation itself.
- Because the summary is a real node on the graph, subsequent `retract`/`assert` of any covered node automatically propagates to the summary — a caller does **not** need to manually refresh it.
- Callers that later read `summarized_by` should still check the summary's truth value (or whether the summary is still present); `summarized_by` is *not* cleaned up if a summary is retracted or becomes `OUT`.

### Dependencies

- **Internal (same package):** `Node`, `Justification` imported from `reasons`; `Network.add_node`, `_compute_truth`, `_justification_valid`, `_inherit_access_tags`, `_log`; lazy `reasons.merkle.compute_text_hash` / `compute_content_hash`.
- **Stdlib:** `datetime` (via `add_node`), `collections.deque` (via propagation).

### Assumptions not enforced by types

- `over` may be empty — semantically meaningful (trivially `IN`), not an error.
- Each `over` node's `metadata["summarized_by"]` is assumed to be a mutable list of strings.
- Nothing prevents a node from being in `over` of multiple summaries (multi-parent coverage; that's supported because the list is appended, not overwritten).
- `summary_id` colliding with an existing node is caught, but nothing prevents callers from circularly summarizing an ancestor — no cycle detection is done on `over`.
- `source` is passed through but never validated against a schema (e.g. enum of source kinds).

## Topics to Explore

- [file] `tests/test_summarize.py` — Concrete edge cases asserted by the author (empty `over`, duplicate IDs, truth propagation after retraction).
- [function] `reasons/network.py:add_node` — The delegation target; every attribute `summarize` writes is produced here, so understanding its ordering is essential.
- [function] `reasons/network.py:_justification_valid` — Explains `all([])` semantics and how `outlist` interacts with SL justifications.
- [general] `summarized-by-metadata-consumers` — Grep for `summarized_by` to see how compact output actually elides nodes; the summary's value is only realized by those readers.
- [file] `reasons/merkle.py` — Where `text_hash` and `content_hash` are actually computed for the new summary node.

## Beliefs

- `summarize-delegates-to-add-node` — The summary node is created exclusively via `self.add_node` with a single `SL` justification labeled `"summarizes"`.
- `summary-is-in-only-when-all-antecedents-in` — The summary's `truth_value` is `"IN"` iff every node in `over` is `"IN"` (and vacuously `"IN"` when `over` is empty).
- `summary-produces-summarized-by-backrefs` — `summarize` appends `summary_id` to each covered node's `metadata["summarized_by"]` list.
- `summarize-requires-preexisting-over-nodes` — `summarize` raises `KeyError` on any `over` ID not already present in `self.nodes`, and does so before mutating any metadata.
- `summarize-rejects-duplicate-summary-ids` — `summarize` raises `ValueError` if `summary_id` is already present in `self.nodes`.
- `summary-has-no-outlist` — The auto-created SL justification has an empty `outlist`, so the summary can only become `OUT` when an antecedent does; it cannot be independently suppressed.
