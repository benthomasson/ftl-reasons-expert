---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: There is no symbol named `entrenchment` anywhere in the code despite the term driving `CLAUDE.md:16` and `CHANGELOG.md:123`; worth tracing how the score protects evidence over speculation in the backtracking path.

The premise needs a small correction: the code **does** contain the entrenchment concept, but not as a public symbol named `entrenchment`. It appears as a private helper and a dict key:

- `reasons/network.py:291` defines `Network._entrenchment(self, node_id: str) -> int`
- `reasons/network.py:368` computes `entrenchment = self._entrenchment(premise_id)`
- `reasons/network.py:373` stores it under the string key `"entrenchment"`
- `reasons/network.py:377` sorts culprit candidates by `c["entrenchment"]`
- `reasons/pg.py:3330` defines the SQLite-backed counterpart `_entrenchment(self, cur, node_id)`
- `reasons/pg.py:3318`, `3324`, `3327` use and sort by the same `"entrenchment"` field

So the docs at `CLAUDE.md:16` and `CHANGELOG.md:123` are referring to the behavior of `_entrenchment`, not to a public API symbol.

## How the score protects evidence over speculation

The backtracking path is:

1. `find_culprits` traces a nogood back to responsible premises.
2. For each premise, it computes `_entrenchment(premise_id)`.
3. It builds candidate dicts containing `"premise"`, `"would_resolve"`, `"dependent_count"`, and `"entrenchment"` (`reasons/network.py:368-373`, `reasons/pg.py:3318-3324`).
4. It sorts candidates by entrenchment and documents that as “least entrenched first” (`reasons/network.py:340`, `reasons/network.py:377`, `reasons/pg.py:3327`).
5. `add_nogood` then performs dependency-directed backtracking against the responsible premises (`reasons/network.py:381-420`, `reasons/pg.py:2083-2120`). The API exposes the chosen victim as `backtracked_to = culprits[0]["premise"]` (`reasons/api.py:1848`), and the CLI prints it at `reasons/cli.py:820-821`.

The tests define the intended ordering:

- `tests/test_backtracking.py:230`: source-backed evidence premise is more entrenched than a plain basis premise.
- `tests/test_backtracking.py:259`: sourced premise is more entrenched than unsourced premise.
- `tests/test_backtracking.py:266`: `OBSERVATION > DERIVED`.
- `tests/test_backtracking.py:275`: “popular” node is more entrenched than “lonely” node.

That means the score is meant to rank premises so that low-entrenchment candidates—especially derived/speculative/unsourced ones—are retracted first, while evidence-like premises survive. The behavioral test `test_nogood_retracts_speculation_not_evidence` encodes the motivating case: a sourced “finite-tree-gap-closes” evidence node should remain `IN`, while the speculative `tree-as-genealogy` node or its premise is retracted.

## What the observations do not show

The exact scoring formula is missing. We only see the signature and docstring at `reasons/network.py:291-292` and the SQLite counterpart at `reasons/pg.py:3330`, not the full bodies. So we can say the score is behaviorally intended to protect evidence over speculation, but we cannot verify the exact weights, tie-breakers, or how `dependent_count` affects the score.

There is also an inconsistency worth checking: `find_score_evidence_speculation_terms` returned zero matches even though `tests/test_backtracking.py` clearly contains “evidence” and “speculation” text. That likely means the search scope or pattern did not cover the relevant files/lines, not that the terms are absent from the codebase.

## Topics to Explore

- [function] `reasons/network.py:_entrenchment` — Read the full body to see the exact integer scoring formula for source, node type, dependents, and other factors.
- [function] `reasons/network.py:find_culprits` — Trace how premises are gathered, scored, deduplicated, and sorted before `add_nogood` selects a victim.
- [function] `reasons/network.py:add_nogood` — Confirm exactly how the first culprit is retracted and how the `backtrack` log entry is written.
- [file] `reasons/pg.py` — Compare the SQLite-backed `_entrenchment`, `find_culprits`, and `add_nogood` implementations against `reasons/network.py` for parity.
- [file] `tests/test_backtracking.py` — Use the entrenchment tests as the behavioral contract for expected score ordering and backtracking outcomes.

## Beliefs

- `entrenchment-is-private-method` — The scoring routine is implemented as `_entrenchment` in `reasons/network.py` and `reasons/pg.py`, not as a public symbol named `entrenchment`.
- `find-culprits-sorts-by-entrenchment-ascending` — `find_culprits` computes `entrenchment` for each premise and sorts candidates by that key, lowest first (`reasons/network.py:368-377`, `reasons/pg.py:3318-3327`).
- `add-nogood-retracts-first-culprit` — `add_nogood` uses dependency-directed backtracking and the API reports `culprits[0]["premise"]` as `backtracked_to` (`reasons/api.py:1848`).
- `entrenchment-protects-evidence-over-speculation` — Tests assert that source-backed evidence, observations, and popular premises score higher than unsourced, derived, or lonely premises (`tests/test_backtracking.py:230-275`).
- `pg-duplicates-network-entrenchment-path` — `reasons/pg.py` contains a SQLite-backed duplicate of the entrenchment/culprit sorting path, including `_entrenchment(cur, node_id)` at line 3330.
