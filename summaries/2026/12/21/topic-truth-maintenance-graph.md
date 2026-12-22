---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: The IN/OUT + SL + outlist semantics shared with the SQLite backend; useful for checking behavioral parity across backends.

# IN/OUT + SL + outlist: the shared semantics (and why they matter for backend parity)

## The core model

This codebase implements a Doyle-style reason maintenance system. Every belief is a node with a two-valued status — `IN` (believed) or `OUT` (not believed) — and beliefs are connected by justifications of type `SL` ("support list"). An SL justification has two parts:

- **`antecedents`** (the "inlist"): nodes that must be IN
- **`outlist`**: nodes that must be OUT

The canonical statement is in `reasons/__init__.py:12` — a justification is valid when all antecedents are IN **"AND ALL outlist nodes are OUT"** — and the dataclass field at `reasons/__init__.py:21` carries the comment `# must be OUT`. Line 15 names the payoff: *"The outlist enables non-monotonic reasoning: 'believe X unless Y is [believed]'"*.

So the derivation rule, shared by every backend:

> **A node is IN iff it has at least one valid SL justification — every antecedent IN and every outlist member OUT.**

This makes outlist members *first-class dependency edges*: flipping an outlist node's status invalidates its dependents, exactly like flipping an antecedent does — just in the opposite direction. `reasons/derive.py:35` states it precisely: the gated conclusion *"is OUT while the outlist node is IN, and flips IN when it goes OUT."*

## How PostgreSQL mirrors the same contract

`reasons/pg.py` (the `PgApi` backend, lines ~22–86) encodes the identical model in SQL:

| Python model (`reasons/__init__.py`) | PostgreSQL schema (`reasons/pg.py`) |
|---|---|
| `truth_value ∈ {IN, OUT}` | `rms_nodes.truth_value TEXT ... DEFAULT 'IN' CHECK (truth_value IN ('IN', 'OUT'))` |
| `Justification(type="SL", ...)` | `rms_justifications.type TEXT ... CHECK (type IN ('SL', 'CP'))` |
| `antecedents: list[str]` | `antecedents JSONB NOT NULL DEFAULT '[]'` |
| `outlist: list[str]` | `outlist JSONB NOT NULL DEFAULT '[]'` |
| `label` | `label TEXT DEFAULT ''` |

Two schema details are direct evidence of shared *behavior*, not just shared shape:

1. **GIN indexes on both JSONB columns** (`idx_rms_justifications_antecedents` and `idx_rms_justifications_outlist`, `reasons/pg.py:78-86`). Propagation requires the reverse query "find every justification referencing node N" in *either* role. Indexing `outlist` separately only makes sense if PG, like the in-memory/SQLite engine, cascades on outlist-node changes too.
2. **`DEFAULT 'IN'` on `truth_value`** — newly inserted nodes are believed until retracted, matching `add_node` semantics in the test suite.

The docstring (lines 2–3) states the architectural difference: PG runs *each operation as a SQL transaction with no full-network load/save*, whereas the SQLite/in-memory path loads a `Network` object. Parity therefore means: both must reach the same IN/OUT fixpoint from the same operations, by completely different mechanisms.

## The parity-critical rules (pinned by `tests/test_outlist.py`)

These tests run against the in-memory `Network` + SQLite `Storage`; they are the de facto spec the PG backend must reproduce:

- **Absent = OUT.** `test_outlist_node_not_in_network`: an outlist reference to a nonexistent node is treated as OUT, so the justification stays valid. Edge case for PG: a row whose outlist mentions an ID with no `rms_nodes` row must not break propagation. (Note `reasons/import_agent.py:149` filters dangling outlist refs on import, so stored data is usually clean — but the engine rule still matters.)
- **Antecedent failure dominates.** `test_outlist_with_inlist_both_fail`: if an antecedent is OUT, the node is OUT regardless of the outlist. Validity requires *both* conditions.
- **Disjunction over justifications.** `test_alternative_justification_survives_outlist`: a node with two justifications stays IN while *any* one is valid; killing the outlist-gated one via `assert_node("y")` doesn't retract X while the `SL(A)` justification holds.
- **Bidirectional cascading.** `TestOutlistCascading`: `assert_node("y")` flips X OUT and propagates through chains (Z, which depends on X, also goes OUT); `retract("y")` restores them. Both engines also return/report the changed set (the in-memory API returns `changed`; PG has `rms_propagation_log` recording `action/target/value`).
- **Explain output contract.** `TestOutlistExplain`: a valid step exposes `steps[0]["outlist"] == ["y"]`; a defeated one exposes `violated_outlist`. `reasons/derive.py:364-371` renders the same data as `- Unless: ...` lines, and the legacy GATE format (`### GATE (outlist): id`, parsed at `derive.py:412-414`) shows this contract has survived a format migration.
- **Persistence round-trip.** `TestOutlistPersistence.test_round_trip`: outlist and `label` survive a SQLite save/load — PG's per-row `rms_justifications` table must trivially satisfy the same.

