---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Locate the actual production call sites that use `node.dependents` to limit work; they were not present in the observations.

## Finding

The observations are **not sufficient to locate the actual production call sites that use `node.dependents` to limit work**. They contain direct `node.dependents` references, but not the surrounding control flow needed to prove any of them are work-limiting call sites.

The key negative signal is:

- `grep_dependents_production_reasons`: `0` matches for `\.dependents`
- `grep_dependents_production_reasons_lib`: `0` matches for `\.dependents`

So the production-scoped searches did **not** find the requested call sites, even though the broader `node\.dependents` grep found 15 matches.

## What the observations do show

### Direct `node.dependents` references

The broad grep found direct `node.dependents` usage only in:

- `reasons/compact.py:146` — `dep_count = len(node.dependents)`
- `reasons/network.py:34` — `node.dependents = set()`
- `reasons/network.py:318` — `score += len(node.dependents) * 10`
- `reasons/network.py:592` — `challenge_node.dependents.add(target_id)`
- `reasons/api.py:975` — serializes `sorted(node.dependents)`
- `reasons/api.py:3035` — iterates over `node.dependents`
- `reasons/api.py:3209` — iterates over `node.dependents`
- `reasons/api.py:3370-3371` — displays dependents in generated text
- `reasons/api.py:3531` — checks `has_dependents and not node.dependents`
- `reasons/api.py:3569` — reports `len(node.dependents)`
- `reasons/api.py:5363-5372` — moves dependent IDs between old/new nodes

Most of these are serialization, display, scoring, iteration, or mutation. None of the observed snippets show a clear “limit work” decision such as “if this node has no dependents, skip expensive derivation/compaction/query work.”

### Candidate work-limiting guards, but not direct `node.dependents`

The guard-pattern grep found several `has_dependents` checks:

- `reasons/derive.py:480` — `if premises_only or has_dependents or need_depth:`
- `reasons/derive.py:485` — `if has_dependents and k not in referenced:`
- `reasons/derive.py:499` — `if premises_only or has_dependents or need_depth:`
- `reasons/pg.py:1209` — `if has_dependents:`

These are the closest observed candidates for “limit work” logic, but they guard on a local `has_dependents` variable, **not directly on `node.dependents`**. The observations do not show where `has_dependents` is assigned or whether it is computed from `node.dependents`.

Other non-direct references appear in:

- `reasons/build_wiki.py:147,212` — `if dependents:`
- `reasons/propose_update.py:149-151` — `if dependents:` and iteration over `dependents`
- `reasons/report_gated.py:65` — display text based on a `dep` value
- `reasons/cli.py:390,403,601,868,1485` — CLI display/formatting of a `dependents` field

Again, these are not shown to be production work-limiting call sites using `node.dependents`.

## What is missing

To actually locate the requested call sites, we need:

1. The function bodies around `reasons/derive.py:480-499` and `reasons/pg.py:1209` to see how `has_dependents` is computed.
2. The function body around `reasons/compact.py:146` to see whether `dep_count` gates a compaction path.
3. The definition or construction sites of the node object to see where `dependents` is assigned, aliased, or exposed.
4. A full-repo search for related forms such as `getattr(node, "dependents")`, `node.dependents` outside `reasons/`, or variables assigned from `node.dependents`.
5. The production source roots that `grep_dependents_production_reasons` and `grep_dependents_production_reasons_lib` actually searched. Since both returned zero, they likely do not cover the code that contains the broad matches.

The `find_symbol_dependents` result is also empty (`definitions: []`), which suggests the symbol search did not find an explicit `dependents` definition, possibly because it is an instance attribute assigned elsewhere.

## Topics to Explore

- [file] `reasons/derive.py` — Inspect around lines 480-499 to see how `has_dependents` is computed and whether it is derived from `node.dependents`.
- [file] `reasons/pg.py` — Inspect around line 1209 to understand the `has_dependents` guard and what work it prevents.
- [file] `reasons/compact.py` — Inspect around line 146 to see whether `dep_count = len(node.dependents)` gates or limits compaction work.
- [general] `full-repo-dependents-search` — Search all source roots for `.dependents`, `getattr(..., "dependents")`, and local aliases, since the production-scoped greps returned zero.
- [file] `reasons/api.py` — Inspect around lines 3520-3540 and 5360-5372 to distinguish validation/reparenting logic from actual work-limiting logic.

## Beliefs

- `direct-node-dependents-references-are-in-compact-network-api` — In the provided broad grep, direct `node.dependents` references occur only in `reasons/compact.py`, `reasons/network.py`, and `reasons/api.py`.
- `derive-work-guards-use-local-has-dependents` — The observed guards at `reasons/derive.py:480`, `:485`, and `:499` branch on a local `has_dependents` variable, not directly on `node.dependents`.
- `pg-work-guard-uses-local-has-dependents` — `reasons/pg.py:1209` gates on `has_dependents`, not on a direct `node.dependents` expression.
- `api-dependents-usage-is-output-validation-and-reparenting` — `reasons/api.py` uses `node.dependents` for serialization, display, validation, iteration, and reparenting in the observed lines.
- `production-dependents-greps-returned-zero` — The searches named `grep_dependents_production_reasons` and `grep_dependents_production_reasons_lib` returned zero `.dependents` matches, so the requested production call sites are outside those searched scopes or absent from the observations.
