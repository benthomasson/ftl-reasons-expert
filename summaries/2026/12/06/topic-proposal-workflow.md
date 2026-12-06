---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: The propose→drift-check→accept/reject/withdraw lifecycle and auto-staling semantics, which recur across many test classes and are the most subtle contract in the suite.

# The propose→drift-check→accept/reject/withdraw lifecycle

## What the observations actually cover

Important caveat up front: the searches for the full lifecycle surface (`withdraw|reject|accept|stale|drift|status` on storage, and `propose_update|check_stale|withdraw|reject|accept|stale` on API wrappers) both returned **zero matches** — see `search_storage_lifecycle_fields` and `search_api_lifecycle_wrappers`. So the observations give us two of the four lifecycle stages in detail:

1. **Drift detection** → `reasons/check_stale.py`
2. **Proposal generation** → `reasons/propose_update.py`

The **accept/reject/withdraw** transitions and the **cascade computation** (`format_proposal_markdown(..., cascade=...)` accepts one but the producer is not shown) live in code that was not pulled into the excerpt. What we *can* see is exactly how the two stages define their outputs and what the tests lock in as invariant contracts. That is the substance below, plus an honest list of what's missing.

---

## Stage 1 — Drift detection (`reasons/check_stale.py`, 473 lines)

`check_stale(network, repos, db_dir, upgrade_hashes, git_aware)` returns
`(stale_results, upgraded_count, sha_bumped_count)` and is **read-only by default**. It walks `sorted(network.nodes.items())` and applies this gate before doing any work:

- skip if `node.truth_value != "IN"`
- skip if `not node.source or not node.source_hash`
- resolution priority via `resolve_source_path`: agent repo → `db_dir` → `repos` dict by first path component → `~/git/` fallback

Once past the gate it emits one result per problem node with a fixed shape:

| `reason` | `new_hash` | `source_path` | Emitted when |
|---|---|---|---|
| `source_deleted` | `None` | `None` | `resolve_source_path` returned `None` |
| `truncated_hash` | current 64-char hash | `str(path)` | stored hash is 16 chars and is a prefix of current hash, and `upgrade_hashes=False` |
| `content_changed` | current hash | `str(path)` | hashes differ, no prefix match |

The `source_deleted` / `content_changed` key sets are asserted equal in `tests/test_check_stale_issue25.py::test_content_changed_has_same_keys_as_source_deleted` (see `TestSourceDeletedResult::test_source_deleted_has_all_required_keys`, lines around `required_keys = {"node_id", "old_hash", "new_hash", "source", "source_path", "reason"}`). That means downstream code can walk results uniformly without branching on `reason` to know if the path is present.

### The three "auto" behaviors

`check_stale` is not just a passive reporter. There are three places it *mutates* state, and each requires the caller to save the network:

1. **Prefix-hash upgrade** — if `upgrade_hashes=True` and `len(source_hash)==16` and the current full hash startswith it, it rewrites `node.source_hash = current_hash` and increments `upgraded` (test: `TestPrefixHashUpgrade::test_prefix_hash_treated_as_fresh`). Without the flag the same node is *reported* as `truncated_hash` — the reviewer decides whether to treat it as stale (`test_prefix_hash_without_flag_warns`).
2. **Git-aware pin bump (line-range)** — with `git_aware=True` and `pinned_lines` set, `file_lines_changed_since(path, pinned_sha, ls, le)` uses `parse_diff_hunks` to see if any modified OLD-side hunk intersects `[line_start, line_end]`. If **not**, the node is considered fresh; if the current commit SHA moved, it still rewrites `metadata["pinned_sha"]`, `metadata["verified_at"] = today`, and `source_hash = hash_file(path)`, incrementing `sha_bumped`. This is the auto-refresh path — the file changed but not on the lines this belief cites.
3. **Git-aware pin bump (whole-file)** — with `git_aware=True` and only `pinned_sha` set, `file_changed_since` short-circuits: if the file hasn't been touched since the pinned SHA, `continue` without hashing. If content hash *matches* but the current commit SHA differs, bump `pinned_sha`/`verified_at` again and increment `sha_bumped` (bottom of the `elif current_hash != node.source_hash` branch).

