---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Search for the implementation of the CP semantic “node is IN iff assumptions are consistent” described at `reasons/__init__.py:13`.

# Search for the CP semantic implementation

**Bottom line:** the gathered observations do **not** contain an implementation of the CP semantic described at `reasons/__init__.py:13`. They show the CP contract in a docstring, but no code path that evaluates “assumptions are consistent.”

### What the observations show

- The semantic is declared in the `Justification` docstring at `reasons/__init__.py:13`:
  - `- CP (Conditional Proof): node is IN iff assumptions are consistent`
- The `Justification` dataclass exposes:
  - `type` with comment `# "SL" or "CP"`
  - `antecedents`
  - `outlist`
  - `label`
  - `content_hash`
  
  There is **no `assumptions` field** in the observed dataclass.

- The generic node-in rule is stated in `reasons/__init__.py:30`:
  - `A node is IN if ANY of its justifications is valid.`
- The same generic rule appears in `reasons/network.py:963`:
  - `A node is IN if ANY justification is valid. Prefers the newest`
- Related debugging/explanation entry points exist:
  - `reasons/network.py:819` — traces why a node is IN or OUT
  - `reasons/api.py:1106` — API method to explain why a node is IN or OUT
  - `reasons/cli.py:3362` — CLI `explain` command

However, none of those observed snippets show a CP-specific branch such as “check whether assumptions are consistent.”

- The observed search for `"assumptions"` returned **0 matches**.
- The observed search for `"consistent"` returned **0 matches**.
- The searches for a central `is_in` / `in_node` predicate returned **no definitions** in the gathered observations.

This strongly suggests that either:

1. CP is only documented in the model but not implemented in the covered search results, or
2. CP is implemented under different terminology / in a part of the codebase not captured by these searches.

### Related but distinct behavior

- `reasons/derive.py:35` describes outlist gating:
  - “the conclusion is OUT while the outlist node is IN, and flips IN when it goes OUT”
  
  That is the SL / non-monotonic outlist behavior, not the CP “assumptions are consistent” behavior.

- `tests/test_import_agent.py:317` tests outlist gating:
  - `"JSON import: when outlist node is IN, gated belief stays OUT."`
  
  Again, this is not evidence of CP consistency checking.

- `reasons/__init__.py` also defines `Nogood`, described as:
  - `"A recorded contradiction — these node IDs cannot all be IN simultaneously."`
  
  This sounds like it could be part of a consistency check, but the observations do not show any `Nogood` usage tied to CP justification evaluation.

### What is missing

To locate the actual CP implementation, the next search should look for:

- literal comparisons such as `j.type == "CP"` or `type == "CP"`
- a justification-validity function used by `reasons/network.py:963`
- consistency checks over assumptions
- uses of `Nogood` or contradiction lookup during justification validation
- tests that construct a `Justification(type="CP", ...)` and assert IN/OUT behavior

The observations provided are therefore **insufficient to point to a concrete CP implementation function**. The only confirmed CP artifact is the contract at `reasons/__init__.py:13`.

## Topics to Explore

- [file] `reasons/network.py` — Contains the generic “node is IN if any justification is valid” rule at line 963; inspect the surrounding recompute/justification-validation code for a `CP` branch.
- [file] `reasons/derive.py` — Contains the outlist-gating semantics at line 35; verify whether this layer distinguishes SL from CP or only implements SL-style gating.
- [general] `CP-justification-validation` — Search for `j.type == "CP"`, assumption consistency checks, and calls that decide whether a `Justification` is valid.
- [general] `nogood-consistency-checking` — Explore how the `Nogood` dataclass in `reasons/__init__.py` is used; CP consistency may depend on contradiction detection.
- [file] `tests/test_import_agent.py` — Existing test at line 317 covers outlist gating, not CP; look for any tests that exercise `Justification(type="CP")`.

## Beliefs

- `cp-semantics-is-doc-only-in-observed-results` — The phrase “node is IN iff assumptions are consistent” appears only in the `reasons/__init__.py:13` docstring in the gathered search results.
- `justification-model-has-no-assumptions-field` — The observed `Justification` dataclass has `antecedents` and `outlist`, but no field named `assumptions`.
- `searches-for-assumptions-and-consistent-return-zero` — Codebase searches for `"assumptions"` and `"consistent"` returned zero matches in the observations.
- `generic-node-in-rule-is-in-network-py` — `reasons/network.py:963` states the generic rule that a node is IN if any justification is valid.
- `observed-outlist-test-does-not-cover-cp` — The test at `tests/test_import_agent.py:317` verifies outlist gating, not CP assumption consistency.
