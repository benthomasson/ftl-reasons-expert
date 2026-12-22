---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Whether tests ever construct nodes with `si != 0` and multiple justifications (only `tests/test_build_wiki.py:566` appears to), and how `reasons/network.py:685,971,973` reassigns `si` on re-justification.

## First, a terminology reconciliation: `si` = `supporting_justification`

The greps for `\bsi\b` returned **0 matches in tests, in `reasons/network.py`, and in the docs** for a simple reason: the token `si` does not exist anywhere in this codebase. The field your question is about is spelled out in full — **`Node.supporting_justification`**, an integer index into `node.justifications`, or `None`. Your own citations confirm the mapping:

- `tests/test_build_wiki.py:566` is the line `"supporting_justification": 1,`
- `reasons/network.py:685/971/973` are the three `node.supporting_justification = ...` assignment sites

This also means the `all_si_references_in_*` observations are **vacuous for this question** — a grep for `supporting_justification` is what would actually answer "where is si used." (One numbering note: counting from the retrieved windows' `start_line` anchors, the three network assignments sit at 684/970/972. Your 685/971/973 are the same three statements; one of the two numbering sources is off by one. I'll use your numbers below.)

## Part 1: Do tests ever construct nodes with `si != 0` and multiple justifications?

**Within the retrieved evidence: exactly one — and it's a rendering test, not a node construction.**

`test_each_justification_on_its_own_line` (`tests/test_build_wiki.py:564-572`) is the only observed fixture combining both properties:

```python
detail = {"text": "T", "truth_value": "IN", "dependents": [],
          "supporting_justification": 1,                     # line 566 — si != 0
          "justifications": [{"antecedents": ["a"], "outlist": ["x"]},
                             {"antecedents": ["b", "c"], "outlist": []}]}
```

But note what it actually does: it hand-builds a plain dict and passes it straight to `_format_node`, the wiki-page renderer. No `Node` object, no network, no propagation. It pins the **display contract** for `si` — 1-based numbering (`Justification 2`), an `(active)` marker on the designated justification — not the **maintenance logic** in `network.py`. Also keep the indexing conventions straight: `si = 1` (0-based) renders as "Justification 2 (active)".

The other justification tests in the window fail one or both of your criteria:

- `test_unless_single_justification` (:556) — one justification, no `si` key; asserts the single-justification collapse into `**Depends on:**`/`**Unless:**` and that `"**Justification 1"` never appears.
- `test_why_out_per_justification` (:588) — *two* justifications but no `si` key at all (consistent with `_compute_truth` setting `si = None` for an OUT node).
- `test_hidden_ids_counted_not_named` (:601) — one justification, no `si`.
- The `provenance_db` fixture (:623+) builds premises via `api.add_node` — no justifications, so `si` is irrelevant.

**Caveats on "only :566":** the claim is consistent with the observed window (lines 500-629), but these observations cannot confirm it suite-wide:

1. The `\bsi\b` greps can't match the real identifier, so they're evidence of nothing.
2. The window covers 130 lines of a 1,141-line file.
3. No other test files were retrieved — if any test drives a node through real propagation into a `si != 0` state, it would live in an unexamined module (e.g., a network test file).

## Part 2: How `network.py` reassigns `si` on re-justification

The three assignment sites share one design: **`si` is a derived value, recomputed wholesale — never patched incrementally.**

| Site | Function | Statement | When it fires |
|---|---|---|---|
| ~685 | `convert_to_premise` (def at :659) | `node.supporting_justification = None` | All justifications stripped; node becomes a premise |
| ~971 | `_compute_truth` (def at :959) | `node.supporting_justification = i` | Reverse scan finds the newest valid justification |
| ~973 | `_compute_truth` | `node.supporting_justification = None` | No valid justification; node computed OUT |

**Site 1 is load-bearing.** `_compute_truth` short-circuits premises (`if not node.justifications: return node.truth_value`, ~965-966) without touching `si`, and `_propagate` recomputes only *dependents* of a changed node — never the node itself. So `convert_to_premise` must clear `si` by hand after `node.justifications = []`, or it would dangle at a stale index into an empty list.

**Sites 2 and 3 are where "re-justification" actually does its work**, as a side effect of truth recomputation:

```python
for i in range(len(node.justifications) - 1, -1, -1):   # newest → oldest
    if self._justification_valid(node.justifications[i]):
        node.supporting_justification = i              # ~971
        return "IN"
node.supporting_justification = None                   # ~973
return "OUT"
```

