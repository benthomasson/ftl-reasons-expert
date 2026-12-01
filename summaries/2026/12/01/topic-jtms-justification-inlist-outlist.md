---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: The semantics of antecedents/inlist and outlist in justifications and why `inactive` appears in `outlist`.

# Semantics of `antecedents`/`inlist` and `outlist` in Justifications

## 1. The `Justification` type

`reasons/__init__.py:7` defines `class Justification` with two list fields:

```python
antecedents: list[str] = field(default_factory=list)  # inlist: must be IN     (line 20)
outlist:     list[str] = field(default_factory=list)  # must be OUT             (line 21)
```

The docstring (lines 11–15) states the semantics unambiguously:

> - SL (Support List): node is IN iff ALL antecedents (inlist) are IN
> - AND ALL outlist nodes are OUT
> - The outlist enables non-monotonic reasoning: "believe X unless Y is…"

So `antecedents` and `inlist` are **the same field** — `antecedents` is the code-level name; `inlist` is the TMS-theoretic name used in comments, docstrings, and the `pg.py`/`api.py` implementations.

## 2. Justification validity: `inlist_ok AND outlist_ok`

Every place that evaluates truth (the in-memory engine and the persistent-graph engine) uses the same predicate:

- `reasons/network.py:979` — docstring: *"SL: all antecedents (inlist) must be IN AND all outlist must be OUT."*
- `reasons/network.py:983-991` — `inlist_ok = all(...)`, `return inlist_ok and outlist_ok`
- `reasons/pg.py:3094-3100`, `3157-3159`, `3536-3538` — same predicate, with the notable detail `truth_cache.get(a, "OUT") == "IN"`, i.e. **a missing antecedent defaults to OUT / missing outlist node defaults to OUT**.
- `reasons/api.py:1658-1666` — mirrors the same check in the public API layer.

Two consequences worth internalizing:

1. **inlist is a conjunction of positives.** All antecedents must be IN.
2. **outlist is a conjunction of negatives.** Every outlist node must be OUT. If *any* outlist node flips IN, the justification is invalid. `tests/test_outlist.py::TestOutlistCascading::test_multiple_outlist_nodes` confirms this: `outlist=["y","z"]` — asserting either `y` or `z` kills the justification.

The test file's header summarizes the whole scheme: *"Doyle's key innovation: SL justifications have both an inlist (must be IN) and an outlist (must be OUT)."*

## 3. Default / non-monotonic behavior

- **Empty inlist + empty outlist** → always valid; this is how `assert_node` makes a premise stick.
- **Empty inlist + non-empty outlist** → a *default belief*: `api.py:333` calls this an *"Outlist-only justification (no inlist) — premise that holds unless something is believed."* See also `test_unless_only_no_sl`.
- **Missing outlist node** → treated as OUT (absent = not believed). `test_outlist_node_not_in_network` asserts the default still fires; `pg.py:3157`'s `truth_cache.get(a, "OUT")` guarantees it.
- **Multiple justifications per node** → OR semantics. A node is IN iff *at least one* justification is valid. `test_alternate_justification_survives_outlist` shows this: X has `SL(unless y)` and `SL(a)`; asserting `y` kills one but `a` keeps X alive.

## 4. Why `reasons/import_agent.py` puts `inactive` in `outlist`

This is the "kill switch" of `reasons/import_agent.py:5-11`:

> *"…a relay node (agent:inactive) that provides a kill switch — retracting agent:active makes agent:inactive go IN, which cascades OUT every belief… agent:inactive is placed in the outlist of each imported belief."*

The mechanics are a two-step chain built in `_ensure_agent_nodes` (`reasons/import_agent.py:41-67`):

1. **`agent:active`** is created as a premise (asserted).
2. **`agent:inactive`** is created with the justification
   `Justification(type="SL", antecedents=[], outlist=[active_id])` (`import_agent.py:62`).
   That is: *"inactive holds unless active is believed."* So `inactive` is IN **iff** `active` is OUT — an inverted relay.

Then every imported belief is embedded with `inactive_id` **prepended** to its outlist (`import_agent.py:223`, mirrored in `pg.py:2587`):

