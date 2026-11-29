---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Diff: tests/test_cli.py (2524d7e5)

## Step 1: Relevance Check

The diff adds `TestStats` and `TestListNogoods` classes. Both classes are present in the current `tests/test_cli.py` (lines shown above). Individual assertions were later tightened — e.g., `test_stats_with_nodes` now asserts `"0 IN, 2 OUT (2 total)"` instead of the looser `"1 IN" in out or "0 IN" in out` from the diff — but the tests and the behavior they establish remain. The diff is still relevant.

## Step 2: Beliefs

The commit tests two previously-untested CLI surfaces: `stats` (text and `--json`) and `list-nogoods`. Reading these tests together with `cmd_stats` / `cmd_list_nogoods` reveals concrete contracts:

- `stats --json` promises a dict that consumers (tests, scripts) can rely on: keys `total`, `in_count`, `premise_count`, `derived_count`, `nogood_count`, `blocked_count`, `blocker_count` (plus `out_count` used by the text path).
- The text `stats` output uses labeled sections (`Beliefs:`, `Premises:`, `Derived:`, `Blocked:`, `Blockers:`, `Nogoods:`) that tests assert against.
- `--unless <id>` on `add` creates a *blocked* belief, and `stats` must count it in `blocked_count` — establishing that blocking is a first-class stat, not just a status.
- `list-nogoods` has two distinct output shapes gated on emptiness: a friendly "No nogoods recorded." message vs. a per-nogood block plus a trailing `"{n} nogood(s)"` summary.
- Retracting a premise cascades to derived nodes, so `stats` sees them as OUT — confirmed by the current `test_stats_with_nodes` expecting `"0 IN, 2 OUT (2 total)"` after retracting `a` while `b` depends on it.

## Beliefs

- `stats-json-output-has-fixed-schema` — `cmd_stats --json` emits a JSON object whose keys include `total`, `in_count`, `out_count`, `premise_count`, `derived_count`, `nogood_count`, `blocked_count`, and `blocker_count`; consumers can rely on all of them being present.
- `stats-text-output-uses-labeled-sections` — Human-readable `stats` output is organized by labels `Beliefs:` (with "N IN, M OUT (T total)"), `Premises:`, `Derived:`, `Blocked:`, `Blockers:`, and `Nogoods:`.
- `unless-gating-increments-blocked-count` — Adding a belief with `--sl <id> --unless <id>` produces a blocked node such that `stats --json` reports `blocked_count >= 1`.
- `list-nogoods-has-empty-and-populated-forms` — `list-nogoods` prints "No nogoods recorded." on an empty DB, otherwise prints each nogood's node IDs and ends with a `"{n} nogood(s)"` count line.
- `retract-premise-cascades-derived-to-out` — Retracting a premise that a derived belief depends on drives both nodes OUT, so `stats` reports `0 IN, 2 OUT (2 total)` for that two-node case.
- `cmd-stats-delegates-to-api-get-stats` — `cmd_stats` obtains all numeric fields from `api.get_stats(**_backend_kwargs(args))` rather than computing counts inside the CLI layer.

## Belief Maintenance Signals

- `stats-output-format` (if any existing belief describes the printed header as `Beliefs: ... IN, ... OUT`) — the text header and label set are asserted by these new tests, so any belief describing the exact wording should be confirmed against `Beliefs:/Premises:/Derived:/Blocked:/Blockers:/Nogoods:`.
- `stats-tracks-only-in-out` (hypothetical) — invalidated: stats now also exposes `blocked_count` and `blocker_count`, which are asserted by `test_stats_with_gated`.
- `test-stats-tolerance` (if a belief captured the loose `"1 IN" or "0 IN"` assertion) — invalidated by the tightened `"0 IN, 2 OUT (2 total)"` assertion in the current file; the underlying behavior (retract cascade) is now the invariant of note, not the loose assertion.

No pre-existing belief files were retrievable (search errored on missing DB), so the above signals are inferred from the current file contents.
