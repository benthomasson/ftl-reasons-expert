---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Locate where proposals are recorded vs discarded, and whether accept/reject/withdraw have distinct persisted states (searches for `withdraw|reject|accept` returned 0 hits in the excerpt).

## Where proposals are recorded vs. discarded

Your initial `withdraw|reject|accept` search was a **false negative** — those terms do exist in the codebase. The broader search `approved|rejected|withdrawn|accepted|declined|dismissed|discarded|pending` returned **148 matches**, including the exact status enum you were looking for:

- `reasons/mcp_server.py:454` — `proposal_status: Filter by status — "pending", "accepted", "rejected", "withdrawn", "stale", or empty for all`

So the direct answer is: **yes, accept/reject/withdraw are distinct persisted states**, and they live in a `proposals` table. But there are actually **two parallel proposal pipelines**, and only one of them persists state.

### Pipeline A — Persisted state machine (`mcp_server.py` → `api.py`)

Proposals are recorded in a `proposals` table with an explicit `status` column:

- **Recorded** — `reasons/api.py:6080` inserts with a literal `'pending'`:
  ```sql
  "VALUES (?, ?, ?, ?, ?, ?, ?, ?, 'pending', ?, ?, ?, ?, ?)"
  ```
  Wrapped by `create_pending_retract` (`api.py:~6045`, "Create a pending proposal to retract target_id"). The MCP wrappers `mcp_server.py:323` ("Computes cascade impact and stores a pending proposal for review") and `mcp_server.py:275` ("as a pending proposal (retract or supersede) in the proposals table") are the entry points. `api.py:5362` also notes: "Takes the dict returned by propose_update() and creates a pending…" — so at least some `propose_update` output *can* enter this table.

- **Discarded** — via a **status transition, not deletion**:
  - `reject` sets `rejected`: `mcp_server.py:507` — "Reject a pending proposal **without changing truth values**."
  - `withdraw` sets `withdrawn`: `mcp_server.py:525` — "Withdraw a pending proposal (typically by the original proposer)."
  - **Auto-stale supersede**: `api.py:6015-6016` `_stale_older_pending` — "Mark older pending proposals for the same (target, action) as stale." Called at `api.py:6073` when a new pending proposal for the same target is created. Old proposals aren't dropped; they become `stale`.

- **Accepted** — `mcp_server.py:485` — "Accept a pending proposal — applies the change **after drift re-validation**." This is the only status transition that mutates truth values / the network; per `mcp_server.py:427`, before acceptance the operation "does not modify the network."

### Pipeline B — Review artifact, not persisted (`derive.py`, `propose_update.py`)

`reasons/propose_update.py` is *pure*: it only parses (`parse_update_proposals`, ~line 200), renders markdown (`format_proposal_markdown` ~line 240, `format_proposals_file` ~line 310), and returns dicts (`propose_updates`). Nothing in the excerpt or in `tests/test_propose_update.py` touches a DB. Its "accept" path is *running a CLI command later* — `format_proposal_markdown` emits `` `reasons update {nid} "…"` `` or `` `reasons retract {nid} --reason "…"` ``.

Similarly, `derive.py`:
- `validate_proposals(proposals, nodes) -> (valid, skipped)` (line 622) — invalid ones are **skipped** (dropped from the persistence path).
- `apply_proposals(valid, db_path)` (line 647) — the only function that actually writes to the reasons DB, and only for `valid`.
- `write_proposals_file(valid, output_path)` (line 673) — writes a markdown review file. Line 681-682: *"Review each proposal below. Delete any you don't want, then run: `reasons accept proposed-derivations.md`"*.

In Pipeline B, **discarding = user deleting lines from the markdown file**, or `validate_proposals` classifying them as invalid. No state is persisted — the markdown file is disposable.

### Where the story is incomplete

- The **SQL bodies** of `accept_proposal`, `reject_proposal`, `withdraw_proposal` (`mcp_server.py:485/507/525`) are not shown — we see their signatures and docstrings, not the `UPDATE proposals SET status = ?` statements.
- The **`proposals` table schema** is inferred from the 14-column `INSERT` at `api.py:6080`, not read directly.
- Whether **`propose_update.py` output ever reaches Pipeline A** is ambiguous: `api.py:5362` suggests yes, but `propose_update.py` itself has no persistence call, and its tests only cover parsing/formatting. The bridge is likely a separate command that calls `api.*` wrapper — not shown.
- The **case-sensitive 0-hit search** is unexplained; the terms clearly exist at `mcp_server.py:485/507/525`. If your search tool restricts to specific files or normalizes case, that would explain the miss.

## Topics to Explore

- [file] `reasons/mcp_server.py` — Holds `accept_proposal` / `reject_proposal` / `withdraw_proposal` / `list_proposals`; the docstrings at 449-525 reveal the full status enum and semantics.
- [function] `reasons/api.py:_stale_older_pending` — The only shown state transition besides insert; explains how superseded proposals are discarded without deletion.
- [function] `reasons/api.py:create_pending_retract` — The insert path that sets `status='pending'`; entry point for Pipeline A recording.
- [general] `proposal-lifecycle` — Trace `pending → accepted | rejected | withdrawn | stale` end-to-end and confirm which transitions touch truth values (only `accepted`, per `mcp_server.py:485`).
- [general] `propose-update-to-pending-bridge` — Find the caller of `api.py:5362` ("Takes the dict returned by propose_update() and creates a pending…") to confirm whether `propose_update.py` output does in fact enter the proposals table.

## Beliefs

- `proposals-status-enum-is-pending-accepted-rejected-withdrawn-stale` — The `proposals` table uses these five statuses, enumerated in `mcp_server.py:454`.
- `proposals-inserted-with-pending-status` — Every proposal insert uses a literal `'pending'` for the status column (`api.py:6080`), and `create_pending_retract` is the create path.
- `older-pending-proposals-auto-stale` — `_stale_older_pending` (`api.py:6015-6016`) marks prior pending proposals for the same `(target, action)` as `stale`; they are transitioned, not deleted.
- `accept-proposal-is-the-only-truth-mutating-transition` — Reject leaves truth values unchanged (`mcp_server.py:507`) and withdraw is a proposer-initiated withdrawal (`mcp_server.py:525`); only accept applies the change (`mcp_server.py:485`, "after drift re-validation").
- `propose-update-module-does-not-persist` — `reasons/propose_update.py` only parses, formats to markdown, and returns dicts; `tests/test_propose_update.py` covers only these, so no DB write occurs in this module.
