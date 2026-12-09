---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Search CLI/MCP tests by output field names and command names, since `drift` and `stale` searches returned zero matches.

## Why `drift` and `stale` searches miss the tests

Keyword search on the *concept* words fails because the tests assert on **specific output substrings and JSON field names**, not on the vocabulary used in docstrings.

- `drift` appears only in prose: `reasons/mcp_server.py:485-489` describes `accept_proposal` as re-validating "after drift re-validation… marked stale instead of applied." Nothing in the returned excerpts of `tests/test_cli.py`, `tests/test_mcp_server.py`, or `tests/test_ask_mcp.py` uses the word `drift`.
- `stale` appears scattered across source (`reasons/compact.py:100`, `reasons/export_markdown.py:103`, `reasons/import_beliefs.py:116-117`, `reasons/api.py:2752`, `reasons/mcp_server.py:269,280,290,454`) but in the *test excerpts* it only shows up once — as a **string value** inside a mock payload: `"failure_mode": "stale"` in `TestProposeUpdateTool.test_propose_update_stores_proposals`.
- The `drift|stale` repo search returned 374 matches, but the 30 shown are all under `reasons/` — the display is likely truncated before it reaches `tests/`. So "zero matches" is probably a search-scope/truncation artifact, not a true absence.

The fix is to stop searching by concept and instead search by the **assertion vocabulary** the tests actually use.

## Search dimension 1 — CLI command names

`tests/test_cli.py` dispatches through `run_cli(*args)` (helper at lines 15–23), so every command appears as a literal string. The commands covered in the first 400 of 1807 lines:

| Command literal | Test class / method |
|---|---|
| `"init"` | `TestInit` |
| `"add"` | `TestAdd` |
| `"add-justification"` | `TestAddJustification` |
| `"retract"` | `TestRetractAssert.test_retract*` |
| `"assert"` | `TestRetractAssert.test_assert*` |
| `"status"` | `TestStatus` |
| `"stats"` | `TestStats` |
| `"show"` | `TestShow` |
| `"explain"` | `TestExplain` |
| `"trace"` | `TestTrace` |
| `"trace-access-tags"` | `TestTraceAccessTags` |
| `"list"` | `TestList` |

**Not present in the 400-line excerpt** (worth grepping the remaining 1407 lines for): `"check-stale"`, `"propose-update"`, `"accept-proposal"`, `"list-proposals"`, `"propose-retract"`, `"propose-supersede"`, `"mark-duplicate"`, `"mark-superseded"`, `"defeat-justification"`, `"defeat-with-scope"`, `"migrate-defeaters"`. These are the surface for stale/drift behavior.

Similarly, `reasons/cli.py` includes command handlers like `cmd_add` (line 29), `cmd_retract` (line 130), `cmd_mark_duplicate` (line 163), `cmd_defeat_justification` (line 197), `cmd_defeat_with_scope` (line 232), `cmd_migrate_defeaters` (line 289) — the argparse registry that defines the literal command strings is beyond the 300-line cutoff, so enumerate it first.

## Search dimension 2 — MCP tool names

`tests/test_mcp_server.py` calls tools as Python attributes on the imported module (`mcp_server.<tool>(...)`), so grep for those attribute names. Covered in the first 400 of 641 lines:

`search`, `show`, `explain`, `list_beliefs`, `add`, `retract`, `assert_belief`, `what_if`, `add_justification`, `nogood`, `trace`, `compact`, `status`, `list_gated`, `export_markdown`, `topics`, `propose_nogood`, `accept_proposal`, `propose_retract`, `propose_update`, `list_proposals`, `show_proposal`.

Tools defined but not exercised in the excerpt (search the remaining ~241 lines): `propose_supersede` (`reasons/mcp_server.py:322`), `check_stale` (if it exists — see `api.check_stale` at `reasons/api.py:2752`), `reject_proposal`, `withdraw_proposal`.

## Search dimension 3 — output field names (what tests actually assert)

The pattern in each test file is different:

- **CLI tests** assert substrings against captured stdout/stderr. Grep for `assert "` and `in out` / `in err`. Key anchors observed:
  - `"Went OUT"` / `"Went IN"` (cascade output from `_print_cascade`, `reasons/cli.py:139-152`)
  - `"already OUT"` / `"already IN"`
  - `"Retract reason: ..."` (`test_show_retract_reason`) — this is how `stale_reason` metadata surfaces in `show`
  - `"Access denied"`, `"Tip"`, `"--any"`, `"[+] a"`, `"[-] b"`, `"ID:     a"`, `"Dependents: b"`, `"2 IN"`, `"Premises: 1"`, `"Derived: 1"`, `"No nodes"`
