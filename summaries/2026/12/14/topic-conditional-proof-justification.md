---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Trace where CP truth values are evaluated and whether assumption consistency was intended but left unimplemented.

## Trace: CP truth-value evaluation

### 1. CP is documented as requiring assumption consistency

The intended semantics are stated explicitly in `reasons/__init__.py:13`:

> `- CP (Conditional Proof): node is IN iff assumptions are consistent`

The same file also defines CP as a valid justification type at `reasons/__init__.py:19`:

> `type: str  # "SL" or "CP"`

So CP is not just an accidental string. It is part of the justification model.

### 2. The observed truth-evaluation path treats CP like SL

The only observed executable CP branch in truth evaluation is `reasons/network.py:982`:

```python
if j.type in ("SL", "CP"):
```

That groups CP together with SL in the truth-propagation logic. In other words, a CP justification is evaluated through the normal support-list path, not through a separate “are these assumptions consistent?” path.

The observations do **not** show any branch such as:

```python
if j.type == "CP":
    if assumptions_are_consistent(...):
        ...
```

So within the observed code slice, CP truth values are evaluated as ordinary SL-style justifications.

### 3. Assumption tracing exists, but it is used for retraction/nogood logic, not CP evaluation

There is a real assumption-tracing API:

- `reasons/network.py:261` — `Network.trace_assumptions`
- `reasons/api.py:1126` — `trace_assumptions`
- `reasons/pg.py:2134` — PostgreSQL backend `trace_assumptions`
- `reasons/cli.py:847` — CLI exposure
- `reasons/mcp_server.py:245` — MCP exposure

`Network.trace_assumptions` is documented at `reasons/network.py:265` as returning the assumptions a conclusion rests on. However, its observed use is in retraction/nogood handling:

- `reasons/network.py:347-358` collects `assumptions_by_node`
- `reasons/network.py:364-365` checks whether a premise appears in a node’s assumptions
- `reasons/pg.py:3299-3307` mirrors the same pattern for PostgreSQL

That is not a consistency check for CP. It is a dependency/retraction trace used to find which speculative assumptions are responsible for a contradiction.

### 4. “Consistency” references are not CP consistency checks

The observed consistency references are either:

- the CP docstring at `reasons/__init__.py:13`
- unrelated validation comments, e.g. `reasons/network.py:47` says “Returns a list of error strings. Empty list means consistent”
- contradiction detection in `reasons/contradictions.py`

`reasons/contradictions.py` detects contradictions among currently held beliefs. It filters on `truth_value == "IN"` at `reasons/contradictions.py:141-147` and `206-212`. That is general belief contradiction detection, not CP assumption-consistency enforcement.

The derive module also does not appear to implement CP semantics. Its prompt at `reasons/derive.py` describes SL and outlist-gated conclusions, but not CP.

### Conclusion

The evidence indicates that **CP assumption consistency was intended but is not implemented in the observed code path**:

- CP is documented as “node is IN iff assumptions are consistent” at `reasons/__init__.py:13`.
- CP is accepted as a justification type at `reasons/__init__.py:19`.
- The observed truth-evaluation branch at `reasons/network.py:982` treats CP identically to SL.
- Assumption tracing exists at `reasons/network.py:261`, `reasons/api.py:1126`, and `reasons/pg.py:2134`, but is used for retraction/nogood analysis, not CP truth evaluation.
- No observed code checks assumptions for consistency before marking a CP-supported node IN.

A definitive confirmation would require reading the full function around `reasons/network.py:982` and all 181 CP references. The provided observations show only the first page of CP matches, but among those matches there is no CP consistency evaluator.

## Topics to Explore

- [function] `reasons/network.py:propagate` — Inspect the full truth-propagation function around `reasons/network.py:982` to confirm how CP and SL justifications are evaluated end-to-end.
- [function] `reasons/network.py:trace_assumptions` — Understand exactly what “assumptions” means here and whether it could be repurposed for CP consistency checking.
- [file] `reasons/__init__.py` — Inspect the `Justification` dataclass to see whether CP-specific assumption metadata is stored at all.
- [general] `cp-consistency-implementation` — Search all remaining CP references beyond the first 30 matches for any hidden CP-specific consistency check.
- [file] `reasons/pg.py` — Compare PostgreSQL truth propagation and `trace_assumptions` against the in-memory backend for CP handling parity.

## Beliefs

- `cp-requires-assumption-consistency` — `reasons/__init__.py:13` documents CP nodes as IN iff assumptions are consistent.
- `cp-is-a-justification-type` — `reasons/__init__.py:19` defines justification `type` as either `"SL"` or `"CP"`.
- `network-propagation-treats-cp-as-sl` — `reasons/network.py:982` evaluates CP justifications in the same branch as SL justifications.
- `trace-assumptions-enables-retraction` — `Network.trace_assumptions` feeds the assumption map used in retraction/nogood handling at `reasons/network.py:347-365`.
- `contradiction-detection-checks-only-in-nodes` — `detect_contradictions` in `reasons/contradictions.py` filters for nodes whose `truth_value` is `"IN"` at lines 141-147 and 206-212.
