---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Search for `j.type == "CP"`, assumption consistency checks, and calls that decide whether a `Justification` is valid.

# CP Justifications, Assumption Consistency, and Justification Validity

## The headline finding: there is no literal `type == "CP"` check

Both searches returned **zero matches**:

- `find_cp_checks` — pattern `j\.type == "CP"` → **0 matches**
- `find_cp_type_any_var` — pattern `type == "CP"` → **0 matches**

Yet the `Justification` class docstring at `reasons/__init__.py:13` explicitly documents CP as a justification kind:

```
- CP (Conditional Proof): node is IN iff assumptions are consistent
```

So the *concept* of CP exists in the documentation, but **no code in the observed files dispatches on the literal string `"CP"`**. By contrast, the same `type` field *is* used elsewhere — for example `reasons/review_justifications.py:192` does `j.get("type") == "SL"`. So the codebase does literal-string-dispatch on justification types; CP just isn't one of the strings being matched here.

This means one of three things, and the observations can't disambiguate:

1. The CP branch is **missing / dead code** (documented but not implemented).
2. CP is handled by a **generic path** that doesn't compare against `"CP"` literally (e.g., an enum, a flags field, or a default `else` branch in `_justification_valid`).
3. CP is stored **outside** `Justification.type` — perhaps as a separate field like `assumptions` on the node.

Case 2 is the most likely, and the function bodies we *don't* see would confirm it.

## `Justification` is defined exactly once

```
reasons/__init__.py:7   class Justification:
```

That's the singular definition in the repo per `find_justification_class`. All validity logic takes instances of this class (or their serialized dict form) — e.g., `_justification_valid(self, j: Justification)` at `reasons/network.py:976`.

## Where validity is actually decided

The `find_validity_functions` search surfaced **three** functions, plus `trace_assumptions` for assumption gathering. These split into two backends — the in-memory TMS and the Postgres TMS — which is the key architectural fact.

### In-memory backend

- **`reasons/network.py:976` — `_justification_valid(self, j: Justification) -> bool`**
  This takes the full `Justification` object, so it is the layer where `j.type` dispatch must happen. If CP is supported in-memory, this function is where it lives — but its body is **not in the observations**, so we cannot confirm whether it contains a `"CP"` branch.

### Postgres backend

- **`reasons/pg.py:3526` — `_justification_valid_cached(self, cur, antecedents, outlist)`**
  Note the signature: it receives `antescendants` and `outlist` **directly**, not a `Justification`. That means the caller has already extracted those fields — and, almost certainly, already dispatched on `j.type`. Whatever decides "this is a CP justification and we should consult its assumptions" happens **above** this function, not inside it.

- **`reasons/pg.py:3654` — `_validate_refs(self, cur, justifications)`**
  Takes a *list* of justifications and validates their references. This is likely a schema/reference integrity check (do the antecedent/outlist IDs exist?) rather than the semantic TMS validity check. It's worth noting it takes the whole list, so it's called at write/import time, not at truth-value propagation time.

### The dual-implementation invariant

`network.py` and `pg.py` each implement justification validity independently. Any CP handling must be added to **both** — a classic source of drift in a TMS. The `_cached` suffix on the pg variant tells you the PG implementation memoizes `(antecedents, outlist)` → bool, so a CP branch added there would need to be reflected in the cache key (e.g., include assumption set).

## Assumption consistency: who collects the assumptions?

The docstring says CP validity depends on "assumptions are consistent" — but the CP check itself isn't visible. What *is* visible is the assumption-tracing machinery:

- **`reasons/network.py:261` — `trace_assumptions(self, node_id)`** — walks the justification graph and returns the base premises a node rests on.
- **`reasons/api.py:1126` / `1145`** — public API wrapper that dispatches to `net.trace_assumptions(node_id)`.
- **`reasons/pg.py:2134` — `trace_assumptions(self, node_id, visible_to=None)`** — PG equivalent, delegating to `_trace_assumptions_recursive` (line 2140).

The assumptions are also used in the retraction logic:

- **`reasons/network.py:347–365`** — collects `assumptions_by_node`, unions them into `all_premises`, and sorts retraction candidates by "least entrenched first" (line 376: "*retract speculative assumptions first*").

So assumption consistency **exists as a mechanism** (`trace_assumptions`), but nothing in the observed files connects it to a `"CP"`-typed justification. If CP support exists, the wiring between `_justification_valid` and `trace_assumptions` is exactly what's missing from these observations.

## What the observations are missing (must-read next)

To answer definitively *"when is a CP Justification valid?"*, you need the bodies of:

1. `_justification_valid` in `reasons/network.py:976` — the in-memory branch on `j.type`.
2. The caller of `_justification_valid_cached` in `reasons/pg.py` — the layer that extracts `(antecedents, outlist)` and presumably inspects `j.type` first.
3. `Justification` itself in `reasons/__init__.py` — whether `assumptions` is a field on the class, and whether CP is represented by a `type` string, an enum, or a node-level attribute.

Also note the other two files returned (`reasons/verify.py`, `reasons/review_justifications.py`, `reasons/derive.py`) are **LLM-driven tooling**, not TMS validity logic — `verify.py` does CONFIRMED/STALE source-checking, `review_justifications.py` audits SL justifications for ALL/ANY mode, and `derive.py` proposes new derivations. None of them decide TMS `Justification` validity. Don't confuse them with the validity path.

---

## Topics to Explore

- [function] `reasons/network.py:_justification_valid` — Contains the actual `j.type` branch; the only place CP handling could live for the in-memory backend.
- [function] `reasons/network.py:trace_assumptions` — Builds the assumption set a CP validity check would have to consult.
- [file] `reasons/__init__.py` — Source of the `Justification` class and its docstring; check whether `assumptions` is a field and how `type` is represented.
- [file] `reasons/pg.py` — Second implementation of validity (`_justification_valid_cached`, line 3526) that must stay in sync with `network.py`.
- [general] `justification-type-dispatch` — How `j.type` values (SL, CP, others) are routed to the right validity branch, and whether any are handled implicitly by a default.

## Beliefs

- `no-literal-cp-type-check` — The string `type == "CP"` appears zero times across the searched files, so CP justifications are not matched by literal string comparison in the observed code.
- `justification-class-single-definition` — `Justification` is defined exactly once, at `reasons/__init__.py:7`.
- `cp-justification-implements-assumption-consistency` — Per `reasons/__init__.py:13`, a CP (Conditional Proof) justification makes a node IN iff its assumptions are consistent.
- `justification-validity-has-dual-implementations` — TMS validity is implemented independently in `network.py` (`_justification_valid`, line 976) and `pg.py` (`_justification_valid_cached`, line 3526).
- `pg-validity-cache-keys-on-antecedents-and-outlist` — `_justification_valid_cached` receives `(cur, antecedents, outlist)` rather than a `Justification`, so `j.type` dispatch must occur in its caller.
- `assumption-tracing-is-backend-duplicated` — `trace_assumptions` exists in both `network.py:261` and `pg.py:2134`, mirroring the dual validity implementations.
