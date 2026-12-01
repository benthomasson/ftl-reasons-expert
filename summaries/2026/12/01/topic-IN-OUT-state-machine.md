---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: The Doyle TMS two-state model and why "no support yet" is expressed as a premise rather than a third state.

## Doyle TMS two-state model in this codebase

The model is deliberately small:

- A **node** is a belief with truth value `IN` or `OUT` (`README.md:5`, `CLAUDE.md` Key Concepts). This is the entire truth-value space.
- A **justification** encodes support: an SL justification is valid when all antecedents are `IN`; outlist nodes provide non-monotonic “unless” semantics (`README.md` Core Ideas).
- A **premise** is a node with **no justifications** and is `IN` by default (`reasons/__init__.py:31`, `reasons/network.py:89`).
- Retraction cascades propagate `OUT` through dependents whose justifications become invalid; restoration recomputes dependents when a node returns `IN` (`README.md` Core Ideas, `reasons/derive.py:37`).
- The design explicitly avoids a third truth value: `CLAUDE.md` Design Decisions says “No STALE status — uses IN/OUT only; staleness triggers retraction.”

So Doyle’s two-state model here is not “supported / unsupported / unknown”; it is “believed / not believed,” with support structure stored separately as justifications.

## Why “no support yet” is a premise, not a third state

“No support yet” is represented as a **premise**, not as a third truth state, because the code separates **truth value** from **justification structure**:

1. **Truth value is only `IN`/`OUT`. Support is not a truth value.**
   A node with no justifications is structurally a premise, and premises are `IN` by default (`reasons/network.py:89`, `reasons/__init__.py:31`). The absence of justifications is not “unknown”; it is the definition of a premise.

2. **Creating without `--sl` or `--cp` creates a premise.**
   `.claude/skills/reasons/SKILL.md:31` says a premise is created when you `add` without `--sl` or `--cp`. That is exactly the “no support yet” path: the system treats the node as an assumption/observation rather than inventing an `UNSUPPORTED` state.

3. **Premises are ground truth, not unresolved nodes.**
   `reasons/review_premises.py:3` says premises are taken as ground truth and have no antecedents. `reasons/derive.py:32` calls base premises “observable facts with no justifications.” A missing justification means “this is a base belief,” not “this belief is in epistemic limbo.”

4. **Premises are still two-state.**
   A premise defaults to `IN`, but it can be retracted to `OUT`. The README example retracts the premise `source-uses-langgraph` and shows it as `[-] ... (premise)`. So “premise” is a structural role, not a permanent truth value.

5. **APIs enforce the distinction.**
   Operations that require justifications reject nodes that have none: `reasons/network.py:712`, `reasons/api.py:1433`, and `reasons/api.py:1531` raise for “premise (no justifications)” / “has no justifications to defeat.” Listing code also skips premises with reason `"premise (no justifications)"` at `reasons/api.py:1652`. `reasons/export_card.py:56` counts premises by `not n.justifications`.

6. **“Unsupported” appears as an audit label, not a TMS truth value.**
   Strings like `unsupported-superlative` and `unsupported-conjunct` in `reasons/propose_update.py:17,45` and `reasons/review.py:72,86,101` are review categories, not node truth states. They do not add a third state to the TMS.

A third state such as `NO_SUPPORT_YET` would conflate justificatory support with belief status. This implementation instead says: if a node has no justifications, it is a premise and therefore `IN` by default; if you do not want to believe it, retract it to `OUT`. That preserves the two-state propagation model, retraction cascades, and restoration semantics.

**Caveat:** the observations do not include the full `Node` dataclass or full `Network` propagation implementation, so the exact internal enum/string representation is not visible. The README, CLAUDE.md, and code snippets are sufficient to establish that the design uses only `IN`/`OUT` plus premises/justifications, not a third “no support” truth state.

## Topics to Explore

- [file] `reasons/network.py` — Read the full propagation, add-node, retract, and premise-handling logic around the snippets at lines 89, 546, and 712.
- [file] `reasons/__init__.py` — Inspect the `Justification` dataclass and node representation to see how `IN`/`OUT` and empty justifications are modeled.
- [file] `reasons/storage.py` — See how retracted nodes remain stored for restoration without rederivation.
- [file] `tests/test_network.py` — Tests around retraction cascades and diamond dependencies show the two-state propagation contract in action.
- [general] `non-monotonic-outlist` — Explore how outlist justifications interact with the two-state model without introducing a third truth value.

## Beliefs

- `tms-truth-values-are-in-and-out-only` — The TMS uses only `IN` and `OUT` as node truth values; there is no `STALE` or `UNSUPPORTED` truth state by design.
- `premise-is-a-no-justification-node` — A node with no justifications is classified as a premise and defaults to `IN`.
- `premise-is-a-structural-role-not-a-truth-state` — Premise vs derived is a justification-structure classification, not a third truth value; premises can still be retracted to `OUT`.
- `retracted-nodes-remain-stored-for-restoration` — Retracted nodes stay in the database so they can be restored without rederivation.
- `missing-justifications-block-justification-operations` — APIs that require justifications reject premise nodes with “no justifications” errors.
