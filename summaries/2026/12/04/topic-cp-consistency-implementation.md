---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Search the whole repo for any code that computes "consistency of assumptions" — the observations suggest none exists, but a repo-wide grep would settle it.

## Search result

Based on the supplied repo-wide grep observations, there is **no code that computes “consistency of assumptions.”** The closest things are:

- documentation/comments saying CP assumptions “must be consistent,”
- functions that **trace** assumptions/premises,
- contradiction detection over currently held beliefs,
- integrity checks for indexes/network state.

None of these actually computes whether a set of assumptions is consistent.

### 1. The exact phrase does not exist

`grep_exact_phrase_all` searched for `"consistency of assumptions"` across the repo and returned:

```json
"matches": [],
"total_count": 0
```

So there is no symbol, docstring, prompt, test, or comment using that exact phrase.

### 2. The `consisten` matches are docs, generic wording, or unrelated integrity checks

The Python grep for `consisten` returned 12 matches, but none implement assumption-consistency computation:

- `reasons/__init__.py:13` — comment saying CP means “node is IN iff assumptions are consistent.”
- `README.md:167` — docs saying `--cp` means “assumptions must be consistent.”
- `reasons/cluster.py:50` — “ordered consistently,” unrelated.
- `reasons/derive.py:38` — “maintaining consistency without manual intervention,” generic.
- `reasons/metadata.py:3` — “consistent metadata dict,” unrelated.
- `reasons/network.py:47` — “Empty list means consistent,” but this is network/integrity validation, not assumption-set consistency.
- `reasons/api.py:4351` — keyword list containing `'inconsistent'`, not computation.
- `tests/test_dependents_integrity.py:23,25,95,134` — dependents reverse-index integrity, not assumptions.
- `tests/test_pubsub.py:225` — comment about propagation on a consistent network.

The only assumption-consistency references are documentation-level:
- `reasons/__init__.py:13`
- `README.md:167`

There is no corresponding implementation function.

### 3. The `assum` matches are tracing/retraction/review logic, not consistency checking

The `assum` grep found 53 matches. The relevant ones are:

- `reasons/network.py:261` — `trace_assumptions(self, node_id)` returns the premises a node rests on.
- `reasons/pg.py:2132` — `trace_assumptions(self, node_id, visible_to=None)` is the Postgres/DB-backed equivalent.
- `reasons/api.py:1126` — public API wrapper `trace_assumptions(...)`.
- `reasons/mcp_server.py:245` — MCP exposure of `api.trace_assumptions`.

These return **a list of premises/assumptions**, not a boolean or error list indicating whether that assumption set is consistent.

The closest use of assumptions in contradiction handling is in `reasons/network.py:341-384`, where assumptions are collected for nogood nodes and used to retract less-entrenched speculative assumptions. But that code starts from an already-detected contradiction/nogood; it does not compute “are these assumptions mutually consistent?”

Other `assum` matches are unrelated:
- `reasons/propose_update.py:44,72,73` — prompt examples about “unstated assumption.”
- `reasons/repair.py:35` — missing knowledge/antecedent repair.
- `reasons/review.py:29` — review checklist wording.

### 4. Contradiction detection is not assumption-consistency checking

`reasons/contradictions.py` is the main file that sounds related. Its `detect_contradictions(...)` function sends batches of currently held `IN` beliefs to an LLM to find sets of beliefs that cannot all be true simultaneously. That is contradiction detection over **beliefs**, not consistency computation over a CP node’s **assumption set**.

Similarly:
- `reasons/verify.py` checks whether a belief is supported by its source document.
- `reasons/review_premises.py` checks whether premises accurately reflect source material.

Neither computes logical consistency of assumptions.

### Conclusion

A repo-wide grep settles the question: **the codebase documents the idea that CP assumptions must be consistent, but it does not implement a function that computes or validates that consistency.** If such code existed, it would almost certainly appear under the `consisten` or `assum` searches as something like `check_assumption_consistency`, `is_consistent`, `validate_cp`, or an error-list-returning CP validation function. No such implementation appears in the observations.

## Topics to Explore

- [file] `reasons/network.py` — Inspect `trace_assumptions` and the contradiction/retraction logic around lines 261-384 to confirm assumptions are used for tracing and retraction, not consistency computation.
- [function] `reasons/contradictions.py:detect_contradictions` — Understand why LLM-based contradiction detection over `IN` beliefs is not the same as checking consistency of a CP assumption set.
- [function] `reasons/pg.py:trace_assumptions` — Compare the DB-backed assumption tracing implementation with the in-memory `Network` version.
- [general] `conditional-proof-justification` — Trace where CP truth values are evaluated and whether assumption consistency was intended but left unimplemented.
- [general] `repo-wide-consistency-grep` — Run a case-insensitive combined regex such as `consisten.*assum|assum.*consisten` across all file types to confirm the absence beyond Python and docs.

## Beliefs

- `no-code-computes-assumption-consistency` — The exact phrase `"consistency of assumptions"` has zero repo-wide matches, and no broader `consisten`/`assum` match implements an assumption-consistency computation.
- `cp-assumption-consistency-is-documented-but-not-implemented` — `reasons/__init__.py:13` and `README.md:167` state that CP assumptions must be consistent, but no Python function validates that condition.
- `trace-assumptions-returns-premises-not-consistency` — `reasons/network.py:trace_assumptions`, `reasons/pg.py:trace_assumptions`, and `reasons/api.py:trace_assumptions` return premise lists, not consistency results.
- `contradiction-detection-targets-in-beliefs-not-assumptions` — `reasons/contradictions.py:detect_contradictions` finds contradictions among currently held `IN` beliefs via an LLM, not consistency of CP assumption sets.
- `consistency-mentions-in-tests-are-dependents-integrity-checks` — `tests/test_dependents_integrity.py:23,25,95,134` check the dependents reverse index, not assumptions.
