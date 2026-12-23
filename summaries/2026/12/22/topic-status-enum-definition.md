---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Decide whether to introduce shared enums for belief, proposal, and repair statuses.

# Should we introduce shared enums for belief, proposal, and repair statuses?

**Short answer: no — not shared, and not yet.** The evidence argues against a cross-domain enum today, and the observations are too thin on the proposal/repair side to justify even module-local ones without reading more code first. Here's the reasoning.

## What the evidence actually shows

### 1. There is no enum convention to build on

The grep for `import enum|Enum|Literal[` returned **zero matches** (`existing_enum_conventions.total_count: 0`). The codebase's de facto conventions are:

- **Dataclasses** for domain objects — `Node`, `Justification`, `Nogood` in `reasons/__init__.py` (per CLAUDE.md's structure listing)
- **Plain dicts** at the API boundary — `api.py` is described as "Functional Python API (returns dicts, for CLI + LangGraph)"

Introducing an enum wouldn't extend a convention; it would *create* one. That raises the bar for what the enum has to earn.

### 2. The status vocabulary this question presupposes doesn't exist where we looked — but the searches are suspect

Two searches came back empty:

- `status_field_usage_across_lib` (pattern `status`): **0 matches**
- `status_string_literal_vocabulary` (`active|defeated|hidden|out|pending|approved|rejected|applied|failed|gated|stale|needs_review` as quoted literals): **0 matches**

Treat these zeros with suspicion:

1. **They appear scoped to `reasons_lib/`, which is nearly empty.** Both `reasons_lib/propose_update.py` and `reasons_lib/repair.py` are 3-line files: line 1 is the shim docstring ("Backwards-compatibility shim — use ``from reasons.propose_update`` instead"), line 2 is `from reasons.propose_update import *`. Searching the shim layer for status strings is searching a mirror, not the code.
2. **The results contradict documented reality.** CLAUDE.md's Commands section (~line 61) lists `uv run reasons status`, and its Design Decisions section (~line 94) contains the literal text "No STALE status". If a grep for `status` found nothing while `reasons/cli.py` implements a `status` subcommand, the grep never covered `reasons/`.
3. **Case sensitivity.** The literal pattern includes lowercase `out`, but TMS truth values are conventionally `IN`/`OUT`. A case-sensitive regex misses `"OUT"` entirely.

### 3. For beliefs, this exact question was already asked and answered

CLAUDE.md's Design Decisions (~line 94 of 99):

> No STALE status — uses IN/OUT only; staleness triggers retraction

This is the strongest signal in the whole observation set. The project already faced "should beliefs carry more statuses?" and chose **two truth values (`IN`/`OUT`) with staleness handled as *behavior* (it triggers retraction), not as *state***. The adjacent bullet — "Retracted nodes stay in DB" — reinforces the minimalism: retraction is just `OUT` plus retention for restoration. A `BeliefStatus` enum would re-litigate a settled design decision with no new requirements.

### 4. We never saw the actual proposal or repair implementations

The observations labeled "proposal_status_implementation" and "repair_status_implementation" point at the shims, not the real code. The genuine modules are `reasons/propose_update.py` and `reasons/repair.py`, and of those we only got `reasons/propose_update.py`'s import block: `json`, `sys`, and `invoke_model` from `llm`.

That import list is actually informative: **proposal generation involves an LLM call**. If proposal statuses exist, they arrive as strings in model output and need validation at that boundary — which is an argument for a *local* `ProposalStatus` in `propose_update.py` (to normalize model output), not a shared cross-domain enum.

### 5. Doc drift suggests these features are new

CLAUDE.md's project structure (~lines 23–50) lists ten files under `reasons/` — `propose_update.py` and `repair.py` are not among them, and the test list has no `test_propose_update.py` or `test_repair.py`. Yet both modules demonstrably exist (the shims import from them). These features postdate the doc, which means their conventions are genuinely unset — the right moment to decide, and exactly when the evidence is thinnest.

## The decision

A shared enum pays off when (a) the same vocabulary spans multiple modules, (b) there's a single serialization boundary to guard, or (c) invalid states must be unrepresentable across domains. The observations support **none** of the three: belief state is binary by explicit design, the proposal/repair vocabularies are unobserved, and serialization is deliberately dict/SQLite-shaped (`api.py` returns dicts for CLI + LangGraph, so an enum would need `.value` unwrapping at every boundary).

Concretely:

1. **Belief:** keep `IN`/`OUT` as-is. The CLAUDE.md design decision stands; a two-value enum adds ceremony over what's likely already a boolean-ish field on `Node`.
2. **Proposal/repair:** read the real implementations first. If either uses ad-hoc status strings, define **module-local** enums with string values matching what's persisted, so SQLite rows and JSON exports stay readable and `api.py`'s dict contract is undisturbed.
3. **A shared enum spanning all three domains is the wrong shape even in principle** — belief truth (IN/OUT), proposal review (pending/approved-style), and repair outcome (applied/failed-style) are three different lifecycles. Forcing them into one type couples modules that share nothing. Promote anything to a shared module (e.g., `reasons/types.py` or alongside the dataclasses in `reasons/__init__.py`) only when two modules demonstrably need the same values.
4. **Update CLAUDE.md either way** — the structure section is already stale.

## What the observations can't tell us

- **The body of `reasons/propose_update.py`** — only its imports were collected; we don't know whether proposals carry statuses at all.
- **`reasons/repair.py`** — never read; only its shim proves it exists.
- **`reasons/storage.py`'s schema** — how IN/OUT and retraction are persisted (column names, value encoding). This is the contract any status enum must honor; the `belief_state_persistence_in_storage` search returning 0 matches almost certainly reflects search scope, not an absence of persisted state.
- **`reasons/__init__.py`** — how `Node` types its truth value today, which determines whether a belief enum is even needed.
- **Grep scope and case-sensitivity** — the 0-match results conflict with documented `status` usage, so the searches need re-running against `reasons/` case-insensitively before concluding "no statuses exist."

## Topics to Explore

- [file] `reasons/propose_update.py` — Only its imports (`json`, `sys`, `llm.invoke_model`) were observed; the body determines whether proposals carry status strings and where a local enum would attach.
- [file] `reasons/repair.py` — Never inspected; the reasons_lib shim proves it exists but says nothing about how repair outcomes are represented.
- [file] `reasons/storage.py` — The SQLite schema is the serialization contract any status enum must honor; see how IN/OUT truth values and retracted nodes are stored today.
- [file] `reasons/__init__.py` — Home of the `Node`/`Justification`/`Nogood` dataclasses; check how truth value is typed and whether shared types should live here.
- [general] `doc-drift` — CLAUDE.md's structure and test listings omit propose_update/repair; reconciling the doc with the actual tree dates these features and surfaces their (unset) conventions.

## Beliefs

- `codebase-has-no-enum-precedent` — Greps for `import enum`, `Enum`, and `Literal[` return zero matches across the project; no existing convention governs enum introduction.
- `node-has-binary-truth-value` — Every node's truth value is exactly IN or OUT; CLAUDE.md records an explicit design decision rejecting a STALE status.
- `staleness-causes-retraction` — Detected staleness triggers retraction cascades rather than being persisted as a distinct node state.
- `reasons-lib-contains-only-shims` — The `reasons_lib/` layer (e.g., `propose_update.py`, `repair.py`) consists of 3-line re-export shims; all implementation lives under `reasons/`.
- `propose-update-requires-llm` — `reasons/propose_update.py` imports `invoke_model` from `llm`, so proposal generation depends on a model call whose output arrives as strings.
