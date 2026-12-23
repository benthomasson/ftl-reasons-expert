---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: The expected JSON schema (`id`, `action`, `proposed_text`, `failure_mode`, `basis`, `evidence`, `comment`) and whether it is validated before storage.

# The Proposal JSON Schema and Whether It's Validated Before Storage

**Short answer:** There are *two* schemas here — the LLM-facing schema you listed, and a different storage-facing schema in SQLite. The LLM schema is validated *leniently* in `parse_update_proposals()`: invalid values are silently coerced and malformed items silently dropped; nothing is ever rejected with an error. The database adds hard `CHECK` constraints — but only on `action` and `status`. There is **no formal validator anywhere in the codebase**: the grep for `validat|required_fields|missing|KeyError` returned **zero matches**. And watch out for the trap: the LLM's `"update"` action is *not a legal database action* — it must be translated to `"supersede"` before insertion.

## 1. The LLM-facing schema (`reasons/propose_update.py`)

The schema is declared in two places:

**In the prompt** — `PROPOSE_UPDATE_PROMPT` (module level, ~line 30) gives the LLM a numbered field spec (`failure_mode` taxonomy at `:43`, `proposed_text` semantics at `:56`), behavioral rules at `:83-85`, and a canonical JSON example at `:63-72`:

```json
{
  "id": "belief-id",
  "action": "update",
  "proposed_text": "The corrected belief text.",
  "failure_mode": "smuggled-premise",
  "basis": "prior-knowledge",
  "evidence": "The original claim assumes X, but the source shows Y.",
  "comment": "Removes unstated assumption about X."
}
```

**As module constants** — `FAILURE_MODES` = {`smuggled-premise`, `unsupported-superlative`, `false-causal-link`, `domain-conflation`, `contradicted-by-source`, `stale`} and `BASES` = {`source-divergence`, `detected-contradiction`, `prior-knowledge`} (~lines 14-27). These are the only machine-checkable parts of the contract.

| Field | Expected | What the parser actually does |
|---|---|---|
| `id` | target belief ID | **Only required field.** Items that aren't dicts or lack `id` are silently dropped (`:183-184`) |
| `action` | `"update"` \| `"retract"` | Missing or unrecognized → coerced to `"update"` (`:185-187`) |
| `proposed_text` | corrected text; `null` for retract | Passed through verbatim via `item.get()` (`:196`) — no check |
| `failure_mode` | one of 6 `FAILURE_MODES` | Missing → `""`; not in taxonomy → blanked to `""` (`:187-189`) |
| `basis` | one of 3 `BASES` | Missing/invalid → `"prior-knowledge"` (`:190-192`) |
| `evidence` | explanation with URLs | Missing → `""` |
| `comment` | one-sentence summary | Missing → `""` |

Note the asymmetry: `failure_mode` degrades to *empty*, while `basis` degrades to the *default* `prior-knowledge`. Both are silent.

## 2. Parse-time validation: coercion, never rejection

`parse_update_proposals()` (~line 170) is the only place the LLM output is checked. Two properties worth internalizing:

1. **It never raises.** It probes every `[` in the response with `json.JSONDecoder.raw_decode`, so prose and markdown fences around the array don't break it (confirmed by `test_valid_json` at `tests/test_propose_update.py:140-162`, which wraps the array in prose + a ` ```json ` fence). Unparseable input degrades to an empty list (`test_malformed_json`, `test_propose_update.py:199`). A garbled LLM response yields *zero proposals*, not an error.
2. **Semantic rules are prompt-only.** "proposed_text must be meaningfully different from current text" (`:83`) and "for retract, set proposed_text to null" (`:84`) have no code enforcement anywhere in the parse path.

The output is rendered into review artifacts (`format_proposal_markdown` ~`:210`, `format_proposals_file` ~`:240`) — the LLM audit does **not** write to the database directly. Storage happens only when proposals are applied through the API/CLI.

## 3. The storage schema is a different shape (`reasons/storage.py:118-143`)

`PROPOSALS_SCHEMA` defines the `proposals` table, and the field mapping is not 1:1:

| LLM schema | DB column | Notes |
|---|---|---|
| `id` | `target_id` (`:123`) | The DB's `id` is a freshly minted proposal ID — see `api.py:6084`: `proposal_id, "retract", target_id, reason, failure_mode, ...` |
| `action` | `action` (`:121`) | **`CHECK (action IN ('retract','supersede','add','nogood'))`** — no `'update'`! |
| `proposed_text` | `proposed_text` (`:124`) | |
| — | `reason` (`:125`) | The LLM's `comment` has **no dedicated column** |
| `failure_mode` | `failure_mode` (`:126`) | **No CHECK constraint** |
| `basis` | `basis` (`:127`) | No CHECK; default `'prior-knowledge'` mirrors the parse fallback |
| `evidence` | `evidence` (`:128`) | Direct mapping |
| — | `new_id`, `proposer`, `status`, `snapshot_json`, `impact_json`, `tags_json`, resolution fields | `status` is CHECK-constrained to `pending/accepted/rejected/withdrawn/stale` |

