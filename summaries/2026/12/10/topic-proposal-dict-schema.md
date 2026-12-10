---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: The untyped dict contract shared by parse/validate/apply/write; a candidate for a dataclass refactor to eliminate the assumptions listed above.

# The untyped dict contract shared by parse/validate/apply/write

## What the contract is

Four functions in the proposal pipelines share a single, implicit data shape — a plain `dict[str, Any]` — without any class declaring it:

- `parse_*` produces a list of raw proposal dicts from an LLM response
- `validate_*` filters/normalizes that list into what the module calls `valid`
- `apply_*` mutates the network from `valid`
- `write_*_file` renders `valid` to a human-readable file

In `reasons/derive.py` these are `parse_proposals` (line 377), `validate_proposals` (line 622), `apply_proposals` (line 647), and `write_proposals_file` (line 673). The clearest documented instance of the shape is the sibling pipeline in `reasons/propose_update.py:164` (`parse_update_proposals`), whose output is:

```python
{
    "id":             str,                     # required; must reference a node
    "action":         "update" | "retract",    # coerce-invalid → "update"
    "proposed_text":  str | None,              # None when action == "retract"
    "failure_mode":   str,                     # one of FAILURE_MODES or ""
    "basis":          str,                     # one of BASES
    "evidence":       str,
    "comment":        str,
}
```

`FAILURE_MODES` and `BASES` are module-level `set`s in `propose_update.py` (lines ~17–31); validation against them happens inside `parse_update_proposals`, not downstream.

## Where the assumptions bite

The same dict shape is re-read (and re-trusted) in three different consumer contexts:

`format_proposal_markdown` in `reasons/propose_update.py` (exercised by `tests/test_propose_update.py::TestFormatProposalMarkdown`) reads:

- `proposal["id"]` and `proposal["action"]` — **required**, will `KeyError` if absent
- `proposal.get("proposed_text")`, `.get("failure_mode", "unknown")`, `.get("basis", "unknown")`, `.get("evidence", "")`, `.get("comment", "")` — **optional with defaults**

`format_proposals_file` reads `proposal["id"]` again and looks up `cascades.get(nid)`. `parse_update_proposals` is the only function that actually guarantees all seven keys exist, because it fills them via `.get(key, default)`. If any caller bypasses parse (e.g. a `--from-file` path, a cached JSON), the invariant is not re-enforced.

The implicit assumptions across the four functions are:

1. **Key presence** — `id` and `action` are mandatory; the other five are logically mandatory but tolerated when absent.
2. **Value domains** — `action ∈ {"update","retract"}`, `failure_mode ∈ FAILURE_MODES ∪ {""}`, `basis ∈ BASES`. Only `parse_update_proposals` enforces these (tests `test_invalid_basis_defaults`, `test_invalid_failure_mode_defaults`, `test_invalid_action_defaults` at `tests/test_propose_update.py`).
3. **Mutual consistency** — `action == "retract"` implies `proposed_text is None`; `action == "update"` implies `proposed_text` is a non-empty, meaningfully-different string. Nothing statically enforces this; `format_proposal_markdown` just happens to skip the "proposed text" line when `action == "UPDATE"` and the value is falsy.
4. **Identity validity** — `id` must be a node in `nodes` for the render path. `format_belief_for_update` returns `""` when missing, but `format_proposal_markdown` does `nodes.get(nid, {})` and silently emits an empty "Current text:". Two functions holding two different assumptions about the same field.
5. **Shape stability across the boundary** — `validate_proposals(proposals, nodes)` in `derive.py` returns a new list called `valid`, which `apply_proposals` and `write_proposals_file` accept. Neither declares what `valid` contains. A field added in `parse_proposals` only reaches `apply` if `validate_proposals` happens to copy it through.

Note this isn't confined to proposals. `parse_beliefs` (`reasons/import_beliefs.py:68`) returns `list[dict]` with 14 keys, `parse_nogoods` (`:135`) returns `list[dict]` with 5 keys, and `import_agent.py` has a comment at ~line 97 spelling out yet another hand-maintained dict shape: `{id, text, is_out, source, source_hash, date, metadata, raw_justifications}`. These are all the same anti-pattern — a shape declared only by convention.

## Why it's a candidate for a dataclass refactor

The rest of the domain model is already typed with dataclasses — `reasons/__init__.py` imports `dataclass, field` (line 3) and declares `Node`, `Justification`, `Nogood` with `@dataclass` at lines 6, 26, and 52. Proposals are the outlier using raw dicts, so a dataclass refactor is style-consistent rather than novel.

Concretely, a `@dataclass` eliminates each assumption above:

