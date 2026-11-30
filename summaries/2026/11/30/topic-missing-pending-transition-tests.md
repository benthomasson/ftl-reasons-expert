---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Determine whether the codebase needs new tests or whether the lifecycle exists under different terminology

## Answer: The lifecycle exists under different terminology — likely no new "lifecycle" tests needed, but verify state-transition coverage

### 1. There is no "lifecycle" terminology anywhere

The three `(?i)life[ -]?cycle` searches across Python (`search_lifecycle_in_python`), docs (`search_lifecycle_in_docs`), and tests (`search_lifecycle_in_tests`) returned **0 matches** each. So the concept is not named "lifecycle," "life-cycle," or "life cycle" in this repo.

### 2. But the state model exists under two other names

The repo uses a **Truth Maintenance System (TMS)** vocabulary. There are two parallel status models, both of which are conceptually the "lifecycle":

**A. Belief truth values** — `IN` / `OUT` / `STALE`
- `reasons/build_wiki.py:172` — "status (IN = currently held, OUT = retracted)"
- `reasons/derive.py:365` — `status = nodes[k].get("truth_value", "?")` — the display status is derived directly from `truth_value`
- `reasons/export_markdown.py:52-62` — maps `truth_value` to a status, then overrides `OUT` → `STALE` when `stale_reason` or `retract_reason` metadata is present; emitted at `:62`
- `reasons/import_agent.py:99` filters to `status == "IN"`; `:105` treats `STALE`/`OUT` as out-of-service
- `reasons/import_beliefs.py:81` parses the `status` field; `:271` filters `STALE`/`OUT`
- `reasons/pg.py:1168-1180` — `list_nodes(status=...)` filters at the SQL layer
- `reasons/ask.py:182, 392` — "status markers" stripped from belief context

**B. Proposal states** — `pending` / `accepted` / `rejected` / `withdrawn` / `stale`
- `reasons/mcp_server.py:454-460` — `proposal_status` filter documents these exact five values

There is also a top-level `status()` MCP tool at `reasons/mcp_server.py:544`, and `reasons/repair.py:385, 421-437` produces transition outcomes like `"error"`, `"triage_failed"`, `"linked"` — a repair/relinking lifecycle within a single run.

### 3. The `propose_update` module is the update/retract half of the belief lifecycle

`reasons/propose_update.py` declares the taxonomies that drive belief changes:
- `FAILURE_MODES` = `smuggled-premise`, `unsupported-superlative`, `false-causal-link`, `domain-conflation`, `contradicted-by-source`, `stale`
- `BASES` = `source-divergence`, `detected-contradiction`, `prior-knowledge`
- The prompt's decision space is `update` / `retract` / skip; `parse_update_proposals` validates `action` to `("update", "retract")`, validates `failure_mode` against `FAILURE_MODES`, and `basis` against `BASES`, defaulting to `"prior-knowledge"`.

So the "lifecycle" is expressed as: **belief goes IN → (proposal) → update → re-checked status** or **IN → (proposal) → retract → OUT**. Proposal itself moves `pending → accepted | rejected | withdrawn | stale` via `mcp_server.py:454-460`.

### 4. Existing test coverage (what the observation shows)

`tests/test_propose_update.py` imports `format_belief_for_update`, `format_proposal_markdown`, `format_proposals_file`, `parse_update_proposals`, `propose_updates`. The 200/460 lines shown cover:
- `TestFormatBeliefForUpdate` — premise with source, derived with justification, derived with outlist, stale node, missing node, no dependents, multiple justifications
- `TestParseUpdateProposals` — valid JSON, retract, multiple, empty array, malformed JSON

The shown tests do **not** cover `propose_updates` end-to-end or any accepted/rejected/withdrawn transition on proposals. Those are in the remaining 260 unobserved lines.

### 5. Recommendation

- **No "lifecycle" tests are needed under that name** — the term isn't used and adding it would duplicate existing coverage.
- **Do verify state-transition coverage**, which the observation cannot confirm:
  - Read `tests/test_propose_update.py` lines 200-460 — do they exercise `propose_updates` and `format_proposal_markdown` / `format_proposals_file`?
  - Read `reasons/pg.py` around `list_nodes` (`:1168`) and `:2479` for proposal storage; check if `pending → accepted | rejected | withdrawn` transitions have dedicated tests (likely in `tests/test_mcp_server.py` or `tests/test_pg*.py` — **not shown here**).
  - Read `reasons/mcp_server.py:454-544` for the actual transition functions (`list_proposals`, `status`, and any accept/reject/withdraw handlers) and match each to a test.
  - Check `reasons/repair.py:385-437` for the `error` / `triage_failed` / `linked` transitions — is there a test that asserts an error path becomes `triage_failed`?

**Verdict:** The lifecycle exists under "truth_value" / "status" / TMS + proposal-status terminology. New tests are only warranted if the unobserved transition edges (`IN→STALE`, `pending→withdrawn`, `error→triage_failed`, etc.) lack coverage. The observed evidence is insufficient to declare the test suite complete either way.

## Topics to Explore

- [file] `tests/test_propose_update.py` — Read lines 201-460; confirm whether `propose_updates`, `format_proposal_markdown`, and `format_proposals_file` are exercised end-to-end.
- [function] `reasons/mcp_server.py:status` — The `status()` MCP tool reveals how belief and proposal states are surfaced to callers; trace it to storage.
- [function] `reasons/pg.py:list_nodes` — Status filtering at the SQL layer; look for adjacent accept/reject/withdraw update methods and their tests.
- [general] `tms-outlist-semantics` — `.forge/proposed-entries.json` lists `topic-outlist-semantics.md` and `topic-doyle-1979-tms.md`; these are the source concepts for the IN/OUT/STALE model.
- [file] `.claude/skills/reasons/SKILL.md` — May document the belief/proposal state transitions in prose and reveal the intended contract.

## Beliefs

- `lifecycle-term-absent` — No Python, docs, or test file contains a "lifecycle"/"life-cycle"/"life cycle" string; equivalent state concepts are named `truth_value`, `status`, or TMS vocabulary.
- `belief-status-derives-from-truth-value` — Displayed belief status (IN/OUT/STALE) is computed from `node.truth_value` plus `stale_reason`/`retract_reason` metadata in `reasons/export_markdown.py:52-62`.
- `proposal-status-has-five-states` — The proposal-status filter accepts exactly `pending`, `accepted`, `rejected`, `withdrawn`, `stale` (`reasons/mcp_server.py:454-460`).
- `parse-update-proposals-validates-taxonomy` — `parse_update_proposals` sanitizes `action` to `("update","retract")`, `failure_mode` to `FAILURE_MODES`, and `basis` to `BASES`, defaulting invalid `basis` to `prior-knowledge`.
- `propose-update-emits-only-update-or-retract` — `reasons/propose_update.py` maps every LLM proposal to `update` or `retract`; there is no explicit lifecycle-transition enum in its output.
