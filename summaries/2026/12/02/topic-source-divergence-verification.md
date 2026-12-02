---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: There is no hash/fingerprint/URL-diff logic anywhere in `propose_update.py`; check whether any other module verifies that a source actually changed before treating the label as trustworthy.

## Short answer

`propose_update.py` does **no** source-change verification. It is a prompt/parse/render module: it formats beliefs, calls an LLM, parses proposals, and renders markdown. It never computes a hash, never reads source file bytes, never fetches a URL, and never calls `check_stale`. The `basis: "source-divergence"` and `failure_mode: "stale"` labels are therefore LLM assertions unless some outer pipeline verifies them separately.

The module that actually does mechanical source-change verification is `reasons/check_stale.py`. A separate LLM-based source-support checker exists in `reasons/verify.py`, but it checks whether the current source supports the claim, not whether the source hash changed.

## What `propose_update.py` actually does

- `format_belief_for_update` includes `source`, `source_url`, `metadata["stale_reason"]`, justifications, and dependents. It does **not** include `source_hash` or `pinned_sha` in the prompt, even though those fields exist on nodes (`reasons/__init__.py:41`).
- `propose_updates` simply batches `IN` nodes and calls `invoke_model`. There is no call to `check_stale`, `hash_file`, or any source-reading function.
- `parse_update_proposals` validates `basis` only by enum membership: `"source-divergence"` is accepted because it is in `BASES`. There is no cross-check that the node’s `source_hash` actually differs from the current file hash.
- `format_proposal_markdown` renders the basis and evidence and suggests commands, but it does not add a verification warning or gate untrusted labels.

So if a proposal says `basis: "source-divergence"`, that label is unverified inside `propose_update.py`.

## What other modules do

### `reasons/check_stale.py` — mechanical source-change detection

This is the module that actually verifies whether a source changed:

- `hash_file` computes full SHA-256 file content hashes (`reasons/check_stale.py:17-19`).
- `check_stale` loops over `IN` nodes, skips nodes without `source` or `source_hash` (`reasons/check_stale.py:89`), resolves the source path, and compares the stored hash to the current hash (`reasons/check_stale.py:127`).
- It returns reasons such as `content_changed`, `source_deleted`, and `truncated_hash`.
- With `git_aware=True`, it can use `pinned_sha`, `file_changed_since`, and `file_lines_changed_since` to avoid full hashing when git shows no relevant change (`reasons/check_stale.py:105-122`).
- `hash_sources` backfills missing `source_hash` values (`reasons/check_stale.py:166`), and `pin_sources` pins git commit SHAs and backfills `source_hash` (`reasons/check_stale.py:311`).

However, `check_stale` returns a list of stale results. In the observed code it does not automatically set `node.metadata["stale_reason"]`. Some caller must persist that result or otherwise gate on it. The observations do not show `propose_update.py` calling `check_stale` or consuming its results.

### `reasons/verify.py` — LLM source-support verification

`verify.py` is another trust-related module, but it is not hash-based change detection:

- `read_source` resolves a local source path and reads file content.
- `verify_beliefs` sends the belief text plus current source content to an LLM and asks for `CONFIRMED`, `STALE`, `PARTIAL`, or `INCONCLUSIVE` verdicts with a quote.
- This checks whether the current source supports the claim. It does **not** compare `source_hash` or `pinned_sha`, so it does not mechanically verify that the source changed since the belief was created.

### URL-diff logic

No URL-diff logic is shown in the observations. `propose_update.py` only passes `source_url` through as text. `check_stale.pin_source_url` rewrites a GitHub blob URL to a commit SHA (`reasons/check_stale.py:292`), but that is URL pinning, not URL fetching or diffing. `verify.read_source` resolves local paths, not remote URLs. There are no observed `etag` or `last_modified` checks.

## Trust boundary

The mechanical trust boundary is in `check_stale.py`, not `propose_update.py`. If the system wants to treat `basis: "source-divergence"` as trustworthy, some caller must first run `check_stale.check_stale` and confirm that the node appears in the stale results with an appropriate reason. That integration is not visible in the provided observations.

What is missing: the CLI/orchestrator that calls `propose_updates`, whether it runs `check_stale` first, whether it filters to stale nodes, and whether it persists `stale_reason`. Without that wiring, the `source-divergence` label in a proposal is only as reliable as the LLM’s prompt adherence.

## Topics to Explore

- [file] `reasons/check_stale.py` — Implements SHA-256 and git-aware source-change detection; inspect how stale results are produced.
- [function] `reasons/check_stale.py:check_stale` — Core mechanical verifier comparing stored `source_hash` to current file hash.
- [file] `reasons/verify.py` — LLM-based claim-vs-current-source verification, distinct from hash-based change detection.
- [general] `propose-update-pipeline` — Missing orchestration/CLI wiring that determines whether `check_stale` results gate `propose_update` labels.
- [function] `reasons/propose_update.py:parse_update_proposals` — Enum validation only; it accepts `source-divergence` without mechanical cross-check.

## Beliefs

- `propose-update-ignores-source-hash` — `format_belief_for_update` does not include `source_hash` or `pinned_sha` in the LLM prompt; it only includes source path, source URL, stale reason, justifications, and dependents.
- `source-divergence-basis-is-unverified-by-propose-update` — `parse_update_proposals` accepts `basis: "source-divergence"` by enum membership without checking `check_stale` results.
- `check-stale-implements-mechanical-source-change-detection` — `check_stale.check_stale` compares stored `source_hash` against `hash_file`’s SHA-256 of the current source.
- `check-stale-skips-nodes-without-source-hash` — `check_stale` ignores nodes lacking `source` or `source_hash`, so unhashed nodes receive no mechanical change verification.
- `verify-does-not-check-source-change` — `verify_beliefs` reads current source content and asks an LLM for support verdicts, but does not compare hashes or pinned git SHAs.