- **Presence** → fields are declared once; missing arguments raise `TypeError` at construction, not `KeyError` at render.
- **Value domains** → annotate `action: Literal["update","retract"]` and normalize in `__post_init__` (matching what `parse_update_proposals` already does inline at ~line 175).
- **Consistency** → `__post_init__` can enforce "if `action == 'retract'`, `proposed_text` must be `None`" in one place; `format_proposal_markdown` stops needing conditional guards.
- **Identity** → `id` is a field the validate step can check against `nodes` by name instead of by dict key.
- **Shape stability across parse/validate/apply/write** → the four function signatures become `parse_proposals(...) -> list[Proposal]`, `validate_proposals(proposals: list[Proposal], nodes) -> list[Proposal]`, `apply_proposals(valid: list[Proposal], ...)`, `write_proposals_file(valid: list[Proposal], ...)`. Any field addition is visible at the type boundary; anything `validate_proposals` drops is a compile-time/editing-time error, not a silent runtime no-op.
- **Serialization boundary** — the LLM JSON boundary in `parse_update_proposals` (which does `json.JSONDecoder().raw_decode` at each `[`) becomes a single `Proposal.from_dict(item)` call, and the JSON/filesystem write side gets `Proposal.to_dict()`.

A minimal sketch:

```python
@dataclass
class Proposal:
    id: str
    action: Literal["update", "retract"] = "update"
    proposed_text: str | None = None
    failure_mode: str = ""
    basis: str = "prior-knowledge"
    evidence: str = ""
    comment: str = ""

    def __post_init__(self) -> None:
        if self.action not in ("update", "retract"):
            self.action = "update"
        if self.failure_mode not in FAILURE_MODES:
            self.failure_mode = ""
        if self.basis not in BASES:
            self.basis = "prior-knowledge"
        if self.action == "retract":
            self.proposed_text = None
```

Costs: `apply_proposals` accepts `db_path` and mutates through `api`, so it likely serializes to dict anyway at the boundary; tests in `tests/test_propose_update.py` construct plain-dict fixtures and would need `Proposal(**d)` at each call site. The gains are worth it because the failure modes above (silent key loss in `validate_proposals`, silent `.get(..., "unknown")` defaults in `format_proposal_markdown`) are exactly the kind of bug the dataclass prevents.

## What the observations don't cover

The **bodies** of the four `derive.py` functions (377/622/647/673) are not in the observations. Their exact output keys are inferred from the sibling pipeline in `propose_update.py` and from the `valid` parameter naming. Before making the refactor, read those four function bodies to confirm whether `derive.py`'s proposals use the same seven keys or a superset/subset (e.g. `target_node`, `derived_from`, `confidence`).

## Topics to Explore

- [file] `reasons/derive.py` — The four functions at 377/622/647/673 define the actual contract this explanation infers; read them before sketching `Proposal`.
- [function] `reasons/derive.py:validate_proposals` — Determines exactly what a "valid" proposal means (ID check vs noop filter vs dedupe), which dictates the dataclass invariants.
- [file] `reasons/__init__.py` — `Node`, `Justification`, `Nogood` show the project's existing dataclass conventions to mirror.
- [function] `reasons/propose_update.py:format_proposal_markdown` — The primary consumer of the dict shape; its `.get(k, default)` calls enumerate every key the `Proposal` dataclass must have.
- [general] `proposal-pipeline-unification` — Whether `derive.py` and `propose_update.py` should share one `Proposal` type or diverge; the answer determines whether this is one refactor or two.

## Beliefs

- `proposal-contract-is-dict-typed` — Proposal objects flow between `parse`, `validate`, `apply`, and `write` as plain `dict`s with string keys, not a declared class.
- `parse-update-proposals-normalizes-invalid-taxonomy-values` — `parse_update_proposals` coerces invalid `action` → `"update"`, invalid `failure_mode` → `""`, and invalid `basis` → `"prior-knowledge"`.
- `parse-update-proposals-skips-items-without-id` — Items lacking an `"id"` key are dropped by `parse_update_proposals` before reaching downstream consumers (test `test_skips_items_without_id`).
- `format-proposal-markdown-assumes-parse-shape` — `format_proposal_markdown` indexes `proposal["id"]` and `proposal["action"]` directly, so any producer bypassing `parse_update_proposals` risks a `KeyError`.
- `dataclasses-already-used-for-domain-model` — `Node`, `Justification`, and `Nogood` are `@dataclass` in `reasons/__init__.py`; proposals are the outlier using raw dicts.
- `derive-pipeline-separates-parse-from-validate` — `validate_proposals(proposals, nodes)` returns a list named `valid` that `apply_proposals` and `write_proposals_file` both consume, but no type bridge enforces that its shape matches either side.
