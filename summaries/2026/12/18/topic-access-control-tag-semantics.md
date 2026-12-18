---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Union-of-antecedents (AND-visibility) vs. intersection-of-antecedents (OR-visibility) is a policy decision; explore which the product actually wants.

# Union-of-Antecedents vs. Intersection-of-Antecedents: What Does the Product Actually Want?

## The question, disambiguated

The codebase has **two separate axes** that both use the words "union," "intersection," "AND," and "OR." Confusing them is the root of the policy problem:

**Axis 1 — Truth semantics** (does the node count as IN?):
- Default SL: node is IN iff **all** antecedents are IN → **AND**.
- `--any` / `any_mode=True`: an N-antecedent SL is rewritten as N single-antecedent SLs → **OR** across them.

**Axis 2 — Visibility semantics** (can a caller see the node?), implemented as:
- **Inheritance**: `_inherit_access_tags` unions the tags of every antecedent across every justification onto the derived node (`reasons/network.py:205-216`). Call this *union-of-antecedents*.
- **Check**: `_is_visible` returns True only when *every* tag on the node is in `visible_to` (`reasons/api.py:36-46`). Call this *AND-visibility* — the caller must satisfy the whole union.

So the product's current visibility semantics are **unconditionally AND-via-union**, regardless of whether the underlying derivation was AND or OR. That is the policy decision the question is really about.

## Where the AND default lives (and why it's the baseline)

- `reasons/__init__.py:11` — "node is IN iff ALL antecedents (inlist) are IN"
- `reasons/__init__.py:20` — `antecedents: list[str] = ... # inlist: must be IN`
- `README.md:9`, `README.md:165`, `CLAUDE.md:11`, `.claude/skills/reasons/SKILL.md:33` — all document SL as conjunctive
- `reasons/derive.py:63-64` — the derive prompt spells out ALL semantics: "Retracting any single antecedent should retract the conclusion"

The default TMS behavior is AND. This is deliberate and heavily documented.

## Where the OR opt-in lives

- `reasons/api.py:287, 306, 313-314, 324` — `add_node(..., any_mode=True)` "expands SL into one justification per antecedent"
- `reasons/api.py:413, 426, 432-433, 457` — same for `add_justification`
- `reasons/cli.py:35-37, 57, 80` — `--any` flag wiring
- `reasons/derive.py:65-66, 664` — the derive prompt wants the LLM to classify each proposal as **ALL** or **ANY**, then `any_mode=p.get("mode") == "any"` is passed through
- `tests/test_any_mode.py` — the OR behavior is verified end-to-end:
  - `test_any_creates_separate_justifications` — one SL → N single-antecedent SLs
  - `test_any_survives_single_retraction` — OR truth: retracting one antecedent keeps the node IN
  - `test_any_goes_out_when_all_retracted` — *every* antecedent gone → OUT

So the product already exposes AND and OR **as truth models**, chosen per derivation.

## Where the mismatch lives (visibility)

Look at the inheritance step in isolation:

```python
# reasons/network.py:204-216
def _inherit_access_tags(self, node):
    """Merge access_tags from all justification antecedents into this node."""
    inherited = set(node.metadata.get("access_tags", []))
    for j in node.justifications:
        for ant_id in j.antecedents:
            inherited |= self.nodes[ant_id].metadata.get("access_tags", [])
    node.metadata["access_tags"] = sorted(inherited)
```

The union is taken **across all justifications** — so a node justified by `--any` from `[finance-secret]` *or* `[hr-secret]` inherits `{finance, hr}`. Because `_is_visible` (`api.py:36-46`) then requires the caller to possess *every* tag, a caller holding only `finance` cannot see a claim they can construct a complete derivation for. That's **overstrict for OR-derivation**.

Conversely, if we naively swapped to an intersection-only model, a caller holding `finance` could see a claim whose single AND-justification required both `finance` *and* `hr` — **understrict, a leak**. So there is no single unconditional answer.

The existing tests only pin down the AND case:
- `tests/test_access_tags.py:25-35` — `test_derived_inherits_union_of_parents` uses a **single** SL with two antecedents (`a` + `b`), so union = correct.
- `tests/test_access_tags.py:30` — `test_list_nodes_multi_tag_requires_all` confirms intersection-style checking for multi-tag nodes.

There is **no test anywhere** that combines `any_mode=True` with `access_tags` / `visible_to`. That is the untested seam.

