---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Reconcile whether `check_stale.py`'s `fresh`/`stale` is a distinct persisted vocabulary or only an internal input to the verify verdict.

# Reconciling `fresh`/`stale` in `check_stale.py`

## Short answer

It's **neither** a distinct persisted vocabulary **nor** an input to the verify verdict. `check_stale.py`'s `fresh`/`stale` is an **ephemeral, on-demand computation** whose persisted substrate is *hashes* (`source_hash`, `pinned_lines_hash`), not labels. `verify.py` is fully decoupled from it — its only import from `check_stale` is the path-resolution helper `resolve_source_path` (`verify.py:57`). The word "stale" *does* exist in persisted vocabularies elsewhere in the repo (`metadata["stale_reason"]`, proposal status `"stale"`), but those are authored by import/proposal flows, not by `check_stale`. There are, in effect, three distinct "stale" lineages sharing one word.

## 1. Inside `check_stale.py`, `fresh` is control flow, not state

- `locate_pinned_lines` (`check_stale.py:93-94`) returns `{"status": "fresh" | "moved" | "changed", ...}`. These statuses are consumed **inside the module only**: `check_stale.py:265`, `:269`, `:280`, `:296` branch on `verdict["status"] == "fresh"` to decide whether a pin counts as stale, and the git-aware path does the same at `:531` (`status = "fresh" if mapped == (line_start, line_end) else "moved"`). The status dict never escapes as node state.
- `check_stale()` (def at `:185`) returns `tuple[list[dict], int, int]` — a list of *findings* keyed by `reason` (`content_changed`, `source_deleted` per tests; `lines_moved` per the module docstring). A fresh node simply produces **no finding**: `test_fresh_node` (`tests/test_check_stale.py:113`) asserts `results == []`, and `tests/test_check_stale_issue25.py:90` asserts `"fresh" not in reasons`.
- The CLI confirms freshness is derived, not stored: `cli.py:1187` computes `fresh = result["checked"] - len(stale) - len(moved)` — arithmetic over findings — and `cli.py:1155` prints "All N nodes with sources are fresh."

At this layer, "fresh" is the *absence of a finding*, recomputed from hashes on every run.

## 2. What actually persists: hashes

- `store_source_hashes` (in the shown first 200 lines, right after `locate_pinned_lines`) writes `node.source_hash` and `node.metadata["pinned_lines_hash"]` — and *drops* a stored lines hash when one can't be taken.
- `check_stale`'s only in-place mutation is hash *upgrading* (`upgrade_hashes=True`, per the docstring: "upgraded in place (caller must save the network)").
- The remedy for staleness is likewise hash storage: `cli.py:3869` describes a command that "reads the node fresh and stores the hash."

So the persisted representation of freshness is **a stored hash matching the current file**. The node's actual persisted status field appears to be `truth_value` (IN/OUT — `check_stale` filters on `n.truth_value == "IN"`, tests call `net.retract("a")`); staleness findings are advisory until something retracts the node.

## 3. `verify.py` is decoupled — it doesn't consume `fresh`/`stale` at all

- verify's only touchpoint with check_stale is infrastructure reuse: `read_source` (`verify.py:53`) imports `resolve_source_path` (`verify.py:57`) to locate the file. It never calls `check_stale()`, never reads `source_hash`, and feeds the LLM raw source text (truncated at `MAX_SOURCE_CHARS = 30_000`).
- verify's vocabulary — CONFIRMED / STALE / PARTIAL / INCONCLUSIVE (`VERIFY_PROMPT`) — is LLM-produced, normalized by `parse_verify_response` (uppercased), and returned as a dict. Nothing in verify.py persists anything.
- The two "stale"s are semantically different: check_stale's stale = "the file hash diverged since node creation"; verify's STALE = "the source doesn't support the claim." They can disagree in both directions: an edited file whose edits don't touch the claim → hash-stale but CONFIRMED; an untouched file that never supported the claim → hash-fresh but STALE.

## 4. The persisted "stale" vocabularies live in *other* modules