- **The scan runs in reverse**, so the last-added justification is checked first. Appending a new justification requires zero `si` bookkeeping: the next `_compute_truth` naturally designates it if valid, or falls back to older ones if not. That's the docstring's contract: *"Prefers the newest (last-added) valid justification as the designated support."*
- **Validity** (`_justification_valid`, ~975-991): an SL/CP justification is valid iff every antecedent is IN and every outlist member is OUT or nonexistent — the non-monotonic "believe X unless Y" rule.
- **If nothing validates**, `si = None` and the node goes OUT — `si` can never rest at a stale index once recomputation has run.

**Two consequences of *when* it runs** (`_propagate` calls `_compute_truth` at ~948, *before* the `if old_value != new_value` gate at ~950):

1. **`si` can shift while the truth value doesn't.** A node that stays IN can silently move its designated support from justification 1 to justification 0 (e.g., the newer one got defeated by an outlist node going IN, the older one still holds) — no log entry, no further propagation.
2. **`si` only refreshes when propagation reaches the node.** Any code path that mutates `node.justifications` without forcing a recompute of that node leaves `si` stale. This matters for `remove_justification` (:703): `node.justifications.pop(index)` at ~726 shifts every index above `index` down by one, invalidating `si` if `si > index`. **The retrieved window cuts off at ~729**, so whether its tail reconciles `si` directly or defers to `_compute_truth` is not observable.

**A concrete re-justification trace.** Node N has `[J0: depends-on A]` and `[J1: depends-on B unless Y]`, `si = 1`:

- *Re-justify:* append `J2: depends-on C`. Next `_compute_truth` scans J2 first → valid → `si = 2`. No transfer code needed.
- *Defeat the support:* Y flips IN. Propagation from Y reaches N (N ∈ Y.dependents); J1 is invalid, J0 valid → `si = 0`, N stays IN with different designated support, nothing logged. If neither valid → `si = None`, N goes OUT, and N's dependents recompute.
- *Strip:* `convert_to_premise(N)` → `si = None` explicitly at ~685.

## What the observations can't settle

- Whether `:566` is truly the *only* `si != 0` fixture — needs a `supporting_justification` grep across all of `tests/`.
- The `Node` dataclass: `si`'s default (0 vs. `None`) and its serialization round-trip, which determines what "missing key" means in the test dicts (`_format_node` clearly tolerates absence).
- The justification-*adding* API and the tail of `remove_justification` — the index-shift reconciliation question above.
- The `network_function_map` grep returned 0 matches despite visible `def` statements in the windows; that result is a tooling artifact and should be ignored.

## Topics to Explore

- [function] `reasons/network.py:_compute_truth` — The sole re-derivation point for `supporting_justification`; trace every caller (especially `_propagate` at ~line 948) to learn exactly when the "newest valid wins" reassignment fires and when a node can be skipped.
- [file] `reasons/network.py` — The justification-mutation APIs the observations missed: whatever appends justifications, and the tail of `remove_justification` past ~line 729, which must reconcile `si` with the index shift caused by `pop(index)`.
- [function] `reasons/build_wiki.py:_format_node` — The rendering contract pinned by `test_build_wiki.py:556-572`: single-justification nodes collapse to `Depends on`/`Unless`; multiple justifications render numbered with `(active)` on the designated one.
- [general] `supporting-justification-grep` — Re-run the usage search with the real identifier across `tests/` and `reasons/`; the `\bsi\b` greps returned zero because that token doesn't exist, so "only test_build_wiki.py:566" remains unverified suite-wide.
- [general] `node-dataclass-defaults` — The `Node` definition (never retrieved): the default value of `supporting_justification` and how `to_dict`/DB persistence round-trips it — this decides what `si != 0` means for test dicts that omit the key.

## Beliefs

- `si-maps-to-supporting-justification` — The identifier `si` appears nowhere in the codebase; every reference is to `Node.supporting_justification`, an integer index into `node.justifications` or `None`.
- `compute-truth-reassigns-si-newest-first` — Every `_compute_truth` call on a node with justifications overwrites `supporting_justification` with the highest-index valid justification (or `None` if none is valid); stale indices cannot survive a recomputation.
- `si-can-change-without-truth-change` — `_propagate` invokes `_compute_truth` before comparing old/new truth values, so a node's designated support can shift (e.g., 1 → 0) while it stays IN, with no log entry or further propagation.
- `premise-conversion-requires-explicit-si-clear` — `convert_to_premise` must set `supporting_justification = None` itself because `_compute_truth` short-circuits premise nodes and `_propagate` never recomputes the originating node.
- `test-566-exercises-rendering-not-network` — Within the observed window, `test_each_justification_on_its_own_line` (`tests/test_build_wiki.py:566`) is the only fixture with `supporting_justification != 0` plus multiple justifications, and it feeds a hand-built dict to `_format_node` rather than constructing a network `Node`.
