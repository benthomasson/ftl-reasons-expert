---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Consider whether a derived node’s truth value can leak information about a restricted outlist/defeater node.

# Can a Derived Node's Truth Value Leak Restricted Outlist/Defeater State?

**Short answer: yes — there is a credible inference channel here, and the observed test suite never constructs the one case that would close it.** The access-control system demonstrably protects the *antecedent* path, but the *outlist/defeater* path is exactly the case every test omits.

## How the pieces fit

This is a Doyle-style truth maintenance system:

- A node is **IN** when it has a justification whose antecedents are all IN and whose **outlist** members are all OUT. `reasons/derive.py` names this mechanism directly in its docstring (lines 1–8): it connects "positive and negative chains via outlist semantics (GATE beliefs)." A node in an outlist is a *gate* — while it is IN, the justification fails and the derived node goes OUT.
- Access control (issue #38) is provenance-based: nodes carry `access_tags`, and the retrieval APIs filter with `visible_to` — `list_nodes`, `show_node` (which raises `PermissionError`), `lookup`, `search` (`tests/test_access_tags.py`, `TestVisibleTo`).
- Separately, issue #243 hides OUT nodes from retrieval: `search`, `lookup`, and `compact` exclude OUT nodes unless `include_out=True` (`tests/test_hide_out.py`, all 106 lines).

Critically, **both defenses act at retrieval time**. Nothing in the observed API surface applies `visible_to` during truth-value computation. The TMS evaluates the full graph — restricted and public nodes alike — and filtering happens only when results are handed back. That gap is where the leak lives.

## The closed channel: antecedent inheritance

When a derived node cites restricted *antecedents*, tag inheritance makes the derived node itself at least as restricted. It inherits the **union** of antecedent tags across justifications (`test_derived_inherits_union_of_parents`, `test_diamond_inheritance`), merges them with its own explicit tags (`test_derived_merges_explicit_and_inherited_tags`), and propagates transitively to existing dependents when a justification is added later (`test_add_justification_propagates_tags_to_dependents`). The intent is stated verbatim at `tests/test_access_tags.py:224`: "Tag inheritance prevents explain from leaking restricted antecedents."

So for antecedents, the invariant holds: *you cannot see anything derived from data you cannot see* — the derived node's truth value can't leak because you can't see the derived node.

## The untested channel: outlist membership

Look at how every inheritance test builds its justifications:

```python
Justification(type="SL", antecedents=["a", "b"], outlist=[], label="")
```

**Every inheritance test in `tests/test_access_tags.py` has `outlist=[]`.** There is no test anywhere in the observations where a restricted node sits in an outlist. Two consequences:

1. If the propagation code in `reasons/network.py` (not observed) only walks antecedents, then a node `public_derived` with `SL(antecedents=[public_p], outlist=[restricted_q])` is untagged and visible to everyone — and its truth value is a pure function of restricted state: IN iff `restricted_q` is OUT.
2. Even if the implementation does include outlist members, no test pins that behavior, so a refactor could silently open the channel.

Note also the zero-match search for `outlist|hidden` (`locate_outlist_hidden_handling`) — which *contradicts* the `derive.py` docstring that literally contains "outlist," so that search was scoped or faulty. At minimum, there is no obviously-named "hidden outlist" handling to point at.

## Making it concrete: the defeater chain

`defeat_with_scope` (`tests/test_defeat_with_scope.py`) is where this becomes likely in practice:

1. It creates **scope beliefs** — `test_scope_beliefs_are_premises` shows they are premises with `justifications == []`, metadata `scope_of` (the antecedent) and `for_defeater`, and text embedding antecedent content ("establishes X", "does not establish Y").
2. It creates a **defeater** — a derived node with `SL(scope_belief_ids)` and metadata `defeats_node` / `defeats_justification` (`test_defeater_is_derived`).
3. The target flips OUT — and retracting a scope belief *automatically* restores the target to IN (`test_challenge_scope_restores_target`). That auto-restore is only possible if the defeater gates the target through justification dependency (outlist/GATE), not a manual retract.

Now the leak, in increasing severity:

- **Truth-value leak on the target.** Suppose the scope beliefs carry tags (e.g., an authorized caller tags them, or tags are copied from the scoped antecedents). The defeater then inherits those tags via *antecedent* inheritance — that path works. But the target, gated by the defeater in its **outlist**, only inherits tags if outlist propagation exists. If it doesn't, the target stays public, and its observable IN→OUT flip announces that restricted state changed. This is precisely the question's scenario: *restricted defeater → public target → 1-bit (and over time, multi-bit) readout of restricted state.* Retraction cascades — the literal subject of the premise texts in `test_hide_out.py` — propagate these flips across the graph.
- **Content leak via scope beliefs.** Premises never inherit tags (`test_premise_does_not_inherit`), and nothing observed shows `defeat_with_scope` copying tags from scoped antecedents onto the scope beliefs. Scope beliefs paraphrasing restricted antecedents would therefore be *public premises*.
- **Graph-structure leak.** `show_node` returns justification structures (see `test_defeater_is_derived` reading `defeater["justifications"]`). A public node's outlist will list the gate node's ID; the defeater's metadata names the target; the scope beliefs' metadata names the restricted antecedent. The explain-redaction test at `tests/test_access_tags.py:224` says "restricted **antecedents**" — whether outlist members are redacted identically is unknown.
- **API-level leak.** `defeat_with_scope` returns `result["changed"]`, a list of flipped node IDs, and takes no `visible_to` in any observed call. `api.export_network` in `test_defeat_with_scope_in_export` is likewise called with no `visible_to`.

## Why hide-out (#243) doesn't help

The OUT-hiding tests make the restricted node *doubly* invisible: its tags keep it out of `visible_to`-filtered results, its OUT state keeps it out of default `search`/`lookup`/`compact`, and neighbor expansion won't surface it (`test_out_neighbors_not_expanded`). None of that matters — the observer never needs to touch the restricted node. They read its state off a *visible* node's truth value, bypassing both defenses. One partial mitigation exists at the prompt layer: `tests/test_ask.py:403–404` asserts `**Status:**` never leaks into the natural-language prompt, so the model-facing path strips truth values — but `show_node`/`search` still return `truth_value` to direct callers (`test_defeat_with_scope_basic` asserts `node["truth_value"]`).

## What the observations cannot establish

The decisive unknowns, all outside the observed excerpts:

1. **The tag-propagation implementation** in `reasons/network.py` — does it union tags from outlist members, or only antecedents? (The `reasons_lib/*.py` files are one-line re-export shims; the real code is under `reasons/`.)
2. **`tests/test_access_tags.py` lines 200–351** — the excerpt is cut at `test_search_neighbors_filtered`; the explain-redaction test body at line 224 is unseen.
3. **`tests/test_defeat_with_scope.py` lines 200–306** and the `defeat_with_scope` implementation itself — whether scope beliefs/defeaters inherit tags, and how the defeater is wired into the target's justification.
4. **`reasons/report_gated.py`** — only its shim was read; its name suggests access-gated reporting that is directly relevant.
5. **The truth-value engine** — whether any computation step consults `visible_to` (the API shape strongly suggests not).

## Bottom line

A derived node's truth value leaks restricted outlist/defeater state **if and only if** a restricted node can influence it without triggering tag inheritance. The antecedent path is closed and well-tested; the outlist/defeater path is the untested dual. Note the design tension: closing it by propagating outlist tags means defeated targets inherit their defeaters' tags and disappear from views their owners previously had — secrecy traded against visibility. Until the outlist question is answered in code, treat the observable truth value of any node whose justifications touch restricted gates as an open inference channel.

## Topics to Explore

- [file] `reasons/network.py` — The `Network` class (imported by `tests/test_access_tags.py`) holds `add_node`/`add_justification` and presumably both the tag-propagation and IN/OUT computation logic; check whether outlist members contribute to inherited `access_tags`.
- [file] `tests/test_access_tags.py` — Lines 200–351 were not returned; read `test_search_neighbors_filtered` (~line 199) and the explain-redaction test (line 224) to see whether restricted *outlist* members are redacted like antecedents.
- [function] `reasons/api.py:defeat_with_scope` — Confirm how the defeater gates the target (outlist vs. other wiring), whether scope beliefs and the defeater inherit tags from scoped antecedents, and what the `changed` return list can expose.
- [file] `reasons/report_gated.py` — Only the `reasons_lib/report_gated.py` shim was observed; the name implies access-gated reporting — check whether it filters truth values and justification structures by `visible_to`.
- [general] `truth-value-covert-channels` — Systematically enumerate where restricted state influences observable output: truth values, retraction cascades, `defeat_with_scope`'s `changed` list, and `export_network` invoked without `visible_to`.

## Beliefs

- `derived-node-inherits-union-of-antecedent-tags` — A derived node's `access_tags` are the union of all its justification antecedents' tags merged with its own explicit tags, and adding a justification later propagates tags transitively to existing dependents (`tests/test_access_tags.py`, `TestInheritance`).
- `outlist-tag-propagation-is-untested` — Every access-tag inheritance test constructs justifications with `outlist=[]`, so no test verifies that restricted outlist members make a derived node restricted.
- `access-filtering-is-retrieval-time-only` — `visible_to` filtering exists only on retrieval APIs (`list_nodes`, `show_node`, `lookup`, `search`); the observed code contains no access check inside IN/OUT truth-value computation.
- `scope-beliefs-are-premises-without-inherited-tags` — `defeat_with_scope` creates scope beliefs as premises (no justifications), premises never inherit access tags, and no observed code copies tags from the scoped antecedent onto the scope belief.
- `defeater-in-causes-target-out` — Retracting a scope belief automatically restores a defeated target to IN (`test_challenge_scope_restores_target`), proving the defeater gates the target through justification dependency (outlist/GATE semantics) rather than a manual retraction.