- `node.metadata["stale_reason"]` **is** persisted — but written by `import_beliefs.py:252` (parsing "- Stale reason: " lines at `:116-117` from an external claim format), never by `check_stale`. Readers treat it as a retraction annotation: `compact.py:100` and `export_markdown.py:103` fall back to it for `retract_reason`; `propose_update.py:112-113` echoes it.
- Proposals have their own lifecycle vocabulary containing `"stale"`: `mcp_server.py:454` (proposal_status filter: pending/accepted/rejected/withdrawn/**stale**) and `:489` ("marked stale instead of applied"); `propose_update.py:21,49` lists "stale" as a proposal kind ("source material has changed, belief is outdated"). Whether check_stale findings feed this is not visible in the observations.
- Beware homonyms when grepping: `merkle.py:17` `_fresh_merkle_hash` means *recomputed from scratch*; `cli.py:1699` means *newly loaded*. Neither relates to staleness.

## What the observations cannot settle

1. **`check_stale.py` lines 200–765 are unread.** The main loop (including the `:265-296` branching), the git-aware path (`:509-531`), the full `reason` vocabulary, and the meaning of the two ints in the return tuple are inferred from greps. I cannot *prove* nothing in that region writes a status to nodes.
2. **The `grep_persisted_verdict_vocabulary` result is unreliable.** A search for `verdict|status` returning 0 matches contradicts the shown file contents (`check_stale.py:93,104` contain `"status"`; verify.py is full of "verdict"). Its scope must have been restricted, or it failed — treat it as evidence of nothing either way about persisted verdict fields.
3. **The `stale_only` bridge is unseen.** `mcp_server.py:269-290` passes `stale_only` ("Only evaluate beliefs flagged as stale") to an unseen callee. If some flow *flags* beliefs stale (persisting the flag) and then verifies, that's the one place these vocabularies might meet.
4. **Where verify verdicts go.** `verify_beliefs` returns a dict; whether any caller persists verdicts into node metadata or proposals is not in the observations.

## Topics to Explore

- [function] `reasons/check_stale.py:check_stale` — The unread body (lines ~200-765) holds the main loop, the full `reason` vocabulary, the git-aware path, and the semantics of the return tuple's two ints; confirm nothing there writes a status label to nodes.
- [file] `reasons/mcp_server.py` — The verification tool taking `stale_only` (lines 269-290) and the proposal lifecycle with status "stale" (lines 454, 489) will show whether staleness flags or verify verdicts are ever persisted, and how.
- [file] `reasons/propose_update.py` — The vocabulary list containing "stale" (lines 21, 49) may reveal that check_stale findings are materialized as persisted proposals of kind "stale" — the missing link between the ephemeral and persisted vocabularies.
- [file] `reasons/network.py` — The Node/Network schema will confirm whether persisted node state is only `truth_value` + hashes + metadata (`pinned_lines`, `pinned_lines_hash`, `stale_reason`), with no fresh/stale status column.
- [general] `verify-verdict-persistence` — Trace what callers do with the dict returned by `verify_beliefs`: are verdicts written to node metadata, attached to proposals, or only returned to the caller?

## Beliefs

- `check-stale-persists-hashes-not-labels` — The only node state written by check_stale flows is hash fields (`source_hash` and `metadata["pinned_lines_hash"]` via `store_source_hashes`; in-place prefix-hash upgrades under `upgrade_hashes=True`); no fresh/stale label is stored on nodes.
- `fresh-is-derived-not-persisted` — Freshness is recomputed on demand: a fresh node yields no entry in check_stale's findings (`tests/test_check_stale.py:113` asserts `results == []`; `test_check_stale_issue25.py:90` asserts `"fresh" not in reasons`), and `cli.py:1187` derives the fresh count as `checked - len(stale) - len(moved)`.
- `verify-reuses-only-resolve-source-path` — verify.py's sole dependency on check_stale is `resolve_source_path` (`verify.py:57`); its CONFIRMED/STALE/PARTIAL/INCONCLUSIVE verdicts are LLM judgments over source text, computed independently of stored hashes.
- `stale-reason-is-imported-not-computed` — `metadata["stale_reason"]` is persisted, but written only by `import_beliefs.py:252` from imported "- Stale reason:" lines, and read by `compact.py:100`, `export_markdown.py:54/103`, and `propose_update.py:112` as a retraction-annotation fallback; check_stale never writes it.
- `proposal-stale-is-a-distinct-vocabulary` — `mcp_server.py:454` exposes a proposal_status filter including "stale" and `:489` says proposals can be "marked stale instead of applied" — a proposal lifecycle state distinct from both check_stale's hash comparison and verify's STALE verdict.
