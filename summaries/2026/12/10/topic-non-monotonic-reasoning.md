---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Doyle's original TMS `(inlist, outlist)` justification scheme as background; this codebase is a fairly literal implementation of it.

# Doyle's `(inlist, outlist)` Justification Scheme — Background and Implementation

## 1. Background: Doyle (1979)

In Doyle's original Truth Maintenance System, every belief corresponds to a **node** with a truth value of `IN` or `OUT`. A node is not asserted out of thin air — it is justified by one or more **justifications**. Doyle's key contribution was the shape of an **SL (Support List) justification**: a pair `(inlist, outlist)`, where

> A justification is *valid* when **every node in the inlist is `IN`** *and* **every node in the outlist is `OUT`**.

A node is `IN` iff *at least one* of its justifications is valid; otherwise it is `OUT`. That duel condition is what makes the TMS **non-monotonic**:

- `inlist` = "these facts must hold for the conclusion to hold" (monotone support)
- `outlist` = "these facts must *fail* for the conclusion to hold" (defeasible default)

Intuitively: *"Believe X if A is believed, unless B is believed."* When `B` later becomes `IN`, `X` automatically flips `OUT` and every node that depended on `X` cascades with it. When `B` is retracted, `X` is resurrected. That bidirectional cascade — through both `inlist` **and** `outlist` edges — is the reason `outlist` is registered as a *dependency*, not merely a guard.

Doyle also distinguishes **premise justifications** (no antecedent, always valid, i.e. an assertable ground fact) and **CP (conditional proof) justifications** (used for reasoning by contradiction — the consequent is assumed as an inlist). Both shapes appear in this codebase.

---

## 2. How the codebase maps to Doyle

### 2.1 Data model — `reasons/__init__.py`

The single source of truth is the `Justification` dataclass (`reasons/__init__.py:7`). Its doc comments explicitly state the equivalence (`reasons/__init__.py:11–15`):

- `line 11`: *"SL (Support List): node is IN iff ALL antecedents (inlist) are IN"*
- `line 12`: *"AND ALL outlist nodes are OUT"*
- `line 15`: *"The outlist enables non-monotonic reasoning: 'believe X unless Y is …'"*

The field names were renamed from Doyle's vocabulary but the semantics are identical (`reasons/__init__.py:20–21`):

```python
antecedents: list[str] = field(default_factory=list)  # inlist: must be IN
outlist:     list[str] = field(default_factory=list)  # must be OUT
```

`antecedents` ≡ `inlist`, `outlist` ≡ `outlist`. `type` distinguishes `"SL"` from `"CP"` (`tests/test_add_justification.py:176–183` drives the CP path via `api.add_justification("b", cp="a")`).

### 2.2 Truth computation — `reasons/network.py`

The kernel lives in `reasons/network.py`:

- `line 3`: *"Implements Doyle's (1979) TMS algorithm:"* — this is the module-level statement that the algorithm is a literal port.
- `line 979`: *"SL: all antecedents (inlist) must be IN AND all outlist must be OUT."*
- `lines 983–991` mirror Doyle's predicate directly:

  ```python
  inlist_ok = all(...)        # every antecedent IN
  ...
  return inlist_ok and outlist_ok
  ```

The identical predicate is reimplemented in the other storage backends, confirming it is an invariant of the system, not an optimization:

- `reasons/api.py:1658–1666`
- `reasons/pg.py:3096–3102`, `3159–3161`, `3538–3540`

### 2.3 Dependency registration — `reasons/network.py:116`

Doyle's algorithm is *dependency-directed*: a change to any input of a justification must trigger re-evaluation of the justified node. The codebase enforces this by treating `outlist` nodes as first-class dependents, exactly like `inlist` nodes (`reasons/network.py:116`):

> *"Register as dependent of antecedents (inlist) and outlist nodes."*

That is why the test `test_add_justification_registers_dependents` (`tests/test_add_justification.py`) asserts `net.nodes["e"].dependents` contains `"b"` even though `e` only appears in the outlist.

### 2.4 Semantics demonstrated in `tests/test_outlist.py`

The dedicated test file opens with Doyle's own sentence (`tests/test_outlist.py:3–4`):

> *"Doyle's key innovation: SL justifications have both an inlist (must be IN) and an outlist (must be OUT). 'Believe X unless Y is believed.'"*

Each Doyle clause has a corresponding test:

| Doyle clause | Test | Behavior |
|---|---|---|
| No inlist, outlist empty | `test_outlist_valid_when_out` | Default X is IN when Y is OUT |
| Same, but Y asserted | `test_outlist_invalid_when_in` | X becomes OUT |
| inlist + outlist together | `test_outlist_with_inlist` | A IN AND Y OUT ⇒ X IN |
| inlist failure dominates | `test_outlist_with_inlist_both_fail` | A OUT ⇒ X OUT even though Y is also OUT |
| Missing outlist node | `test_outlist_node_not_in_network` | Absent ⇒ treated as `OUT` ⇒ X stays IN |
| Assert outlist cascades | `test_assert_outlist_node_retracts_dependent` | Y asserted ⇒ X retracts, `"x" in changed` |
| Retract outlist restores | `test_retract_outlist_node_restores_dependent` | Y retracted ⇒ X restored |
| Cascade through chains | `test_outlist_cascade_through_chain` | Retracting Y knocks out both X and Z |
| All outlist nodes required OUT | `test_multiple_outlist_nodes` | AND across items, not OR |
| Multiple justifications are OR'd | `test_alternate_justification_survives_outlist` | X survives one violation if another justification holds |