`hash_sources(..., force=False)` is the separate backfill path for nodes that have `source` but no `source_hash`; `force=True` rehashes regardless. `pin_sources`, `pin_update`, and `pin_lines` manage the `pinned_sha` metadata contract (`pin_lines` auto-pins the SHA if missing — see `auto_pinned`).

### Skip rules that the tests explicitly guard

Every one of these is a distinct test:
- OUT nodes (`TestCheckStale::test_skips_out_nodes`, `TestSkipBehavior::test_skips_out_nodes_with_missing_source`)
- nodes without `source_hash` (`test_skips_nodes_without_hash`)
- nodes with `source=""` (`test_skips_nodes_with_empty_source_string`)
- nodes whose source simply doesn't resolve gives `source_deleted`, *not* a silent skip (`TestSourceDeletedResult`)
- an empty file is **not** stale if its hash matches the empty SHA-256 (`TestEdgeCases::test_empty_file_is_not_deleted`), but **is** `content_changed` if the stored hash is wrong (`test_empty_file_with_wrong_hash_is_content_changed`)
- output is sorted by `node_id` (`test_results_sorted_by_node_id`)

The subtle inference from those tests: "missing file" is a *finding*, "missing hash" and "OUT node" are *not findings*. Drift only applies to beliefs the system currently holds IN.

---

## Stage 2 — Proposal generation (`reasons/propose_update.py`, 332 lines)

`propose_updates(nodes, belief_ids=None, model="claude", timeout=300, batch_size=PROPOSE_UPDATE_BATCH_SIZE, on_batch=None)` is the caller-facing entry point. Its contract:

- **Default target set** is every IN node in `nodes` (`test_default_all_in_beliefs`).
- **Batching** splits `belief_ids` into chunks of `PROPOSE_UPDATE_BATCH_SIZE` (10) and calls `invoke_model` per chunk (`test_batching` with `batch_size=2` → 2 calls).
- **Per-batch exception isolation** — `try/except Exception` prints `WARN: batch N failed` to stderr and moves on, so a mid-run LLM failure does not abort the whole pass. Consequence: `propose_updates` **never raises for a model failure**; on total failure it returns `[]` (`test_handles_llm_error`).
- **`on_batch` callback** is invoked only on successful batches with the *accumulated* result list so far, not the current batch (`test_on_batch_callback` asserts `batches_seen == [1]` after a single successful batch).
- **Filtering** — explicit `belief_ids` are intersected with `nodes`; unknown IDs are silently dropped (`test_nonexistent_belief_ids`), and an empty list short-circuits before any batching (`test_empty_belief_ids`).

### Tying Stage 1 → Stage 2

`format_belief_for_update` (in `reasons/propose_update.py`) is the bridge. It renders `metadata.stale_reason` into the prompt:

```python
meta = node.get("metadata", {}) or {}
if meta.get("stale_reason"):
    lines.append(f"Stale reason: {meta['stale_reason']}")
```

Test coverage: `TestFormatBeliefForUpdate::test_stale_node`. So the intended pipeline is **`check_stale` → write `stale_reason` into metadata → `propose_updates` sees it and conditions the LLM**. Note: nothing in the visible code *writes* `stale_reason`. `check_stale` returns a `reason` field but does not persist it (the stale-node fixture in `tests/test_propose_update.py::sample_nodes` sets it manually). That persistence step lives in a CLI/API wrapper that wasn't pulled.

`format_belief_for_update` also renders the justification graph — antecedents, outlist (`Unless (must be OUT)`), labels, and dependents — so the LLM has the full TMS context needed to reason about cascade, even though cascade computation itself is external (`test_derived_with_justification`, `test_derived_with_outlist`, `test_multiple_justifications`).

### The parser's defensive contract

`parse_update_proposals(response)` is explicitly forgiving because it consumes LLM text. Its defaults are the contract:

| Field | Missing/invalid → | Test |
|---|---|---|
| `id` | item is dropped entirely | `test_skips_items_without_id` |
| `action` | `"update"` (anything not in `{"update","retract"}`) | `test_invalid_action_defaults` |
| `failure_mode` | `""` if not in `FAILURE_MODES` | `test_invalid_failure_mode_defaults` |
| `basis` | `"prior-knowledge"` if not in `BASES` | `test_invalid_basis_defaults` |
| `proposed_text` | `None` | (`get`, no default — matters for retract) |

