---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Design a shared helper that expands `SL` into per-antecedent justification specs for both SQLite and PostgreSQL.

## What exists today

Two parallel parse paths produce the same logical artifact — a list of "justification specs" — and two parallel persistence paths consume them.

### The data model

`Justification` in `reasons/__init__.py` is the canonical shape (lines 19–20):

- `type: str` — either `"SL"` or `"CP"`
- `antecedents: list[str]` — the inlist (must all be IN for `SL`)
- plus (from the same dataclass) `outlist`, `label`

`SL` semantics are documented at `reasons/__init__.py:11`: a node is IN iff **ALL** antecedents are IN. `reasons/network.py:979` restates the same rule for propagation: all `antecedents` IN and all `outlist` OUT.

### Persistence: two schemas, same logical row

- **SQLite**: `justifications` table in `reasons/storage.py` stores `antecedents_json`, `outlist_json`, `label`, `content_hash`. `Storage.save` (see the save loop iterating `node.justifications`) JSON-encodes `j.antecedents` and `j.outlist` per row.
- **PostgreSQL**: `rms_justifications` in `reasons/pg.py` stores `antecedents JSONB`, `outlist JSONB`, `label`, with `CHECK (type IN ('SL','CP'))` and GIN indexes on `antecedents`/`outlist` (`INDEXES` block). `_add_node_raw` inserts specs via `j["type"]`, `j.get("antecedents", [])`, `j.get("label", "")` — i.e. **dicts, not `Justification` objects**.

That last point matters for the design: PG already consumes dict specs; SQLite consumes `Justification` dataclasses but `Storage.save` immediately turns them into JSON. A helper that returns **plain dicts** is a zero-impedance match for PG and requires only a thin `Justification(**spec)` wrapper for SQLite.

### SQLite/API parse path

The `any_mode` expansion already exists inline in `reasons/api.py`. Lines 300–326:

- `sl: Comma-separated antecedent IDs for SL justification` (line 300)
- `any_mode: If True, expand SL into one justification per antecedent (OR)` (line 306)
- `justifications.append(Justification(type="SL", antecedents=[a], outlist=outlist, label=label))` (line 326)

So the "ANY" semantics are implemented by **one SL row per antecedent**, all sharing the same `outlist`. `add_justification` is separately defined at `reasons/api.py:406`.

### PostgreSQL parse path

`reasons/pg.py` has a private `_parse_justifications(sl, cp, unless, label)` that returns the dict-spec list. It is called from:

- `add_node` (`reasons/pg.py`, ~line 230 in the shown window), immediately before the namespace-rewrite block
- `add_justification` (~line 285), same namespace-rewrite pattern

`PgApi.add_justification`'s signature is `(node_id, sl="", cp="", unless="", label="", namespace=None)` — **there is no `any_mode`**. So PG currently cannot express the OR form that SQLite's `api.py` can. That is the concrete gap the shared helper should close.

`add_node` also does two things `_parse_justifications` can't own cleanly: it appends `{namespace}:active` to each spec's antecedents if missing, and synthesizes an `SL` premise on `[active]` when no justifications were provided. Those are `PgApi.add_node` concerns, not helper concerns.

## The shared helper design

### Location

A small module, e.g. `reasons/justification_spec.py` (or a top-level function in `reasons/__init__.py` if kept tiny). It must be importable by both `reasons/api.py` and `reasons/pg.py` **without** dragging either into the other's dependency graph. It must not import `Storage`, `PgApi`, `Network`, or `Justification` — pure functions only.

### Signature and contract

```python
def expand_justification_specs(
    sl: str = "",
    cp: str = "",
    unless: str = "",
    label: str = "",
    any_mode: bool = False,
) -> list[dict]:
    """Return justification spec dicts: {type, antecedents, outlist, label}."""
```

Rules:

1. `sl`, `cp`, `unless` are comma-separated strings. Split, strip, drop empties.
2. `unless` is the shared `outlist` for every SL spec produced (matches `Justification.outlist` semantics).
3. `any_mode=False` (default): `sl` produces **one** spec `{"type":"SL", "antecedents":[all sl ids], "outlist":unless_ids, "label":label}`.
4. `any_mode=True`: `sl` produces **N** specs, one per antecedent — reproducing the append at `reasons/api.py:326` exactly.
5. `cp` produces one `{"type":"CP", "antecedents":[], "outlist":cp_ids, "label":label}`.
6. Nothing specified → `[]` (the caller raises `"No justification specified"`, as `reasons/pg.py:309` does today).
7. Order: SL specs first, then CP; within SL, preserve input order.

Optionally, a second helper for the namespace rewrite duplicated at two PG sites:

```python
def apply_namespace(specs, namespace: str) -> list[dict]:
    """Prefix unprefixed antecedent/outlist ids with `namespace:`."""
```

`PgApi.add_node`'s extra step (append `active_id`, synthesize premise) stays in `add_node` — it is a PG-only bootstrap rule and does not affect SQLite's premise creation (compare `reasons/import_agent.py:62` and `reasons/network.py:472`, which build `Justification(type="SL", antecedents=[], outlist=[...])` directly for challenges).