## 4. The apply-time layer (`reasons/api.py`)

When a parsed proposal is applied, `api.py:5377-5423` does the translation and one real validation:

- `proposed_text = p.get("proposed_text")` (`:5377`), `failure_mode = p.get("failure_mode", "")` (`:5378`)
- An **update with no `proposed_text` is rejected** with recorded reason `"update action with no proposed_text"` (`:5423`)
- Valid updates become **supersede** proposals carrying `new_id` + `proposed_text` (branch at `:5401`, inserts at `:6163`/`:6240`); retracts insert directly (`:6079-6084`)
- Rows are read back and rebuilt into dicts at `:6407-6476` (`"proposed_text": row[4]`)

## 5. Gotchas

1. **`"update"` is unstorable.** Anything that inserted a raw `"update"` string would trip the CHECK at `storage.py:121` and raise `sqlite3.IntegrityError`. The translation in `api.py` is load-bearing.
2. **Taxonomy enforcement is path-dependent.** `failure_mode`/`basis` are only checked in the LLM parse path. The MCP tools accept arbitrary strings (`mcp_server.py:318`), and their docstring examples — `"outdated"`, `"incorrect"` (`:328`) — aren't even in `FAILURE_MODES`. The DB won't catch any of it.
3. **Possible case bug.** The parser emits lowercase `"update"`, but `format_proposal_markdown` (`:219`) and `format_proposals_file` (`:255`) both test `action == "UPDATE"` (uppercase). Either the unobserved `propose_updates` body uppercases actions first, or those formatters never fire for parsed proposals. Worth verifying.
4. **Silent data loss.** LLM items lacking `id` vanish without trace — no log, no error.

## What the observations don't show

- The body of `propose_updates()` (`propose_update.py` lines 200-332) — batching, LLM invocation, and where output lands.
- The actual function names and full bodies in `api.py` (5370-5430, 6030-6580) — how `proposal_id` is minted and what `snapshot_json`/`impact_json` contain.
- The fate of the LLM's `comment` field at persistence time — it has no DB column; it's either mapped to `reason` or only kept in review artifacts.
- `tests/test_propose_update.py` lines 200-460 — presumably covers malformed-input edge cases.

## Topics to Explore

- [function] `reasons/propose_update.py:propose_updates` — The unobserved orchestrator: batches beliefs (`PROPOSE_UPDATE_BATCH_SIZE = 10`), invokes the LLM, and decides whether actions get uppercased before the formatters see them.
- [file] `reasons/api.py` — Lines 5370-5430 hold the update→supersede translation and the no-proposed_text rejection; lines 6030-6580 hold proposal creation, `proposal_id` minting, and snapshot/impact serialization.
- [general] `update-to-supersede-mapping` — Why the LLM emits "update" while the proposals table only admits retract/supersede/add/nogood, and where `new_id` comes from.
- [general] `failure-mode-taxonomy-drift` — `mcp_server.py:328` documents examples outside `FAILURE_MODES`, and the DB column is unconstrained; trace who actually enforces the taxonomy end-to-end.
- [file] `tests/test_propose_update.py` — Lines 200-460 cover malformed-input handling and the markdown/JSON formats used for human review before anything touches SQLite.

## Beliefs

- `proposals-action-check-excludes-update` — The proposals table CHECK constraint admits only retract/supersede/add/nogood, so an LLM "update" must be translated to "supersede" (with a new_id) before insertion or SQLite rejects the write.
- `parse-update-proposals-blanks-invalid-failure-mode` — parse_update_proposals silently coerces any failure_mode outside FAILURE_MODES to the empty string rather than dropping or rejecting the proposal.
- `proposals-table-does-not-constrain-failure-mode` — failure_mode and basis have no CHECK constraint in the proposals table; the taxonomy is enforced only in the LLM parse path, so MCP/API callers can store arbitrary strings.
- `update-without-proposed-text-is-rejected-at-apply-time` — api.py refuses to apply an update proposal lacking proposed_text, recording the reason "update action with no proposed_text".
- `llm-proposal-id-maps-to-target-id` — The LLM schema's id field becomes target_id in the proposals table; the table's id is a freshly generated proposal_id.
