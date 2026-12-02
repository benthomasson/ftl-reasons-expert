---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Understand how `antecedents`, `outlist`, `supporting_justification`, and ALL/ANY modes should affect recursive premise collection.

# How `antecedents`, `outlist`, `supporting_justification`, and ALL/ANY Affect Recursive Premise Collection

## The data model (what you have to work with)

From `reasons/__init__.py:37`:

```python
supporting_justification: int | None = None  # index into justifications list
```

A node has **a list of `Justification` objects**, each with:
- `antecedents` — the "inlist" (must all be IN for the justification to be valid)
- `outlist` — the "unless" set (must all be OUT for the justification to be valid)

The node is IN if **at least one** justification is currently valid. This is standard RMS/Doyle semantics and is exactly what the tests in `tests/test_outlist.py::TestOutlistWithMultipleJustifications` exercise (`test_alternate_justification_survives_outlist` — one justification fails on outlist, another keeps the node alive).

## 1. ALL vs ANY is *structural*, not a stored flag

There is no `any_mode` field on nodes or justifications. `--any` is expanded **at creation time** by `api.add_node` (see `tests/test_any_mode.py::TestAnyModeAdd`):

| Input | Justifications | Antecedents per J |
|---|---|---|
| `sl="a,b,c"` (ALL, default) | 1 | `[a,b,c]` |
| `sl="a,b,c", any_mode=True` | 3 | `[a]`, `[b]`, `[c]` |

`test_any_creates_separate_justifications` confirms this: 3 justifications, each with one antecedent. `test_without_any_single_justification` confirms the ALL default: 1 justification with 3 antecedents.

**Consequence for recursive premise collection:** you cannot rely on a `mode` flag. You must infer ALL vs ANY from the *shape* of the justification list:

- **ALL mode** ≈ the node has (in the simplest case) one justification containing N antecedents. All N are required — the node is retracted if **any one** is OUT.
- **ANY mode** ≈ multiple single-antecedent justifications. Each is an independent route. The node is only retracted if **every** justification's antecedent is OUT.

This matters the moment you start collecting premises recursively because the "retractability weight" of an antecedent is different in the two modes.

## 2. `supporting_justification` — which justification do we actually walk?

`supporting_justification` is an **index** into `justifications`. If it is set, only that one justification is considered "chosen" for reasoning about the node; if it is `None`, all justifications are in play.

The only recursive walker in the observations that honors this is `_get_depth` in `reasons/derive.py:126`:

```python
all_justifications = node_data.get("justifications", [])
si = node_data.get("supporting_justification")
if si is not None and 0 <= si < len(all_justifications):
    justifications = [all_justifications[si]]
else:
    justifications = all_justifications
```

Compare against `_build_derived_section` (`reasons/derive.py:~340`), which is **buggy** in this regard — it hard-codes `justs[0]` and ignores `supporting_justification`:

```python
justs = derived[k]["justifications"]
antes = justs[0].get("antecedents", []) if justs else []
outlist = justs[0].get("outlist", []) if justs else []
```

So there are two different interpretations in the codebase:

- **`_get_depth`** — recursive; honors `supporting_justification`; unions over all justifications when SI is `None`.
- **`_build_derived_section`** — non-recursive; always uses the first justification; ignores SI.

Any new recursive premise collector should follow `_get_depth`'s convention, not `_build_derived_section`'s, if consistency with depth computation matters.

## 3. `antecedents` — the edges you recurse through

Every code path that walks the graph walks `antecedents`:

- `_get_depth` (derive.py:135): `for a in j.get("antecedents", [])` — pure recursion on antecedents.
- `referenced` set (build_prompt): `referenced.update(j.get("antecedents", []))`.
- `trace_assumptions` (tested in `tests/test_backtracking.py`) — walks antecedents back to premises; `test_diamond_traces_to_root` shows it unions across branches so `d` traces to `{a}` and `test_deep_chain_multiple_roots` shows it produces `{a, c}` when two independent roots feed in.

So recursive premise collection **must traverse `antecedents` of the chosen justification(s)** and stop at premises (nodes with no justifications). `trace_assumptions` semantics — the union of leaf premises reachable from any valid justification — is the canonical "premise set" of a node.

## 4. `outlist` — *not* a premise, but *referenced*

`outlist` is treated very differently by each caller:

| Caller | Treats outlist as… |
|---|---|
| `_get_depth` (derive.py:135–140) | **Nothing** — never recurses through outlist |
| `referenced` set (build_prompt) | **A reference** — included in `referenced.update(j.get("outlist", []))` |
| `trace_assumptions` (impl not shown, but tests only exercise antecedent-only chains) | Unclear |
| `find_culprits` / `add_nogood` | Unclear |

This asymmetry is intentional given the semantics: an outlist node is **counter-evidence**, not a supporting premise. If `X` holds *unless Y*, then `Y` is not what makes `X` true — `Y` is what makes `X` false. So:

- Recursive **premise** collection should **not** descend into `outlist` nodes to look for the premises *supporting* `X`.
- Recursive **defeat-condition** collection (a different concept, needed for `find_culprits` and backtracking) **should** include the premises behind each `outlist` node — because retracting those premises is how you get `X` back.
- `test_outlist_node_not_in_network` establishes that an *absent* outlist node is treated as OUT — safe default, but it also means premise collectors must tolerate outlist entries with no corresponding node.

`test_outlist.py::TestOutlistCascading` also shows that when an outlist node goes IN, the dependent cascades OUT through the same dependency graph — so outlist edges are **real** graph edges for retraction propagation even though they are not antecedents.

## 5. Synthesis — what a correct recursive collector should do

Given a target node `n`, a recursive premise collector must:

1. **Resolve the active justification set.**
   - If `n.supporting_justification` is a valid index → use `justifications[si]` only.
   - Else → use all `justifications`.

2. **Recurse through `antecedents` of each active justification.** For each antecedent `a`:
   - If `a` is a premise (no justifications) → emit `a`.
   - Else → recurse.

3. **Do NOT recurse through `outlist`** for the *supporting premise* set, but note the difference between:
   - **ALL-mode** node (1 just with N antecedents): the node is retracted whenever **any** antecedent is retracted. A "culprit" set built from any retracted antecedent is sufficient. Return the full union of N antecedents' premises.
   - **ANY-mode** node (N justs, 1 ante each): the node survives unless **all** justifications fail. A "culprit" set that resolves the node must retract ≥1 antecedent from **each** justification. Return the *list of premise-sets per justification*, not just the union — otherwise you lose the "any-of" structure and can't tell that `{a}` alone doesn't retract it while `{a,b,c}` does.

4. **Preserve ALL/ANY structure through recursion** if downstream consumers (`find_culprits`, entrenchment, retraction hints) need it. This is exactly the gap in `_get_depth`, which flattens all justifications into a single `max` — fine for "depth," wrong for "explanation of what would retract me."

## 6. What the observations do **not** cover

Several things the reader will need but that aren't visible:

- **No `trace_assumptions` implementation is shown** — only its tests. The tests imply it returns the union of premises across all justifications (`test_multiple_premises` → `{a, b}`), which means it currently does NOT preserve per-justification structure. It also has no test for ANY-mode (multi-justification) nodes or outlist.
- **No `find_culprits` implementation** — only tests (`test_backtracking.py::TestFindCulprits`). It almost certainly calls `trace_assumptions` for each member of a nogood, which is why it flattens and loses ALL/ANY structure.
- **`grep "antecedents"` returned `[]`** — inconsistent with the `derive.py` source, which clearly uses the field. The grep was likely restricted or mis-scoped; treat the JSON grep sections as partial.
- **No caller that intentionally distinguishes premises from outlist counter-evidence** is visible. `find_culprits` tests only use essentially antecedent-only graphs, so the design intent for outlist in backtracking is untested.

If you want to build a truly mode-aware recursive collector, the natural next step is to refactor `trace_assumptions` to return a structured result (`{"premises": [...], "per_justification": [[...], ...], "defeat_premises": [...]}`) and have `_get_depth` and `find_culprits` consume it.

## Topics to Explore

- [function] `reasons/network.py:trace_assumptions` — The only recursive premise walker exercised by tests; verify whether it actually recurses through `outlist` or preserves per-justification structure.
- [function] `reasons/network.py:find_culprits` — Uses `trace_assumptions` for backtracking; inspect how it flattens ALL/ANY-mode nodes and whether outlist premises are surfaced as culprits.
- [function] `reasons/derive.py:_get_depth` — Reference implementation that already honors `supporting_justification`; note it deliberately ignores `outlist`, which may or may not be correct for your use case.
- [file] `reasons/network.py` — Lines around 685 and 853 manipulate `supporting_justification`; understanding when it is set vs cleared clarifies which justification a collector should prefer.
- [general] `any-mode-structural-encoding` — How `--any` expansion interacts with `supporting_justification`, restoration hints, and entrenchment; recommends adding an explicit `mode` field or an invariant test matrix.

## Beliefs

- `any-mode-is-structural` — `--any` is not persisted as a field; it is encoded structurally as N single-antecedent justifications in `api.add_node`, so any mode-aware recursion must infer ALL vs ANY from justification shape.
- `supporting-justification-restricts-walk` — When `supporting_justification` is a valid index, `_get_depth` walks only that one justification; when it is `None`, `_get_depth` unions across all justifications.
- `outlist-is-not-an-antecedent-edge` — `_get_depth` never recurses through `outlist`, but `build_prompt`'s `referenced` set includes it, so outlist nodes are graph references that are deliberately excluded from depth and premise walks.
- `antencedents-are-the-recursion-edge` — Every recursive walker observed (`_get_depth`, `trace_assumptions` per its tests) recurses only through `antecedents`, which implies premise-collection semantics are defined solely over antecedent edges.
- `derived-section-ignores-supporting-justification` — `_build_derived_section` in `reasons/derive.py` hard-codes `justs[0]` and never consults `supporting_justification`, diverging from `_get_depth`'s convention.