### Wiring SQLite

In `reasons/api.py` (both the parse region ending at line 326 and `add_justification` at line 406):

```python
from .justification_spec import expand_justification_specs
specs = expand_justification_specs(sl, cp, unless, label, any_mode)
justifications = [Justification(**s) for s in specs]
```

The `Justification` object then flows into `Network` and is serialized by `Storage.save` exactly as today. No storage change, no schema change.

### Wiring PostgreSQL

Replace the body of `PgApi._parse_justifications` with a one-line delegate to the shared helper, keeping the private name so existing call sites don't churn:

```python
def _parse_justifications(self, sl="", cp="", unless="", label="", any_mode=False):
    return expand_justification_specs(sl, cp, unless, label, any_mode)
```

Then thread `any_mode` through `add_node` and `add_justification`, and let `apply_namespace` replace the two identical rewrite loops. `_add_node_raw` continues to `json.dumps` each spec into `rms_justifications` — untouched.

### Wiring MCP

`reasons/mcp_server.py:204` exposes `add_justification(node_id, sl="", unless="", label="")` — no `cp`, no `any_mode`. Once the helper exists, extend the MCP signature and pass through; otherwise MCP stays behind both backends. The docstring at `reasons/mcp_server.py:134` ("empty = premise") should be updated to mention `any_mode` (OR semantics), mirroring `reasons/api.py:306`.

### Why this shape

- **Dicts, not `Justification`**: PG inserts dicts directly (`_add_node_raw`, `reasons/pg.py`), and SQLite coercions are trivial. Forcing `Justification` into the helper would create a `pg.py → __init__.py` dependency that is conceptually fine but pulls SQLite-flavored types into a SQL-transaction backend.
- **No SQL in helper**: SQLite uses `INSERT ... VALUES` in a `save()` bulk rewrite; PG uses parameterized `INSERT` with `json.dumps`. The helper only shapes the spec; persistence stays dialect-specific.
- **`any_mode` at the helper, not at each backend**: this is exactly what collapses the duplicate. Today `reasons/api.py:326` and any future `_parse_justifications` flag both need the same `[a]` per antecedent loop.

### Edge cases to keep in the pures

- Premise creation is caller-owned (PG `add_node` synthesizes `SL:[active]`; SQLite callers explicitly pass `antecedents=[]` via `import_agent.py:62` / `network.py:472`).
- `add_justification` (both backends) must raise on empty input — `reasons/pg.py:309` already does this; the helper returns `[]`, callers decide whether that's an error.
- `label` is copied verbatim onto every produced spec, matching line 326.

## What the observations do not cover

Two bodies are not in the windows, so the exact semantics above are inferred from adjacent evidence:

- `reasons/pg.py:_parse_justifications` — we see call sites and the post-parse namespace block, not the implementation. If it treats `unless` as CP-outlist only, the inferred "`unless` is shared outlist" rule needs adjustment.
- `reasons/api.py` around lines 320–340 — we see the `append` at 326 but not the full function body (nor whether `add_justification` at line 406 already delegates to a shared parser).

Verifying those two bodies is the first step before extracting the helper.

## Topics to Explore

- [file] `reasons/api.py` — Contains the `any_mode` expansion at line 326 and `add_justification` at line 406; the SQLite side of the refactor.
- [function] `reasons/pg.py:PgApi._parse_justifications` — The PG side of the refactor; body not in the observations, so confirm `unless`/`cp` semantics before delegating.
- [function] `reasons/storage.py:Storage.save` — Shows how `Justification` becomes `antecedents_json`/`outlist_json`, confirming dict-shaped specs are safe for SQLite.
- [function] `tests/test_pg_dispatch.py:TestPgDispatch` — Pattern for asserting that helper output flows through `PgApi` when patched with a `MagicMock`.
- [general] `justification-spec-contract` — Decide whether the helper returns `dict` or `Justification`, and whether `any_mode` is a backend kwarg or a spec-expansion kwarg; this choice dictates both wirings.

## Beliefs

- `sl-requires-all-antecedents` — An `SL` justification makes a node IN iff every antecedent in `inlist` is IN (`reasons/__init__.py:11`, `reasons/network.py:979`).
- `api-any-mode-produces-one-sl-per-antecedent` — With `any_mode=True`, `reasons/api.py:326` appends one `Justification(type="SL", antecedents=[a], ...)` per antecedent, all sharing the same `outlist` and `label`.
- `pg-add-justification-lacks-any-mode` — `PgApi.add_justification` (`reasons/pg.py`) has no `any_mode` parameter, so the OR expansion is currently SQLite-only.
- `pg-justification-row-is-jsonb` — `rms_justifications.antecedents` and `.outlist` are JSONB columns with GIN indexes; `_add_node_raw` inserts them via `json.dumps`.
- `sqlite-storage-serializes-justifications-to-json` — `Storage.save` in `reasons/storage.py` writes each `Justification` as a row in `justifications` with `antecedents_json`/`outlist_json`/`label`/`content_hash`.
