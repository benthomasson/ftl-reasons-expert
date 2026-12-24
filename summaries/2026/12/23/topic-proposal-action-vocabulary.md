---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Trace where `retract` and `supersede` proposals are applied and how `new_id`, `status`, and `stale` behave.

# Tracing `retract` / `supersede` Proposal Application

## The core primitives: `Network.supersede` and `Network.retract`

Everything bottoms out in `reasons/network.py`. `supersede` (network.py:429) is fully visible in the observations; `retract` is not — only its call sites and the `retracted_at` field on the node dataclass (`reasons/__init__.py:49`).

`Network.supersede(old_id, new_id, transitive=False)` works via the **outlist mechanism**, not deletion:

- **`new_id` must already exist** — `KeyError` at network.py:447-448. Supersede *links*; it never creates the replacement node.
- It attaches a defeat justification to the old node: either appending `new_id` to an existing justification's outlist (network.py:468-469) or creating `Justification(type="SL", antecedents=[], outlist=[new_id])` (network.py:472). Per the docstring (network.py:432-433): while `new_id` is IN, `old_id` is OUT; **if `new_id` is later retracted, `old_id` automatically comes back IN**. Supersession is reversible defeat.
- It registers the reverse edge — `self.nodes[new_id].dependents.add(target_id)` (network.py:475) — so propagation reaches the old node when the new one changes.
- It writes bidirectional provenance metadata: `superseded_by` on the old node (network.py:477) and appends `old_id` to the new node's `supersedes` list (network.py:489-492).
- `transitive=True` (network.py:436, 456) walks `old_id`'s `supersedes` chain and adds `new_id` to each ancestor's outlist. This prevents **ancestor resurrection**: if C supersedes B, and B previously superseded A, then C going IN forces B OUT — and B being OUT would *satisfy* A's outlist condition, bringing A back. Adding C to A's outlist keeps A directly defeated.
- Returns `{"old_id", "new_id", "changed"}` (network.py:494); re-superseding the same pair logs "unchanged" (network.py:487), so it's idempotent.

`Network.retract`'s observable contract, from consumers: it flips a node OUT with cascade (derive.py:29, 37 — "When a base premise is retracted, all derived conclusions that depend on it cascade OUT"), and the CLI `retract --reason` flag writes `retract_reason` metadata (per the comment at export_markdown.py:102).

## Where proposals originate

There are **three distinct proposal surfaces**, and only some of them auto-apply:

1. **LLM audit proposals** (`reasons/propose_update.py`): `propose_updates()` batches IN beliefs (with justification chains, sources, dependents) to an LLM, which returns `action` ∈ {`update`, `retract`} plus `failure_mode` (six values, including `stale` — propose_update.py:21, 49) and `basis`. `parse_update_proposals()` sanitizes (bad actions coerced to `update`, unknown failure modes dropped). **These are never auto-applied**: `format_proposals_file()` renders a markdown review doc whose header says "Accept by running the suggested command," and each retract proposal ends with a literal command — `reasons retract {nid} --reason "{failure_mode}: {comment}"`. Application is a human at the CLI.
2. **MCP proposals table** (`reasons/mcp_server.py`): `propose_supersede(old_id, new_text, new_id="", ...)` (mcp_server.py:346) forwards to `api.propose_supersede` (mcp_server.py:369). A related tool (docstring at mcp_server.py:275) files results "as a pending proposal (retract or supersede) in the proposals table" and takes a `stale_only` flag (mcp_server.py:269, 280).
3. **Hypothetical what-if** (mcp_server.py:177-194): `what_if` accepts `action` ∈ {`retract`, `assert`, `supersede`} and calls `api.what_if_supersede(node_id, text, new_id=new_id or None, ...)` — a sandbox evaluation, not persistent application.

## Where proposals are applied

- **Accept flow with a staleness guard**: mcp_server.py:489 says proposals may be "marked stale instead of applied" — the accept/apply path refuses to apply a proposal whose target belief changed since proposal time, transitioning the proposal's status to `stale` instead. The implementing function lives in `api.py` (not observed).
- **Programmatic appliers**: `repair.py:457-458` consumes a supersede result (`sup["new_id"]`) and tags the replacement with `metadata["repair_action"] = "softened"`. `api.apply_contradiction_plan` (api.py:5715) and `api.apply_dedup_plan` (api.py:5957) are the likely bulk application points; their bodies weren't captured. Note that `derive.py:647 apply_proposals` is a *different* flow — it applies derivation proposals, not retract/supersede ones.
- **Direct application**: `import_agent.py:319-320` collects ids in `retract_after`, marks `metadata["_retracted"]` (line 311), then calls `network.retract(node_id)` directly, counting `claims_retracted` (line 330). The relay-node architecture (import_agent.py:5-10) exists specifically so per-belief retraction can't be defeated by an always-valid fallback justification.
- **Manual application**: the CLI commands printed in the propose_update markdown.

## How `new_id` behaves

