---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: `_get_depth` honors `supporting_justification` but `_build_derived_section` reads `justs[0]`; understanding whether this is deliberate (display is intentionally conservative) or a latent bug requires reading `reasons/api.py`.

## Explanation

**The premise in the question is contradicted by the observations.** Both functions are defined in `reasons/derive.py`, not `reasons/api.py`, and three separate greps over `reasons/api.py` all returned zero matches:

- `_get_depth` is at `reasons/derive.py:114`
- `_build_derived_section` is at `reasons/derive.py:351`
- `supporting_justification` — **0 matches** in `reasons/api.py`
- `justs\[0\]` — **0 matches** in `reasons/api.py`
- `_get_depth|_build_derived_section|supporting_justification` — **0 matches** (so no tests touch these symbols via api.py either)

So "understanding whether this is deliberate … requires reading `reasons/api.py`" is a false lead in the observation set. `reasons/api.py` is a public façade over `Storage`/`Network` plus a `_pg_dispatch` for PostgreSQL; it imports `Justification` and `Network` but, per the greps, never references the depth/justs symbols or the `supporting_justification` field. Reading it cannot resolve deliberate-vs-bug for these two helpers.

### What the observations do establish

1. **`_get_depth(node_id, nodes, derived, memo=None)`** — a recursive depth walker over the derived graph. "Honors `supporting_justification`" would mean its recursion path branches on that field of the `Justification` model, likely to pick a foundational premise chain.
2. **`_build_derived_section(nodes, derived, max_derived=300)`** — takes the derived set plus a cap and (per the claim) reads `justs[0]` from a justification container, presumably to render one representative justification per derived row.
3. **`reasons/api.py`** imports `Justification` from the package root but does not manipulate depth or justs directly — so any "conservative display" behavior is enforced inside `derive.py`, or is a downstream consequence of what `derive.py` emits.

### Hypotheses to test (all require reading `derive.py`, not `api.py`)

- **Not a bug (ordering guarantee):** if `justs` is pre-sorted by depth before `_build_derived_section` reads `[0]`, then `justs[0]` equals the minimum `_get_depth` value, and the two functions are consistent by construction.
- **Deliberate conservatism:** if `_get_depth` returns the **minimum** depth across all justifications (including the `supporting_justification` one) but `_build_derived_section` displays only `justs[0]`, display can appear deeper than the true minimum — conservative in the sense of "never claim a belief is deeper-founded than we can prove," but potentially inconsistent with the sort key.
- **Latent bug (schema mismatch):** if some nodes carry a `supporting_justification` field and others carry a `justs` list — i.e., two different representations of the same concept — then `_get_depth` handles both but `_build_derived_section`'s `justs[0]` would `IndexError` (or silently skip) nodes in the `supporting_justification`-only form. That would be a real bug, not conservatism.
- **Latent bug (wrong justification shown):** if `justs[0]` is not guaranteed to be the deepest or the minimum-depth justification, the rendered section may not match the depth it is displayed under.

### What's missing

- Bodies of `reasons/derive.py:114` and `reasons/derive.py:351`.
- The `Justification` class definition (imported by `reasons/api.py`) to see whether `supporting_justification` and `justs` are alternatives or coexist.
- Callers of `_build_derived_section` (does `api.py` post-process the output, or is it returned verbatim?).
- Whether the `derived` dict passed to both functions is keyed by node id with a `justs` list, a single `justification`, or both.

Bottom line: **the observation set is insufficient to decide deliberate-vs-bug, and points at the wrong file.** The decisive evidence lives in `reasons/derive.py`, not `reasons/api.py`.

## Topics to Explore

- [function] `reasons/derive.py:_get_depth` — Body reveals whether recursion branches on `supporting_justification` and whether it returns min/max/any depth.
- [function] `reasons/derive.py:_build_derived_section` — Body (and any `justs` sort before `[0]`) decides whether `justs[0]` is intentional or a bug.
- [file] `reasons/derive.py` — Whole module, to see how derived nodes and justification containers are shaped.
- [general] `justification-schema` — Locate the `Justification` class (imported at `reasons/api.py`) to confirm whether `supporting_justification` and `justs` are alternatives or coexist.
- [file] `reasons/api.py` — Read beyond the first 250 lines to confirm (as greps suggest) no indirect sorting/filtering of derived output.

## Beliefs

- `depth-and-display-helpers-live-in-derive-py` — Both `_get_depth` and `_build_derived_section` are defined in `reasons/derive.py` (lines 114 and 351), not `reasons/api.py`.
- `api-py-has-no-supporting-justification-ref` — `reasons/api.py` contains zero occurrences of `supporting_justification`.
- `api-py-has-no-justs-zero-ref` — `reasons/api.py` contains zero occurrences of `justs[0]`.
- `api-py-does-not-reference-derived-helpers` — `reasons/api.py` references neither `_get_depth` nor `_build_derived_section`, directly or in tests.
- `api-py-imports-justification-model` — `reasons/api.py` imports `Justification` from the package root and `Network` from `.network`, but does not manipulate justification ordering or depth itself.
