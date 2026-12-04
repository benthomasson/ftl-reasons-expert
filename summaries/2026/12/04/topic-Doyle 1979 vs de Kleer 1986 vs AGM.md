---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: A short reading list to nail terminology: Doyle 1979 for the algorithm, de Kleer 1986 for the noun *nogood*, Gärdenfors–Makinson 1988 or Doyle 1983 *The Ins and Outs of Reason Maintenance* for *entrenchment*.

# Reading List Context: Grounding Terminology in `reasons`

This reading list is best understood as **"the four papers behind the lexical choices in the code"** — not four equally-represented citations. Only Doyle 1979 is actually cited in the repo; the other three are terminology back-references that explain *why* the code uses words like "nogood" and "entrenchment" even though it doesn't cite the sources.

## 1. Doyle 1979 — *A Truth Maintenance System* (the algorithm)

This is the **explicit, load-bearing citation**. It appears in:

- `README.md:3` — "An implementation of Doyle's (1979) Truth Maintenance System."
- `README.md:198` — the sole entry in the References section.
- `CLAUDE.md:5` — "based on Doyle's 1979 Truth Maintenance System."
- `reasons/__init__.py:1` — `"""Reason Maintenance System — data model based on Doyle (1979)."""`

The Doyle-1979 vocabulary maps directly onto the data model in `reasons/__init__.py` (Node, Justification, Nogood dataclasses per `CLAUDE.md:17`):

| Doyle term | Where it lives |
|---|---|
| Node / belief | `CLAUDE.md:13` |
| Justification (SL) | `CLAUDE.md:15`, `README.md:9` |
| IN/OUT truth values | `CLAUDE.md:13`, `README.md:7` |
| Premise (no justifications) | `README.md:7` |
| Retraction cascade | `README.md:11`, `CHANGELOG.md:123` |
| "Restoration without rederivation" | `README.md:11`, `CLAUDE.md:95` |

Read Doyle 1979 if you want to understand **why `reasons add --sl` is the primitive and `--cp` / `--unless` are the extensions** (the CP justifications and outlist appear in `README.md:174-177` and `CLAUDE.md:16` but aren't native Doyle — they're the TMS lineage including de Kleer).

## 2. de Kleer 1986 — the noun *nogood*

The concept is **central to this codebase** but **de Kleer is not cited anywhere**. The noun appears throughout:

- `README.md:13` — "A **nogood** records a contradiction: a set of nodes that cannot all be IN simultaneously."
- `reasons/contradictions.py:4` — "of beliefs that cannot all be true simultaneously (nogoods)."
- `reasons/mcp_server.py:223` — `def nogood(node_ids: list[str]) -> str:` (the MCP tool entrypoint).
- `reasons/compact.py:80-91`, `reasons/export_markdown.py:116-119`, `reasons/export_card.py:58`, `reasons/import_agent.py:239` — all handle `network.nogoods`.

So this citation exists to **explain the terminology the code already uses**. de Kleer's ATMS work is where "nogood" as a noun (a set of assumptions that can't coexist) enters the vocabulary. The codebase's definition at `README.md:13` is essentially the textbook definition — reading de Kleer gives you the *justification for calling the record a nogood rather than a "conflict" or "constraint violation."*

## 3. Gärdenfors–Makinson 1988 *or* Doyle 1983 — *entrenchment*

Also **not cited in the repo**, but the term appears in the design rationale:

- `CLAUDE.md:16` — "traces backward to find the responsible premise using **entrenchment scoring**"
- `CHANGELOG.md:123` — "Backtracking: **entrenchment scoring** protects evidence over speculation"
- `CLAUDE.md:41` — `test_backtracking.py # Trace, find_culprits, entrenchment`

Two useful signals from the observations:

1. **`find_entrenchment_symbol` returned 0 definitions.** There is no function named `entrenchment` in the codebase. The score is computed inline inside the backtracking path (likely `find_culprits` per `CLAUDE.md:41`), which means the term is conceptual, not API-level.
2. The two-paper option is deliberate: **Gärdenfors–Makinson 1988** formalizes entrenchment as an ordering over beliefs (the theory you'd cite from a KRR paper), while **Doyle 1983, *The Ins and Outs of Reason Maintenance*** is where Doyle himself frames reason maintenance in the "ins/outs" vocabulary the codebase already uses for IN/OUT (see `CLAUDE.md:13`, `README.md:7`). Either gives you the *reason* the backtracking policy prefers premises marked as evidence over premises marked as speculation — the exact behavior promised in `CHANGELOG.md:123`.

## What the observations *don't* cover

The repo **does not actually cite** de Kleer, Gärdenfors–Makinson, or Doyle-1983 anywhere in Markdown, Python, or JSON. If you want the reading list reflected in the codebase itself, the natural place to add it is `README.md:198` (currently Doyle-only) — that's the only References section present.

## Topics to Explore

- [file] `README.md` — The References section at `README.md:198` cites only Doyle (1979); this is where the three additional citations would naturally be added to align docs with the terminology actually used in `CLAUDE.md:16` and `CHANGELOG.md:123`.
- [file] `reasons/contradictions.py` — Ground-truth of how the noun *nogood* is parsed and represented (`reasons/contradictions.py:4`, `:82`, `:104`), useful for checking that the *de Kleer*-flavored reading matches the in-code definition.
- [function] `reasons/mcp_server.py:nogood` — The single public function implementing the verb form of the noun; the boundary between the *de Kleer* noun and Doyle-style retraction/backtracking.
- [file] `tests/test_backtracking.py` — Described as covering "Trace, find_culprits, entrenchment" (`CLAUDE.md:41`); since `find_entrenchment_symbol` returned zero matches, this is the file most likely to reveal how entrenchment scoring is actually computed (inline in `find_culprits`, most likely).
- [general] `entrenchment-scoring-implementation` — There is no symbol named `entrenchment` anywhere in the code despite the term driving `CLAUDE.md:16` and `CHANGELOG.md:123`; worth tracing how the score protects evidence over speculation in the backtracking path.

## Beliefs

- `doyle-1979-cited-as-sole-reference` — The README's References section (`README.md:198`) cites only Doyle (1979), and the package docstring at `reasons/__init__.py:1` attributes the data model to the same paper.
- `nogood-is-mutually-exclusive-in-set` — A nogood is defined in-code as a set of nodes that cannot all be IN simultaneously (`README.md:13`, `reasons/contradictions.py:4`).
- `entrenchment-scoring-requires-backtracking` — Entrenchment scoring is invoked only in the backtracking path after a nogood is detected (`CLAUDE.md:16`, `CHANGELOG.md:123`), not as a standalone propagation rule.
- `entrenchment-has-no-dedicated-symbol` — No `entrenchment` symbol exists in the codebase; the behavior is exercised in `tests/test_backtracking.py` (`CLAUDE.md:41`) and exposed only via prose in `CLAUDE.md` and `CHANGELOG.md`.
- `nogood-exposed-via-mcp-server` — The verb form `nogood` is implemented exactly once, at `reasons/mcp_server.py:223`, receiving `node_ids: list[str]` and returning a string.