It uses `json.JSONDecoder().raw_decode(response, i)` at every `[` to survive prose wrappers (`test_prose_around_json`), and returns the **first** parseable list that yields at least one valid item. `FAILURE_MODES` and `BASES` are frozenset-like allowlists at module top; the prompt enumerates them verbatim so the LLM can only emit legal values.

The `basis` taxonomy carries a real policy distinction in the prompt: `source-divergence` is described as "mechanically verifiable, cheap to accept", `detected-contradiction` as a nogood, and `prior-knowledge` as "needs scrutiny — reviewer may share your blind spot". That is the argument the suite makes for treating `source-divergence` retractions as near-automatic while `prior-knowledge` ones go to the slower path — and the parser *rejecting an unknown basis back to `prior-knowledge`* is the conservative default.

---

## Stage 3 — What "accept / reject / withdraw" resolves to

`format_proposal_markdown` is where the review step is materialized. It has no state machine; it produces a **command suggestion**:

- UPDATE → ``**Command:** `reasons update {nid} "{escaped}"` ``
- RETRACT → ``**Command:** `reasons retract {nid} --reason "{failure_mode}: {comment}"` ``

So "accept" is not a stored boolean on the proposal — it is *the act of running the printed CLI command*. "Reject" is presumably not running it (or running it with modified text). "Withdraw" is not represented in this file at all — consistent with the empty storage/API searches. The proposal is an **ephemeral artifact rendered to markdown** (see `format_proposals_file`, which writes `# Proposed Updates`).

The cascade rendering does distinguish the two actions:
- RETRACT: `"{id}: \"{text}\" — will go OUT"` / `— will go IN`
- UPDATE: `"need re-review"` (no `will go OUT/IN`)

Test `test_update_cascade_says_re_review` asserts `"will go OUT" not in result` — the semantic being that edits to a belief's text invalidate dependents' justifications but do **not** mechanically flip them OUT; only retraction does. This is the core TMS discipline the suite is protecting.

`format_belief_for_update` already lists dependents and justifications, so the LLM's `proposed_text` is expected to be compatible with those; the cascade dict (produced externally) is expected to carry `retracted`, `restored`, `total_affected`, each item `{"id","text","depth","dependents"}` — see `test_with_cascade`.

---

## The contract, condensed

Everything below is either asserted by a test or forced by code structure, and any of these changing would ripple through multiple test classes:

1. **Drift is detection-only unless explicitly enabled.** `check_stale` mutates only when `upgrade_hashes=True` (prefix upgrade) or when `git_aware=True` pin-bumping is triggered; the caller must `save`. Otherwise it is informational (`check_stale` returns `stale_results` — no auto-retraction anywhere in these two files).
2. **Drift only exists for IN nodes with source** — OUT nodes, source-less nodes, hash-less nodes, and empty-source nodes are all skipped (5 distinct tests).
3. **`source_deleted` is a first-class result, not a skip**, and its key set matches `content_changed` exactly (issue-25 tests).
4. **Prefix-hash tolerance is opt-in.** A 16-char prefix matching the current full hash is "effectively fresh", but only auto-upgraded when the flag is set; otherwise surfaced as `truncated_hash` — a distinct reason string that downstream can treat separately from `content_changed`.
5. **Git-aware "auto-staling" is really auto-*un*staling of untouched line ranges.** When `pinned_lines` is set and only non-overlapping hunks changed, `check_stale` bumps `pinned_sha`/`verified_at`/`source_hash` and reports *nothing*, incrementing `sha_bumped`.
6. **Proposals are best-effort.** Per-batch LLM failures are swallowed; the function returns accumulated results and never raises.
7. **Parser defaults are one-directional toward safety**: unknown `basis` → `prior-knowledge` (scrutiny), unknown `failure_mode` → `""`, missing `id` → drop.
8. **Only RETRACT cascade implies OUT/IN flips; UPDATE cascade is "re-review".** Tests explicitly forbid `"will go OUT"` in the UPDATE case.
9. **The suggestion-to-command mapping is the "accept" surface** — `reasons update` for UPDATE, `reasons retract --reason "<failure_mode>: <comment>"` for RETRACT. There is no persisted accept/reject state in these files.