## Downstream features that lean on these semantics

- **Agent import gating** (`reasons/import_agent.py`): imported beliefs are wrapped as `Justification(type="SL", antecedents=[], outlist=[active_id])` (line 62), outlists get the inactive sentinel prepended (line 223), and the active node itself is gated on inactive (line 232). Line 535 summarizes the payoff: *"retracting active cascades everything OUT."* This is wholesale belief-set liveness implemented purely with outlist edges — it only works identically on PG if the semantics match.
- **Retrieval defaults** (`tests/test_hide_out.py`): `api.search`/`api.lookup`/`api.compact` hide OUT beliefs by default (`include_out=True` to reveal them, including the `OUT (retracted)` section). This is an additional parity surface: PG's retrieval methods must reproduce the same default filtering of OUT nodes.

## What the observations don't cover (gaps)

- Only the first ~150 of 3,738 lines of `reasons/pg.py` were read — schema, indexes, and the start of `init_db`. The actual `PgApi` propagation engine (assert/retract/re-derivation) was **not** observed, so PG-side behavioral parity is inferred from the schema and stated design, not verified from code.
- `reasons/network.py` and `reasons/storage.py` were not read; their semantics are inferred from the test suite.
- The literal-pattern searches (`\bSL\b`, `'IN'|'OUT'`, `parity`) all returned **zero matches despite SL and 'IN'/'OUT' clearly appearing in the observed files** — those searches evidently malfunctioned (bad scoping or escaping), so "no parity mentions" is not a reliable finding.
- No PG-specific tests were observed; nothing shows whether a suite runs the `test_outlist.py` scenarios against `PgApi`.
- The `CP` justification type appears only in the PG CHECK constraint; its semantics (and its relationship to `rms_nogoods`) are unobserved.

## Topics to Explore

- [file] `reasons/pg.py` — The remaining ~3,600 lines contain PgApi's assert/retract/propagation logic — the actual SQL-side implementation of IN/OUT + outlist cascades, which is the crux of parity
- [file] `reasons/network.py` — The in-memory reference engine that test_outlist.py pins down; the semantic baseline both storage backends must reproduce
- [file] `reasons/storage.py` — The SQLite backend: how justifications (antecedents/outlist/label) are serialized and round-tripped
- [file] `reasons/import_agent.py` — The sentinel-gating pattern (agent:active/inactive placed in outlists) is the heaviest real consumer of outlist semantics, plus dangling-reference filtering at line 149
- [general] `pg-parity-test-coverage` — Whether a test suite (e.g., tests/test_pg.py) replays the test_outlist.py scenarios against PgApi to enforce cross-backend behavioral parity

## Beliefs

- `sl-justification-requires-antecedents-in-and-outlist-out` — An SL justification is valid iff every antecedent node is IN and every outlist node is OUT; a node is IN iff at least one of its justifications is valid.
- `absent-outlist-node-is-out` — An outlist reference to a node not present in the network is treated as OUT, so the justification remains valid (tests/test_outlist.py: test_outlist_node_not_in_network).
- `asserting-outlist-node-causes-dependent-out` — Asserting a node that appears in another belief's outlist flips the dependent OUT (and retracting it restores IN), making outlist references full dependency edges for cascade propagation.
- `pg-schema-mirrors-shared-justification-model` — reasons/pg.py's rms_justifications table enforces type IN ('SL','CP') with antecedents/outlist JSONB columns, corresponding one-to-one with the Justification dataclass at reasons/__init__.py:21.
- `retrieval-default-excludes-out` — search/lookup/compact hide OUT beliefs unless include_out=True (tests/test_hide_out.py), a default-filtering behavior the PostgreSQL backend must match for parity.
