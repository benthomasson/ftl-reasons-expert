---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Function: validate_proposals in reasons/derive.py

## `validate_proposals` — `reasons/derive.py`

### Purpose

Post-filters LLM-generated derivation proposals before they are written to database or added via the API. It is the guard between `parse_proposals` (untrusted LLM output) and `apply_proposals`/`write_proposals_file` (side-effecting operations). It rejects proposals that would either corrupt the belief network structurally (missing antecedents, duplicate IDs, degenerate derivations) or re-introduce a belief the network has already been told to retract (which would set up an oscillation loop).

The function exists because the LLM has no runtime view of node existence, ID collisions, or the OUT set — those must be checked against the live `nodes` dict.

### Contract

- **Preconditions**: `proposals` is a list of dicts whose shape is guaranteed by `parse_proposals` — keys `"antecedents"` (`list[str]`), `"unless"` (`list[str]`), and `"id"` (`str`). `nodes` is a mapping `node_id -> node_dict`, where each `node_dict` supports `.get("truth_value")` (used indirectly by `find_similar_out`).
- **Postconditions**: `valid` and `skipped` partition `proposals`. Every input proposal appears exactly once, in input order, in one of the two outputs. `valid` is a list of the original proposal dicts (same references, not copies). `skipped` is a list of `(proposal, reason_string)` tuples. Neither list mutates `proposals` or `nodes`.
- **Invariants**: The function is pure — no I/O, no DB access, no external calls beyond `find_similar_out` (also pure). Order of checks is fixed and observable through the reason strings.

### Parameters

- **`proposals : list[dict]`** — Output of `parse_proposals`. Only `"antecedents"`, `"unless"`, and `"id"` are read; `"text"`, `"label"`, `"kind"`, and `"mode"` are ignored. Empty list → returns `([], [])`. Duplicate IDs across proposals are **not** deduplicated here.
- **`nodes : dict[str, dict]`** — Full belief network (typically from `export_network`). Includes both IN and OUT nodes. Node IDs are matched **case-sensitively and exactly**; no normalization/trimming happens on behalf of the proposal's antecedents.

### Return Value

`(valid, skipped)` — a 2-tuple.
- `valid`: proposals that passed every check, ready to hand to `apply_proposals` or `write_proposals_file`.
- `skipped`: `(proposal, reason)` tuples where reason is one of:
  - `"missing nodes: [...]"` — union of missing antecedents and missing unless nodes, in a single list (caller cannot distinguish which is which).
  - `"already exists"` — proposal ID collides with a node in `nodes`.
  - `"derived beliefs require at least 2 antecedents"`.
  - `"similar to retracted belief: <id> (<pct>% overlap)"`.

Callers are expected to surface the skipped reasons (typically to stderr) but are not required to act on them.

### Algorithm

For each proposal `p` in order:

1. **Missing-node check.** Collect antecedents not in `nodes` into `missing`; collect unless-of nodes not in `nodes` into `missing_unless`. If either is non-empty, skip with the concatenated list. *This runs before the duplicate-ID check*, so a proposal that is both missing an antecedent and duplicates an existing node is reported as "missing nodes".
2. **Duplicate-ID check.** If `p["id"] in nodes`, skip. This catches exact-string collisions only (including against already-`OUT` nodes — that path is handled here before the similarity check).
3. **Antecedent count check.** `len(p["antecedents"]) < 2` → skip. This is applied to both `all` and `any` modes (mode is not inspected), and it does *not* dedupe repeated antecedent IDs — `["a", "a"]` passes with a length of 2.
4. **Retraction-similarity check.** `find_similar_out(p["id"], nodes)` performs Jaccard similarity on tokenized IDs (lowercased, split on `-` and `:`), returning all `OUT` nodes with overlap ≥ `0.5`, sorted descending. The first match (highest similarity) is reported in the reason string. This is designed to prevent the LLM from re-proposing a belief that was shocked/retracted earlier.
5. **Accepted** → `valid.append(p)`.

### Side Effects

None. The function is pure — it does not touch `nodes`, does not call the DB, and does not print. All I/O in the derive pipeline happens downstream (`apply_proposals`, `write_proposals_file`).

### Error Handling