---

## What's missing from the observations

The brief says this is "the most subtle contract in the suite", but four pieces required to see the full lifecycle are not in the excerpt:

- **Persistence of `stale_reason`** — `check_stale` returns `reason`, `format_belief_for_update` reads `metadata.stale_reason`. The code that copies `reason` into `metadata.stale_reason` is outside the excerpt.
- **Accept/reject/withdraw state machine** — `search_storage_lifecycle_fields` and `search_api_lifecycle_wrappers` returned 0 hits, so the actual transition code (and whether accept mutates IN/OUT, snapshots a justification, etc.) is in another module.
- **Cascade computation** — `format_proposal_markdown` accepts `cascade` but does not compute it. Likely a TMS propagation routine called *before* render, not shown.
- **CLI wiring for `reasons update` / `reasons retract`** — the command strings exist only as literals in `format_proposal_markdown`; the handlers aren't in the excerpt.
- **`reasons/network.py` internals** — we infer `nodes` dict shape, `truth_value` enum, `retract()` method, and justifications schema solely from test fixtures.

Without those, we can describe the *data contract* of proposals and drift results precisely, but not the *state-transition contract* (e.g., is a rejected proposal recorded? is a withdrawn proposal distinguishable from a never-issued one? does accept on a stale node auto-refresh `verified_at`?).

## Topics to Explore

- [file] `reasons/network.py` — Defines `Network.add_node`, `truth_value`, `retract`, and justification schema; every test fixture depends on this shape.
- [function] `reasons/propose_update.py:format_proposal_markdown` — The only place "accept" is expressed as a CLI command; the cascade branch is where UPDATE vs RETRACT semantics diverge.
- [file] `reasons/check_stale.py:file_lines_changed_since` — Uses the OLD side of the diff to check pinned line ranges; the reason UPDATE-vs-RETRACT cascade behavior is correct in practice.
- [general] `stale-reason-persistence` — Find the caller that turns `check_stale`'s `reason` into `metadata.stale_reason`; without it, the Stage 1→2 link is real but unproven.
- [general] `accept-reject-withdraw-state` — Locate where proposals are recorded vs discarded, and whether accept/reject/withdraw have distinct persisted states (searches for `withdraw|reject|accept` returned 0 hits in the excerpt).

## Beliefs

- `check-stale-skips-out-and-hashless-nodes` — `check_stale` only inspects IN nodes with both `source` and `source_hash`; OUT nodes, no-source, no-hash, and empty-source nodes are silently skipped.
- `source-deleted-has-same-result-shape-as-content-changed` — Missing source files produce `reason="source_deleted"` with `new_hash=None` and `source_path=None`, sharing the exact six-key result shape as `content_changed`.
- `prefix-hash-upgrade-is-opt-in` — A 16-char stored hash that is a prefix of the current SHA-256 is upgraded in place only when `upgrade_hashes=True`; otherwise it surfaces as `reason="truncated_hash"` and is not modified.
- `git-aware-pinning-can-refresh-without-reporting-stale` — With `git_aware=True`, non-overlapping line-range fixes and unchanged content bump `pinned_sha`/`verified_at` and increment `sha_bumped` without emitting a stale result.
- `propose-updates-swallows-batch-errors` — `propose_updates` catches per-batch LLM exceptions and continues; it returns accumulated results and never raises for a model failure, and `on_batch` fires only on successful batches.
- `parse-update-proposals-defaults-toward-scrutiny` — Invalid `action` → `"update"`, invalid `failure_mode` → `""`, invalid `basis` → `"prior-knowledge"`, and items missing `id` are dropped by `parse_update_proposals`.
- `update-cascade-is-re-review-not-out` — `format_proposal_markdown` renders retraction cascades as "will go OUT/IN" but UPDATE cascades as "need re-review"; tests assert `"will go OUT"` is absent from the UPDATE case.