```python
outlist = [inactive_id] + [f"{prefix}{o}" for o in rj["outlist"]]
```

and the premise-branch of `_build_justifications` (`import_agent.py:232`) uses `outlist=[inactive_id]`. The docstring at `import_agent.py:534-535` restates it: *"Imported beliefs have inactive in their outlist — retracting active cascades everything OUT."*

### Trace the cascade

| Step | `agent:active` | `agent:inactive` (SL outlist=[active]) | Root justification of imported belief (outlist=[…, inactive, …]) | Imported belief |
|---|---|---|---|---|
| Normal | IN | OUT (outlist fails) | outlist passes | IN (assuming inlist satisfied) |
| `retract("agent:active")` | OUT | IN (outlist passes) | outlist fails | OUT (unless it has an alternate justification) |

So a single `retract("agent:active")` call flips `inactive` to IN, which invalidates every imported justification in one step — the entire agent's contribution to the network is retracted without having to enumerate the imported nodes individually. This is exactly the point of using the outlist instead of, say, asserting each imported belief directly: **outlist lets you logically gate a whole family of beliefs on one switch via non-monotonic defeasibility**.

That's also why `inactive` is not in the *antecedents*: putting it in antecedents would mean "the imported belief requires `inactive` to be IN", which would make imported beliefs OUT by default and flip them IN only when the agent is deactivated — the opposite of what's wanted.

## 5. Summary

| Role | Field | Test | Effect of a flip |
|---|---|---|---|
| Positive precondition | `antecedents` / `inlist` | must be IN | Any going OUT kills the justification |
| Negative precondition | `outlist` | must be OUT | Any going IN kills the justification |
| Default / defeasible belief | `outlist` with empty `antecedents` | — | Assertion of any defeater retracts the belief |
| Agent kill switch | `inactive` prepended to `outlist` | — | `retract(active)` → `inactive` IN → all imported justifications fail |

## Topics to Explore

- [file] `reasons/network.py` — The full propagation loop (lines around 979–991) that recomputes `IN`/`OUT` after a `retract`/`assert_node`; it's the reference implementation of these semantics before `pg.py` duplicated them.
- [file] `reasons/import_agent.py` — See `_ensure_agent_nodes` and `_build_justifications` end-to-end, including the `created_premise` return value and whether the active node is ever re-asserted on re-import.
- [file] `reasons/pg.py` — The persistent-graph mirror (~lines 2542–2596, 3080–3160, 3520–3540); worth diffing against `network.py` to confirm the two engines can't drift semantically.
- [general] `non-monotonic-reasoning` — Doyle's original TMS `(inlist, outlist)` justification scheme as background; this codebase is a fairly literal implementation of it.
- [function] `reasons/import_agent.py:_build_justifications` — The exact point where `inactive_id` is spliced into each imported belief's outlist; the splice site for any change to the kill-switch design.

## Beliefs

- `sl-justification-requires-inlist-in-and-outlist-out` — An SL justification is valid only when every inlist node is IN *and* every outlist node is OUT; this predicate is duplicated identically in `network.py:991`, `pg.py:3538`, and `api.py:1666`.
- `node-in-iff-any-justification-valid` — A node is IN iff at least one of its justifications is valid (justifications combine as OR, antecedents/outlist combine as AND).
- `absent-outlist-node-is-out` — An outlist reference to a non-existent node is treated as OUT (`pg.py:3157` `truth_cache.get(a, "OUT")`), so defaults hold until a defeater is actually asserted — confirmed by `test_outlist_node_not_in_network`.
- `inactive-is-in-when-active-is-out` — `agent:inactive` is created with `Justification(type="SL", antecedents=[], outlist=[active_id])` (`import_agent.py:62`), making it the exact complement of `agent:active`.
- `inactive-in-outlist-causes-cascade` — Because `inactive_id` is prepended to every imported belief's outlist (`import_agent.py:223`, `pg.py:2587`), retracting `agent:active` flips `inactive` IN and cascades all imported beliefs OUT in one step.
