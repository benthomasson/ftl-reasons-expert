---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Whether `derive.py` and `propose_update.py` should share one `Proposal` type or diverge; the answer determines whether this is one refactor or two.

# Verdict: diverge — this is two refactors, and the observations reveal a third `Proposal` concept that makes premature unification actively harmful

**Short answer:** `derive.py` and `propose_update.py` should *not* share one `Proposal` type. Their proposal dicts overlap on exactly one field (`id`), their validation invariants are inverted, their consumers differ, and the name `Proposal` is already overloaded by a third concept in `api.py`. This is two independent refactors — with a possible third lurking in `api.py`.

## First, a reframe: there is no `Proposal` type today

`locate_proposal_definitions` found **zero definitions** of a `Proposal` symbol anywhere in the codebase. Both modules pass around plain, untyped dicts. So the question isn't "split one type into two" — it's "introduce one shared type or two narrow ones." That matters for scoping: two narrow, module-local types are low-risk parallel work; one shared type creates a brand-new cross-module dependency where none currently exists (neither test file imports the other module: `tests/test_derive.py:7` pulls only from `reasons.derive` and `reasons.api`; `tests/test_propose_update.py:5` pulls only from `reasons.propose_update`).

Note also that CLAUDE.md documents `reasons/__init__.py` as home to the codebase's dataclasses (`Node`, `Justification`, `Nogood`) — the typed-structure convention exists; a `Proposal` type was simply never added.

## The two shapes share exactly one field

Inferred from the tests (we read the `reasons_lib/` shims — each a 3-line star-import — not the real implementations):

| | derive (`parse_proposals`) | update (`parse_update_proposals`) |
|---|---|---|
| Input format | Markdown (`### DERIVE id` / `### GATE id` headers + bullets) | JSON array embedded in prose |
| Discriminator | `kind` ∈ {derive, gate} | `action` ∈ {update, retract} |
| Payload | `text`, `antecedents`, `unless`, `label`, `mode` (all/any) | `proposed_text` (None for retract), `failure_mode`, `basis`, `evidence`, `comment` |
| Defaults | `unless` → `[]`, `mode` → `"all"` | invalid `action` → `"update"`, invalid `basis` → `"prior-knowledge"`, invalid `failure_mode` → `""` |
| Effect | **Adds a new node** with a justification | **Mutates/retracts an existing node** |
| Application | `apply_proposals` writes to the DB directly via the API (`test_apply_proposals`) | Human runs embedded CLI commands (`reasons update premise-a`, `reasons retract premise-a` — `TestFormatProposalMarkdown`) |
| File output | `write_proposals_file` → `proposed-derivations.md` (cli.py:3686), machine round-trippable (test_derive.py:555: "Proposals file can be parsed back by parse_proposals") | `format_proposals_file` → `# Proposed Updates`, a human review doc with cascade previews; never parsed back |

A shared type would be a union with mostly-optional fields — the classic god-type smell. And the normalization rules (the defaulting columns above) are domain-specific, so a shared type wouldn't even share a parser or normalizer.

## The invariants are inverted

`validate_proposals` in derive **rejects proposals whose id already exists** (`test_validate_proposals_already_exists`: "already exists" → skipped) and requires ≥2 existing antecedents. The update pipeline does the opposite: it targets **existing** nodes, rendering their current text (`format_belief_for_update` returns `""` for unknown ids). One type would have to encode both "id must be absent" and "id must be present" — a sign the concepts are genuinely different, not two views of one thing.

## "Proposal" is already taken — by a third concept

The usage grep reports 34 matches across eight files, yet zero definitions. The production-code matches (`reasons/api.py:5990` — "Proposals — propose changes to the hive without mutating truth values", `api.py:6414/6472/6649/6692` — `proposal_id` KeyErrors and pending-status checks, `cli.py:3753-3768` — show/accept/reject/withdraw subcommands, `cli.py:2214` — "marked STALE (not applied)", `mcp_server.py:264` — "Tier 3: Proposals") all refer to a **persisted proposal store with a lifecycle**, not to either LLM-output dict. `api.py:6472` indexes status as `existing[0]` — raw rows, not a dataclass.