- **Network layer**: must pre-exist (KeyError). It becomes: the outlist member of the old node's SL justification, the old node's `superseded_by` value, an entry in the new node's `supersedes` list and `dependents` set, and a key in the return dict.
- **MCP layer**: optional everywhere, auto-generated when empty — as `{old_id}-vN` for `propose_supersede` (mcp_server.py:359) and "auto-generated if empty" for `what_if` (mcp_server.py:186), forwarded as `new_id or None` (mcp_server.py:194, 369). ID generation lives entirely above the network.
- **Downstream consumers**: repair tags it (repair.py:458); build_wiki renders it as a link (build_wiki.py:182-187); compact.py:103-104 and export_markdown.py:108-109 display it, and import_beliefs.py:118-119, 253-254 round-trip it through markdown.

## How `status` behaves

Two different "status" concepts — don't conflate them:

- **Proposal status** (mcp_server.py:454): `pending` | `accepted` | `rejected` | `withdrawn` | `stale`. The `stale` transition is the apply-time guard above.
- **Node status**: `truth_value` IN/OUT drives everything — check_stale only audits IN nodes, `propose_updates` only reviews IN beliefs by default, compact.py groups OUT nodes under "## OUT (retracted)". But export also knows a literal **`STALE` node status** — export_markdown.py:104 checks `status in ("STALE", "OUT")`. *Where STALE gets set is not in the observations*: `check_stale()` returns result dicts (reasons: `content_changed`, `lines_moved`, `source_deleted`, `truncated_hash`) rather than visibly mutating status, so some caller must convert results into status or `stale_reason` metadata.

## How `stale` behaves — five distinct meanings

| Meaning | Where | Behavior |
|---|---|---|
| Source-staleness verdict | `check_stale.py:185` | Compares stored `source_hash` / `pinned_lines_hash` against current file; pinned-line nodes get fresh/moved/changed verdicts (`lines_moved` is reported but **not** stale) |
| `stale_reason` metadata | import_beliefs.py:91, 116-117, 251-252 | Round-trips through markdown ("- Stale reason: ...") |
| Proposal status | mcp_server.py:454, 489 | Target changed → marked stale, not applied |
| LLM failure mode | propose_update.py:21, 49 | "source material has changed, belief is outdated" |
| Filter flag | mcp_server.py:269-290 `stale_only` | Restricts an audit pass to already-flagged beliefs |

(Display layers read `retract_reason` first, falling back to `stale_reason` — compact.py:100, export_markdown.py:103. build_wiki's `remove_stale` is a sixth, unrelated use — stale wiki *pages*.)

## What's missing from the observations

The trace has holes you'd need to fill: the `Network.retract` body; `api.propose_supersede` and the accept/apply function behind mcp_server.py:489; the bodies of `apply_contradiction_plan` / `apply_dedup_plan`; the proposals table schema and transition rules; whatever converts `check_stale` results into STALE status or `stale_reason`; and the CLI `retract` command.

## Topics to Explore

- [function] `reasons/network.py:retract` — The core retract primitive wasn't observed; read it to see how `retract_reason`, `retracted_at`, and cascade propagation work, and how it differs from supersede's reversible outlist defeat.
- [file] `reasons/mcp_server.py` — Contains the full proposal lifecycle: propose/accept/apply/list tools, the proposals table, and the "marked stale instead of applied" guard around line 489.
- [function] `reasons/api.py:apply_dedup_plan` — The likely programmatic supersede applier at scale; repair.py:457 consumes a supersede result that plausibly originates here.
- [function] `reasons/check_stale.py:check_stale` — Full staleness verdict logic including pinned-line fresh/moved/changed handling; trace its callers to find who sets STALE status or `stale_reason`.
- [general] `proposal-status-lifecycle` — How pending proposals transition to accepted/rejected/withdrawn/stale, and what target-change detection triggers the stale guard at accept time.

## Beliefs

- `supersede-implements-reversible-defeat` — `Network.supersede` (network.py:429-475) defeats old_id by attaching an SL justification with empty antecedents and `outlist=[new_id]`, so if new_id is later retracted, old_id automatically returns to IN.
- `transitive-supersede-prevents-ancestor-resurrection` — With `transitive=True`, supersede adds new_id to the outlist of every node old_id supersedes (network.py:436, 456), preventing ancestors from returning IN when the intermediate superseder goes OUT.
- `network-supersede-requires-existing-new-id` — `Network.supersede` raises KeyError when new_id is not already a node (network.py:447-448); new_id auto-generation (`{old_id}-vN`) happens only in the MCP layer (mcp_server.py:359).
- `proposal-target-change-marks-stale` — A pending proposal whose target belief changed is marked with status "stale" rather than applied at accept time (mcp_server.py:454, 489).
- `propose-update-proposals-apply-manually` — `propose_update.py` emits proposals as a markdown review document with suggested CLI commands (`reasons update` / `reasons retract --reason`) and the module itself never applies them programmatically.