## What the product probably wants

The two axes should be coupled **per justification**, not conflated globally:

- **Within one justification**: union of antecedent tags, all required. (This is what `_inherit_access_tags` already does correctly for a single SL.)
- **Across justifications**: the caller should see the node if they can fully view **at least one complete justification**. That is: `any(all(tag_of_ant in caller_tags for ant in J.antecedents) for J in node.justifications)`.

This is the natural mirror of the TMS semantics:
- AND-derivation → visibility requires viewing all antecedents (matches current behavior).
- OR-derivation (`--any`) → visibility requires viewing *one* antecedent set (does **not** match current behavior — currently overstrict, not insecure, but functionally broken for restricted users).

In terms of the question's terminology: the product wants **union *within* a justification and OR *between* justifications** — which is what "intersection-of-antecedents (OR-visibility)" should mean, once "intersection" is applied at the justification level, not at the tag level.

## What's missing / needs a product decision

1. **No test coverage** for `--any` + `access_tags`. `tests/test_any_mode.py` never touches `visible_to` or `access_tags`; `tests/test_access_tags.py` never sets `any_mode=True`. The current behavior (union across all justifications) is therefore only *implicitly* tested for the AND case.
2. **PostgreSQL parity** — `reasons/api.py:313-314, 432-433` raise `NotImplementedError("any_mode is not supported with PostgreSQL")`. Any visibility-policy change must be decided for `reasons/pg.py` (see `pg.py:2145`, which has its own `trace_access_tags` union) or explicitly deferred.
3. **Explicit vs inherited tags** — `reasons/network.py:208` seeds `inherited` with `node.metadata["access_tags"]`; `test_derived_merges_explicit_and_inherited_tags` (`tests/test_access_tags.py`) shows explicit tags union with inherited. Under a per-justification model, where do explicit tags sit — outside the OR, or added to every branch? This is undecided.
4. **Propagation** — `_propagate_access_tags` (`network.py:218-231`) recomputes downstream nodes by re-running the union. If the semantics change, downstream recomputation must change too, otherwise retraction/restoration (`network.py:520-521`) will produce stale tags.
5. **Unrelated "union" features** — do **not** conflate with `trace_access_tags` (`network.py:236-253`, `api.py:1154`, `pg.py:2145`), which unions tags across an entire subgraph for *auditing* (test `test_diamond_collects_union` in `test_access_tags.py`), or with search OR (`api.py:3669`). Those are separate products of the same vocabulary.

## Topics to Explore

- [function] `reasons/network.py:_inherit_access_tags` — the exact place the union-across-all-justifications happens; the natural change point if the product moves to per-justification visibility.
- [function] `reasons/api.py:_is_visible` — the current subset check; would need to become `any(all(ant_tags ⊆ caller_tags) for j in node.justifications)` under the per-justification model.
- [file] `tests/test_any_mode.py` — where a combined `--any` + `visible_to` test should be added; currently the untested seam.
- [function] `reasons/network.py:_propagate_access_tags` — downstream recomputation; must stay consistent if the union semantics change.
- [general] `pg-backend-any-mode-parity` — Postgres explicitly rejects `any_mode`; decide whether the visibility policy is enforced there or documented as SQLite-only.

## Beliefs

- `sl-default-requires-all-antecedents` — SL justifications are conjunctive; a node is IN only when every antecedent is IN (`reasons/__init__.py:11`, `README.md:9`).
- `any-mode-expands-sl-to-or` — `any_mode=True` rewrites an N-antecedent SL into N single-antecedent SLs, yielding OR truth semantics (`reasons/api.py:306, 324`).
- `access-tag-inheritance-unions-across-all-justifications` — `_inherit_access_tags` unions the tags of every antecedent across every justification onto the derived node (`reasons/network.py:205-216`).
- `visibility-check-requires-all-node-tags` — `_is_visible` returns True only when every tag on a node is contained in `visible_to` (`reasons/api.py:36-46`), so inherited union tags become AND-gating.
- `any-mode-access-tag-interaction-untested` — No test in `tests/test_any_mode.py` or `tests/test_access_tags.py` combines `any_mode=True` with `access_tags`/`visible_to`.
- `any-mode-not-supported-on-postgres` — `any_mode=True` raises `NotImplementedError` for the PostgreSQL backend (`reasons/api.py:313-314, 432-433`).