No try/except — all errors propagate:
- `KeyError` if `p` lacks `"antecedents"`, `"unless"`, or `"id"`.
- `TypeError` if `p["antecedents"]` or `p["unless"]` is not iterable, or if `p["id"]` is not a `str` (the tokenizer inside `find_similar_out` calls `.lower().replace(...)`).
- `AttributeError` if a value in `nodes` is not a dict-like (via `.get("truth_value")`).

In practice the upstream `parse_proposals` guarantees these keys and types.

### Usage Patterns

Typical CLI flow:

```python
proposals = parse_proposals(llm_response)
valid, skipped = validate_proposals(proposals, nodes)
for p, reason in skipped:
    print(f"skipped {p['id']}: {reason}")
# then one of:
#   write_proposals_file(valid, "proposed-derivations.md")   # human review
#   apply_proposals(valid, db_path)                         # direct apply
```

Caller obligations:
- **Deduplicate across proposals itself** — this function does not detect two proposals sharing the same ID; both will be marked `valid` and the DB/`api.add_node` call will then reject or collapse one.
- **Pass the current network**, not a filtered subset. If `nodes` is a topic-filtered view (see `_filter_by_topic`), antecedents that exist in the full network but not the filtered slice will be reported as missing.
- **Trust `skipped` only as a diagnostic** — reason strings are user-facing, not stable machine-readable codes.

### Dependencies

- `find_similar_out` (same module) — the Jaccard-overlap check against OUT nodes.
- `_tokenize_id`, `_jaccard` (same module) — used transitively via `find_similar_out`.
- No standard-library or third-party imports are needed directly in this function.

### Assumptions Not Enforced by Types

- Proposal dicts come from `parse_proposals`; nothing enforces that.
- Node IDs are exact strings — no case-fold, whitespace, or Unicode normalization.
- Tokens are split on `-` and `:` only, so `foo_bar` and `foo-bar` are *different* tokens for similarity purposes.
- The 0.5 Jaccard threshold is a heuristic: two IDs sharing 2 of 3 tokens (e.g., `auth-flow-check` vs `auth-flow-guard`) are treated as "the same retracted idea".
- `mode` (`all` vs `any`) is invisible here — `any`-mode proposals still require 2 distinct-*listed* antecedents even though the semantics would allow a single support.
- The duplicate-ID check runs before the similarity check, so an exact-ID collision with a retracted node is reported as "already exists", not as "similar to retracted belief".

## Topics to Explore

- [function] `reasons/derive.py:find_similar_out` — The Jaccard-overlap heuristic that blocks re-proposing retracted beliefs; important for tuning the `0.5` threshold and `_tokenize_id` splitting rules.
- [function] `reasons/derive.py:parse_proposals` — The producer of this function's input; revealing what the "new" vs "old" formats yield and why some IDs come with backticks.
- [file] `tests/test_derive.py` — Existing coverage of `validate_proposals`'s rejection reasons, including whether duplicate-across-proposals behavior is tested.
- [function] `reasons/derive.py:apply_proposals` — The downstream consumer; shows how `valid` proposals are turned into `api.add_node` calls and what error surface it adds (e.g., real ID collisions).
- [general] `reasons-reason-maintenance-system` — Understanding the IN/OUT cascade semantics behind `find_similar_out` explains why retracted-belief collisions are treated specially.

## Beliefs

- `validate-proposals-requires-existing-antecedents` — Every antecedent and every unless-node in a proposal must already exist in `nodes`, or the proposal is skipped with "missing nodes".
- `validate-proposals-enforces-minimum-antecendent-count` — Proposals with fewer than 2 listed antecedents are rejected regardless of their `mode` (all vs any).
- `validate-proposals-prevents-duplicate-ids` — A proposal whose `id` is already a key in `nodes` is skipped as "already exists" before the antecedent-count check runs.
- `validate-proposals-blocks-retracted-belief-re-proposal` — Via `find_similar_out`, any proposed ID with ≥ 50% Jaccard token overlap against an OUT node is rejected to avoid oscillation loops.
- `validate-proposals-produces-skipped-tuples` — `skipped` items are `(proposal, reason_string)` pairs, so callers can surface original context alongside the rejection reason.