- **MCP tests** deserialize JSON and assert on dict keys. Grep for `result["` / `data["`. Key anchors observed:
  - `status` output: `nodes`, `in_count`, `total`
  - stats output: `total`, `in_count`, `premise_count`, `derived_count`, `nogood_count`, `blocked_count`, `blocker_count`
  - cascade: `changed`, `went_in`, `went_out`
  - proposals: `proposal_id`, `action`, `status`, `node_ids`, `tags`, `count`, `proposals`, `applied`, `stored`, `stored_count`, `llm_proposals`
  - node view: `text`, `truth_value`, `steps`, `premises`, `node_id`, `tokens`, `gated_count`, `topics`

## Mapping conceptual "drift/stale" to testable names

| Concept | Search these names | Code anchor |
|---|---|---|
| Drift re-validation | `accept_proposal` + assert on `applied` / `status == "stale"` / `error` | `reasons/mcp_server.py:485-489` |
| Stale proposal status | `list_proposals(proposal_status="stale")` | `reasons/mcp_server.py:454` |
| Stale-only review | `propose_update(..., stale_only=True)` | `reasons/mcp_server.py:269, 290` |
| Stale failure_mode (mock data) | `"failure_mode": "stale"` | `tests/test_mcp_server.py` → `test_propose_update_stores_proposals` |
| Stale reason surfaced in `show` | `"Retract reason:"` (CLI), `metadata["retract_reason"]` (MCP) | `reasons/compact.py:100`, `reasons/export_markdown.py:103` |
| Source-file staleness API | `check_stale`, `stale`, `checked`, `stale_count` | `reasons/api.py:2752, 2775` |

## What the observations don't cover

- **Truncated files**: only 400/1807 lines of `tests/test_cli.py` and 400/641 of `tests/test_mcp_server.py` were returned. Any `TestCheckStale` / `TestAcceptProposalDrift` class would appear in the missing tail. A targeted grep on the on-disk files is required to conclude "zero matches" definitively.
- **`reasons/cli.py` subcommand registry**: only the first 300 lines were returned; the argparse tree that defines `check-stale`, `accept-proposal`, etc. is further down.
- **`reasons/mcp_server.py`**: only 350 lines returned; tool definitions at lines 454 (`list_proposals` status filter) and 485–489 (`accept_proposal` drift handling) are outside the excerpt.
- **`drift|stale` repo search**: only 30 of 374 matches shown, all under `reasons/` — insufficient to prove tests contain zero `stale` tokens.

## Topics to Explore

- [file] `tests/test_cli.py` — Read lines 400–1807 to find whether `check-stale`, `propose-update`, `accept-proposal`, and `list-proposals` have any coverage.
- [file] `tests/test_mcp_server.py` — Read lines 400–641 for `propose_supersede`, `check_stale`, `reject_proposal`, and any drift-path `accept_proposal` test.
- [function] `reasons/mcp_server.py:accept_proposal` — The drift re-validation gate that produces `status="stale"` output; the exact assertion surface to search for.
- [function] `reasons/api.py:check_stale` — Source of the `stale` / `checked` / `stale_count` keys that CLI and MCP tests would assert on.
- [general] `cli-subcommand-registry` — Enumerate `reasons.cli` argparse subparsers to get the full command-name search list before grepping tests.

## Beliefs

- `drift-vocabulary-is-docstring-only` — `drift` appears in `reasons/mcp_server.py:485-489` docstrings but not in the visible excerpts of any test file.
- `stale-failure-mode-appears-as-a-value-not-an-identifier` — The only `stale` occurrence in the visible test excerpts is the mock payload string `"failure_mode": "stale"` in `TestProposeUpdateTool.test_propose_update_stores_proposals`, not a symbol or assertion target.
- `accept-proposal-implements-drift-revalidation` — `mcp_server.accept_proposal` (`reasons/mcp_server.py:485-489`) validates proposals against database drift and marks them `stale` instead of applying when drift is detected.
- `stale-only-enables-propose-update-filtering` — `mcp_server.propose_update(stale_only=True)` (`reasons/mcp_server.py:269, 290`) forwards the flag to `api.propose_update`, making it the MCP entry point for stale-scoped LLM review.
- `cli-tests-assert-by-stdout-substring` — `tests/test_cli.py` verifies behavior via `assert "..." in out` / `in err` substring checks (e.g., `"Went OUT"`, `"Access denied"`, `"Retract reason:"`), so CLI coverage searches must target those literal output strings.
- `mcp-tests-assert-by-json-field-name` — `tests/test_mcp_server.py` deserializes with `json.loads` and asserts on dict keys (`node_id`, `truth_value`, `changed`, `went_in`, `stored_count`, `applied`, `error`), so MCP coverage searches must target those field names.
- `check-stale-produces-stale-count` — `api.check_stale` (`reasons/api.py:2775`) returns keys `stale`, `checked`, `stale_count`, which are the names CLI/MCP tests for the feature would assert on rather than the word `drift`.
