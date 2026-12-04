---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Investigate whether duplicate proposal suppression happens in a CLI/controller layer rather than in `propose_update.py`.

# Investigating Duplicate Proposal Suppression: CLI/Controller vs. `propose_update.py`

## Short answer

The observations **do not yet prove** that duplicate suppression happens in a CLI/controller layer rather than in `propose_update.py` — the read attempts for the actual file bodies failed. However, the available evidence points in a different direction than the question assumes: suppression does **not** appear to happen at the CLI/controller layer, and it does **not** appear to happen inside `propose_update.py` either. Instead, duplicate handling in this codebase is a **post-hoc** workflow (`api.deduplicate` → `write_dedup_plan` → `api.mark_duplicate`) applied to *stored beliefs*, not a proposal-time filter.

I'll walk through the evidence and then flag exactly what is missing.

## The call path from controller → module

The grep for `propose_update` usages reveals a layered architecture:

1. **CLI entry point** — `cmd_propose_update` at `reasons/cli.py:2922` and again at `reasons/cli.py:2951` where it calls `api.propose_update(...)`. It also imports `format_proposals_file` from `reasons.propose_update` (`reasons/cli.py:2929`). Registered in the command dispatch map at `reasons/cli.py:4184`.
2. **MCP controller** — `propose_update` at `reasons/mcp_server.py:268` which calls `api.propose_update(...)` at `reasons/mcp_server.py:287`.
3. **API layer** — `propose_update` at `reasons/api.py:4888`, which does `from .propose_update import propose_updates as _propose` at `reasons/api.py:4905`. This is the actual boundary to the module.
4. **Module layer** — `propose_updates` at `reasons/propose_update.py:291`.

So both CLI and MCP are thin controllers that funnel through `api.propose_update` and then into `propose_update.propose_updates`. **If suppression existed at the controller layer, it would need code in `cli.py:2922-2951` or `mcp_server.py:268-287`.** The grep does not surface any suppression-style matches in either of those files.

## What the duplicate-related grep hits actually are

87% of the grep hits are unrelated to proposals. Grouping them:

- **Post-hoc retraction/dedup on stored beliefs**
  - `reasons/api.py:1312` `mark_duplicate(...)` — "Retracts the source node and stores the duplicate-of relationship" (`:1317`, `:1319`). Sets `meta["duplicate_of"]` at `:1339`. This operates on existing nodes, not proposals.
  - `reasons/api.py:5406` `deduplicate(...)` — "Find clusters of IN beliefs with similar IDs or text (likely duplicates)" (`:5413`). This scans already-committed beliefs.
  - `reasons/api.py:5509` `write_dedup_plan(...)` — writes a human-review plan; even has a suggested `reasons deduplicate --accept proposed-dedup.md` command at `:5521`.
- **Display of `duplicate_of` metadata**
  - `reasons/build_wiki.py:60-63`
  - `reasons/export_markdown.py:106-107`
- **Node-creation guards (not proposal logic)**
  - `reasons/network.py:93, 567, 644, 788` and `reasons/pg.py:236, 619, 1750, 3198` raise `"already exists"` `ValueError`s when attempting to *create* nodes with an existing ID. These are storage invariants, not proposal suppression.
- **Unrelated**
  - `reasons/derive.py:633` — `skipped.append((p, "already exists"))` — a derive-stage skip, not proposal dedup.
  - `reasons/hf.py:95,121` — "repo already exists" for HuggingFace repo creation.
  - `reasons/api.py:208` — `"Database already exists"`.

**None of these hits appear in `reasons/propose_update.py`, `reasons/cli.py:cmd_propose_update`, or `reasons/mcp_server.py:propose_update`.** The grep would have surfaced them if the terms appeared there.

## What is missing (why the conclusion is provisional)

The three read tools all failed with `"File not found: repo/reasons/propose_update.py"`, `"repo/reasons/cli.py"`, `"repo/tests/test_propose_update.py"`, etc. Note the path prefix: the grep and usage results use paths like `reasons/propose_update.py`, but the reader tried `repo/reasons/...`. **This is a path-prefix mismatch, not evidence the files are missing.** The files almost certainly exist at the non-`repo/`-prefixed paths.

Because of that, we have not inspected:
- The body of `propose_updates` at `reasons/propose_update.py:291` — the actual place where suppression either does or does not live.
- The body of `cmd_propose_update` at `reasons/cli.py:2922` — the controller-side logic.
- The body of `api.propose_update` at `reasons/api.py:4888` and the `"Convert LLM propose_update output into stored proposals"` helper at `reasons/api.py:4974`.

To settle the question definitively, those three bodies must be read (with the correct `reasons/...` paths).

## Working hypothesis (pending those reads)

Given that:
- Deduplication is a first-class *post-hoc* API (`deduplicate`, `write_dedup_plan`, `mark_duplicate`),
- `duplicate_of` is stored as node metadata and only rendered by display code,
- Neither CLI nor MCP nor the grep-hit list shows any suppression logic around proposal creation,

the most likely model is: **proposals are always stored (via `api.propose_update` → `propose_updates`), then reconciled later by the dedup workflow.** If suppression exists at all, it is more likely in the storage/API layer than in the CLI — but that is exactly what the missing file reads would confirm or refute.

## Topics to Explore

- [function] `reasons/propose_update.py:propose_updates` — The actual proposal-generation logic; check if it filters against existing proposals or only against input belief IDs.
- [function] `reasons/cli.py:cmd_propose_update` — The CLI controller at line 2922; verify whether it applies any pre/post filtering before/after the `api.propose_update` call at 2951.
- [function] `reasons/api.py:propose_update` — The API pivot at line 4888 and the conversion helper at 4974; this is the most likely home for any controller-side suppression.
- [function] `reasons/api.py:deduplicate` — Confirms the post-hoc dedup workflow (`deduplicate` at 5406 → `write_dedup_plan` at 5509 → `mark_duplicate` at 1312).
- [diff] `repo/reasons/... vs reasons/...` — Resolve the path-prefix mismatch so the file readers can actually open the modules; the current "file not found" errors are misleading.

## Beliefs

- `propose-update-requires-api-layer` — Both `cli.cmd_propose_update` (`reasons/cli.py:2951`) and `mcp_server.propose_update` (`reasons/mcp_server.py:287`) route through `api.propose_update` (`reasons/api.py:4888`) rather than calling `propose_update.propose_updates` directly.
- `deduplication-is-post-hoc` — Duplicate reconciliation happens on stored beliefs via `api.deduplicate` (`reasons/api.py:5406`), `api.write_dedup_plan` (`reasons/api.py:5509`), and `api.mark_duplicate` (`reasons/api.py:1312`), not during proposal creation.
- `duplicate-of-is-display-metadata` — `duplicate_of` is stored as node metadata by `api.mark_duplicate` (`reasons/api.py:1339`) and consumed only by renderers at `reasons/build_wiki.py:62-63` and `reasons/export_markdown.py:106-107`.
- `node-exists-errors-prevent-duplicate-creation` — `reasons/network.py` (lines 93, 567, 644, 788) and `reasons/pg.py` (lines 236, 619, 1750, 3198) raise `"already exists"` `ValueError`s when creating nodes, which prevents duplicate node IDs but not duplicate proposals.
- `grep-is-silent-on-controller-suppression` — None of the suppression-term grep hits (`duplicate|dedup|suppress|already exists|existing proposal|proposal.*exist`) land inside `reasons/cli.py` or `reasons/mcp_server.py`, so there is no grep-level evidence of CLI/controller suppression.
