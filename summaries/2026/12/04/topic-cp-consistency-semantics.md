---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Investigate Doyle/ATMS CP semantics ("assumption-based" vs "conditioned" justifications) to know what "consistency" should mean in this codebase versus what is implemented.

## Answer

### What “consistency” should mean under Doyle/ATMS CP semantics

The codebase’s own doc says it is based on Doyle (1979) and defines CP as:

> “CP (Conditional Proof): node is IN iff assumptions are consistent”  
> — `reasons/__init__.py:13`

In Doyle/ATMS-style reason maintenance, that should not mean “the reverse index has no errors.” It means something like:

- **Doyle TMS view:** a node is IN only while its supporting justifications are valid under the current global assumption assignment, and no contradiction/nogood is active among the assumptions. A contradiction triggers dependency-directed retraction of a responsible assumption.
- **ATMS / assumption-based view:** each node has one or more **environments** — sets of assumptions under which it holds. A conditioned justification is valid only for environments that are consistent, i.e. that contain no active nogood as a subset. You do not globally retract assumptions; you filter labels/environments.
- **Conditioned-justification view:** the justification carries the assumptions it depends on. It is applicable only if that assumption set is jointly consistent with all known nogoods.

So the semantic predicate should be approximately:

```text
justification is valid iff
  antecedents are satisfied
  and outlist nodes are OUT
  and assumptions(justification) is not a superset of any active nogood
```

or, in ATMS terms:

```text
environment E is consistent iff no nogood N is a subset of E
```

### What is actually implemented, based on the observations

The implementation appears much closer to a **single-context Doyle-style TMS** than to an ATMS with labels/environments.

Key evidence:

- Nodes are represented with a single global `truth_value` of `"IN"` or `"OUT"`. The contradiction tests construct nodes that way and filter on `truth_value == "IN"` (`tests/test_contradictions.py`, `_make_nodes`, and `detect_contradictions` tests).
- `Network.trace_assumptions()` returns a flat `list[str]` of premises that “support this node” (`reasons/network.py:261-265`). It is not an ATMS label — there is no observed representation of multiple alternative assumption environments per node.
- `pg.py` mirrors the same idea: it recursively traces assumptions and builds `assumptions_by_node` as a flat premise list (`reasons/pg.py:2132`, `3297-3313`, `3373-3395`).
- Contradiction repair is global: the network collects assumptions for each nogood node, unions them into `all_premises`, and sorts least-entrenched assumptions first for retraction (`reasons/network.py:347-384`). That is Doyle-style global repair, not ATMS label filtering.
- Nogood detection is LLM-driven and heuristic: `reasons/contradictions.py` sends current IN beliefs to an LLM and parses `### NOGOOD ...` blocks (`reasons/contradictions.py:57-104`). It checks only currently IN beliefs, batches randomly, and optionally clusters semantically. It is not an exhaustive nogood checker.
- The only observed “consistency” claim specific to CP is `reasons/__init__.py:13`. The other “consistent” matches are mostly about structural integrity of the dependents index, e.g. `tests/test_dependents_integrity.py:23`, or unrelated output wording.

### The likely gap

The codebase says CP means “node is IN iff assumptions are consistent,” but the observed implementation does not appear to evaluate that predicate per justification or per environment.

Instead, the implemented loop looks like:

1. Maintain one global IN/OUT assignment.
2. Use `trace_assumptions()` to find the premises a current conclusion rests on.
3. Detect nogoods heuristically, mainly among current IN beliefs.
4. When a contradiction is found, retract a least-entrenched premise/assumption.
5. Re-propagate.

That gives you **global consistency by repair**, not **conditioned justification consistency by construction**. A node can be marked IN because its antecedents are IN, even though the code has not checked that the node’s full traced assumption set avoids every stored nogood. Consistency is enforced only after an explicit contradiction is detected and handled.

So the practical answer for this codebase is:

> “Consistency” should mean: for the relevant CP/conditioned assumption set, no active nogood is a subset of that assumption set.  
> What is implemented, as far as the observations show, is: no LLM-detected contradiction among currently IN beliefs, followed by retraction of a least-entrenched premise.

### What is missing to fully confirm the gap

The observations are insufficient to verify the complete CP implementation. Specifically, we would need:

- The full `Justification` definition in `reasons/__init__.py:7` — does it contain assumption/environment/CP fields, or only antecedents/outlist?
- The full propagation/justification-evaluation code in `reasons/network.py` — does it ever check `trace_assumptions()` against stored nogoods before marking a node IN?
- `api.add_nogood` / contradiction-application code — how nogoods are stored and when they are checked.
- The equivalent PG-backed implementation in `reasons/pg.py` — whether it has any label/environment machinery.
- Tests specifically for CP, conditional proof, or assumption consistency. The observed tests mostly exercise LLM nogood parsing and global IN/OUT filtering.

### Summary table

| Aspect | CP/ATMS expectation | Observed implementation |
|---|---|---|
| Truth representation | labels/environments or per-justification assumptions | single global `truth_value` IN/OUT |
| Assumption trace | per-justification environment | flat premise list via `trace_assumptions` |
| Consistency check | assumption set avoids active nogoods | LLM nogood detection over current IN beliefs |
| Repair | filter labels or reject conditioned justification | retract least-entrenched premise globally |
| Completeness | exhaustive nogood/environment check | heuristic, batched, LLM-dependent |
| CP line | `node IN iff assumptions consistent` | no observed check of that predicate during justification evaluation |

## Topics to Explore

- [file] `reasons/__init__.py` — Inspect the full `Justification` dataclass/class to see whether it actually models assumptions, environments, or CP-native fields.
- [function] `reasons/network.py:trace_assumptions` — Verify whether it traces one supporting justification or all alternative support paths, and whether its result is ever checked against nogoods before a node is marked IN.
- [file] `reasons/contradictions.py` — Understand the LLM nogood detection scope: it currently checks current IN beliefs in batches/clusters, not arbitrary assumption environments.
- [function] `reasons/pg.py:trace_assumptions` — Compare the PG-backed assumption tracing with `network.py` to see if both share the same flat-premise, global-repair semantics.
- [general] `CP-consistency-tests` — Search for tests covering `CP`, `conditional proof`, and assumption-set consistency; the observed tests do not appear to validate ATMS-style labels or conditioned justification validity.

## Beliefs

- `codebase-uses-global-truth-values` — Nodes expose one `truth_value` of `IN` or `OUT`; contradiction detection filters on that value rather than per-assumption labels.
- `trace-assumptions-returns-flat-premise-list` — `Network.trace_assumptions` returns a `list[str]` of premises, not ATMS environments or multiple labels.
- `contradiction-detection-is-llm-heuristic` — `detect_contradictions` batches current IN beliefs and parses LLM-generated `NOGOOD` blocks, so it is not an exhaustive consistency check.
- `contradiction-repair-retracts-least-entrenched-premise` — Network contradiction handling collects assumptions by nogood node and sorts least-entrenched assumptions first for retraction.
- `cp-consistency-claim-not-evidenced-in-observations` — The only observed CP consistency statement is `reasons/__init__.py:13`; no observed code evaluates “node IN iff assumption set avoids nogoods” per justification.