Even the casing encodes the split: capital-P `Proposal` belongs to the api/cli/MCP lifecycle; lowercase `proposals` is the derive/propose_update function vocabulary. Introducing a type named `Proposal` would collide with the concept that already owns the word.

## So: one refactor or two?

**Two.** Refactor A: introduce a `DerivationProposal` type in `reasons/derive.py`, threading `parse_proposals` → `validate_proposals` → `apply_proposals` → `write_proposals_file`. Refactor B: introduce an `UpdateProposal` in `reasons/propose_update.py`, threading `parse_update_proposals` → `format_proposal_markdown` → `format_proposals_file` → `propose_updates`. They share no call sites, no imports, separate test files, and separate `reasons_lib/` shims — they can land in either order, in parallel.

What's genuinely shared is the *workflow pattern* (build prompt → invoke model → parse → normalize → present → apply), not the data. If you want to dedupe anything, dedupe the pipeline shape, not the payload type. And if unification ever makes sense, it's as an *envelope* (`{id, status, payload}`) in the `api.py` store — but that's a third, larger refactor contingent on code we haven't read.

## What the observations can't tell us

- We read the `reasons_lib/` shims, not the real `reasons/derive.py` / `reasons/propose_update.py` — dict shapes are inferred from tests, which may be incomplete (parse functions could emit extra keys).
- The `api.py` proposal store (lines ~5990–6700) is unread; its schema is the deciding evidence for any future envelope type.
- `reasons/review.py` exists as a shim but its purpose is unknown — if it's a third LLM pipeline emitting proposal-like dicts, the question becomes "one type or three."
- Tails of both test files are unread (test_derive.py lines 400–1100, test_propose_update.py lines 400–460) — an apply/accept path for updates may exist beyond what's visible.

## Topics to Explore

- [file] `reasons/api.py` — The proposal store at lines 5990–6700 is a third proposal concept with a pending/accept/reject/withdraw lifecycle; its schema determines whether an envelope type is ever worth unifying on
- [file] `reasons/derive.py` — The real implementation behind the `reasons_lib/derive.py` shim; confirms `parse_proposals`' full output keys and the `write_proposals_file` markdown format that round-trips
- [file] `reasons/propose_update.py` — The real implementation behind the shim; check whether an apply/accept path exists beyond `format_proposal_markdown`'s embedded CLI commands
- [file] `reasons/review.py` — An unread third module behind a shim; if it's another LLM pipeline producing proposal-like dicts, the type question becomes one-vs-three, not one-vs-two
- [general] `proposal-lifecycle-integration` — How CLI subcommands (cli.py:3753-3768) and MCP tools (test_mcp_server.py:464-585) consume the api.py proposal store, and whether derive or update outputs ever enter it

## Beliefs

- `no-proposal-type-exists` — No `Proposal` class or dataclass exists anywhere in the codebase; derive and update proposals are plain dicts, so the refactor is type introduction, not type splitting
- `derive-update-proposals-share-only-id` — The derive proposal dict (`kind`, `text`, `antecedents`, `unless`, `label`, `mode`) and the update proposal dict (`action`, `proposed_text`, `failure_mode`, `basis`, `evidence`, `comment`) overlap on exactly one key: `id`
- `derive-update-id-invariants-are-inverted` — Derive's `validate_proposals` rejects ids already present in the network, while the update pipeline targets existing nodes (rendering their current text; `format_belief_for_update` returns `""` for unknown ids)
- `update-proposals-are-human-applied` — `format_proposal_markdown` embeds `reasons update <id>` / `reasons retract <id>` commands for manual execution, whereas derive's `apply_proposals` mutates the database directly via the API
- `api-proposals-are-untyped-rows` — The api.py proposal store accesses status via raw row indexing (`existing[0]` at api.py:6472, 6651, 6694), so the third proposal concept is also untyped