This last row is worth emphasizing: `network.py`'s `return inlist_ok and outlist_ok` is evaluated **per justification**; node truth is then `any(is_valid(j) for j in justifications)`. That is exactly Doyle's rule.

`api.py:333` captures the degenerate case explicitly: *"Outlist-only justification (no inlist) — premise that holds unless something is believed."* That is the "default" idiom from Doyle, and the tests `test_outlist_valid_when_out` / `test_outlist_invalid_when_in` exercise it verbatim.

### 2.5 Where the outlist earns its keep in this codebase

The scheme isn't just background — it's used as a working feature in two pipelines:

**Agent retraction — `reasons/import_agent.py`**
The module docstring (`lines 7, 11`) states: *"agent:inactive is placed in the outlist of each imported belief."* Concretely (`import_agent.py:62, 232`), every imported belief gets

```python
Justification(type="SL", antecedents=[], outlist=[active_id])
```

so when the imported agent's `:active` premise is retracted, the whole import rolls back (`import_agent.py:535`). This is the canonical non-monotonic idiom — an "inactive" premise that gates a whole namespace.

**Derived negative chains — `reasons/derive.py`**
The prompt (`derive.py:46, 57, 80`) instructs the model to model *"a positive claim should only hold when a negative claim (bug/issue/gap) is OUT"*, and the parser (`derive.py:364–371`) reads an `Unless:` list into `outlist`. The gate syntax `### GATE (outlist): \`id\`` is preserved for back-compat (`derive.py:382, 412–414`). This is Doyle's `outlist` used at the application level — defeasible conclusions that flip `OUT` when a known bug fires.

### 2.6 Persistence

Round-trip is verified in `tests/test_outlist.py:200ff` (`TestOutlistPersistence`), including the `label:` field. `reasons/export_markdown.py:84` renders `j.outlist` on export, so the non-monotonic structure survives the CLI/JSON boundary.

---

## 3. What the observations do *not* show

- **The CP (conditional proof) mechanism.** `tests/test_add_justification.py:176–183` shows a `CP` justification can be *added*, but no test in the supplied observations demonstrates how CP justifications interact with `inlist`/`outlist` during truth propagation. Doyle's CP rule (assume the consequent, derive contradiction) is a distinct computational layer.
- **The propagation algorithm.** We know the *predicate* (`network.py:983–991`) and that `dependents` are registered (`network.py:116`), but not the walker that reruns the predicate across the dependency graph — how cycles are cut, how `assert_node`/`retract` schedule invalidations, or how `changed` returns to callers.
- **Premise representation.** `net.add_node("y", "Counter-evidence Y")` (no justifications) followed by `net.retract("y")` implies premises have a distinct "asserted" flag, but `network.py`'s premise-justification handling isn't visible in the slice.

Those are the natural next reads (see below).

---

## Topics to Explore

- [function] `reasons/network.py:assert_node` and the surrounding propagation loop — how a truth-value change is queued, walked through `dependents`, and short-circuited when a fixpoint is reached; this is the actual Doyle algorithm beyond the four-line predicate at `network.py:983–991`.
- [file] `reasons/derive.py` — the LLM-driven `GATE` pipeline: how `Unless:` lists are parsed (`:364–371`), validated against existing belief IDs, and stored as `outlist` justifications; this is where the non-monotonic idiom is authored, not just consumed.
- [file] `reasons/import_agent.py` — the `agent:inactive` / `:active` retraction pattern (`:11, 62, 232, 535`); a self-contained case study of using `outlist` to make an entire namespace defeasible.
- [general] `CP-justification-semantics` — the code path invoked by `api.add_justification(..., cp="a")` (`tests/test_add_justification.py:176–183`); Doyle's conditional-proof rule is not visible in the supplied scratch and is the remaining piece of the TMS to understand.
- [file] `tests/test_outlist.py` — the executable spec for the scheme; keeping this file nearby while reading `network.py` is the fastest way to verify that the four-line predicate is applied at every justification site (`api.py:1658–1666`, `pg.py:3096–3102, 3159–3161, 3538–3540`).

## Beliefs

- `justification-validity-requires-inlist-in` — An SL justification is valid only when every node in its `antecedents` (the Doyle `inlist`) is `IN` (`reasons/network.py:983–991`, `reasons/__init__.py:20`).
- `justification-validity-requires-outlist-out` — The same SL justification additionally requires every node in its `outlist` to be `OUT`; the two conditions are AND-ed, not OR-ed (`reasons/network.py:979, 991`, `tests/test_outlist.py:80–91`).
- `node-truth-is-any-valid-justification` — A node is `IN` iff at least one of its justifications is valid; multiple justifications are OR-ed, so a backup justification rescues a node whose primary path is defeated (`tests/test_outlist.py:150–167`).
- `outlist-registers-dependents` — `outlist` nodes are recorded as dependents of the justified node, so asserting or retracting any of them triggers the same cascade as an antecedent change (`reasons/network.py:116`, `tests/test_add_justification.py:test_add_justification_registers_dependents`).
- `import-agent-uses-outlist-inactive-premise` — Imported agent beliefs carry the agent's `:inactive` premise in their `outlist`, so retracting `:active` cascades the whole namespace `OUT` purely through Doyle's non-monotonic mechanism (`reasons/import_agent.py:11, 62, 232, 535`).
