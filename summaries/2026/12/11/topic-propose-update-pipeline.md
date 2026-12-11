---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Missing orchestration/CLI wiring that determines whether `check_stale` results gate `propose_update` labels.

## Bottom line

The missing piece is **orchestration between two independent command paths**:

- `reasons/cli.py:1135` defines `cmd_check_stale`, which calls `api.check_stale(...)` at `reasons/cli.py:1136`.
- `reasons/cli.py:3113` defines `cmd_propose_update`, which calls `api.propose_update(...)` at `reasons/cli.py:3142`.

The observations show **no code path where `check_stale` results are passed into `propose_update`**, nor any CLI flag/command that makes one gate the other. The `check_stale` results are returned by the API, but nothing observed converts those results into filters, labels, or metadata consumed mechanically by `propose_update`.

In other words: the taxonomy for a “stale” proposal exists, but the mechanical stale check is not wired to it.

## What exists today

### `check_stale` exists as a standalone operation

`reasons/check_stale.py:185` defines `check_stale(...)`. Its docstring says it:

- checks all `IN` nodes for source staleness,
- returns `(stale_results, upgraded_count, sha_bumped_count)`,
- includes `lines_moved` entries in results, even though those are not stale.

The API wrapper is also standalone:

- `reasons/api.py:2752` — `def check_stale(...)`
- `reasons/api.py:2784` — local import of `check_stale` from `reasons/check_stale.py`

There is also a PostgreSQL-side implementation at `reasons/pg.py:855`, again as its own `check_stale` method.

### `propose_update` exists as a separate LLM-driven operation

`reasons/api.py:5274` defines `propose_update(...)`, importing `propose_updates` from `reasons/propose_update.py` at `reasons/api.py:5291`.

The actual proposal generation lives in `reasons/propose_update.py`:

- `reasons/propose_update.py:291` — `def propose_updates(...)`
- The prompt defines failure modes including `"stale"` and bases including `"source-divergence"`.
- `format_belief_for_update(...)` reads `metadata["stale_reason"]` if present and includes it in the LLM input.

There is also an MCP tool wrapper:

- `reasons/mcp_server.py:268` — `def propose_update(...)`
- `reasons/mcp_server.py:287` — calls `api.propose_update(...)`

But none of these observed paths call `check_stale`.

### CLI commands are registered independently

The CLI registry shows:

- `reasons/cli.py:4420` — `"check-stale": cmd_check_stale`
- `reasons/cli.py:4460` — `"propose-update": cmd_propose_update`

So users can run `reasons check-stale` and `reasons propose-update`, but there is no observed combined command such as:

- `reasons propose-update --stale-only`
- `reasons check-stale --propose-updates`
- a pipeline that runs `check_stale`, then feeds only stale node IDs into `propose_update`

## What is missing

### 1. No orchestration call from `check_stale` into `propose_update`

`cmd_check_stale` calls `api.check_stale(...)` and returns/prints its result. No observed line calls `api.propose_update(...)`, and no observed line passes the `check_stale` result list into proposal generation.

Likewise, `cmd_propose_update` calls `api.propose_update(...)` but no observed line calls `api.check_stale(...)` first.

### 2. No gating/filter parameter or contract

There is no observed parameter like:

- `stale_only`
- `stale_node_ids`
- `check_stale_results`
- `gate_on_stale`
- `annotate_stale_reason`

in either `api.propose_update` or `propose_updates`. The proposal path appears to take belief IDs/model/timeout-style inputs, not stale-check results.

### 3. No persistence bridge from `check_stale` result dicts to proposal input metadata

`check_stale` returns result dictionaries containing fields such as `node_id`, `old_hash`, `new_hash`, `source`, `source_path`, and `reason`.

`propose_update` can read `metadata["stale_reason"]`, but the observations do not show `check_stale` or the CLI writing those result reasons into node metadata. Unless some external caller does that manually, `propose_update` has no mechanical memory of the stale check.

This is the key gap: the proposal prompt can mention `stale_reason`, but the observed stale checker does not automatically supply it.

### 4. No mapping from `check_stale` reason values to proposal labels

Even if someone passed stale results through, there is no observed mapping from values like:

- `source_deleted`
- `content_changed`
- `lines_moved`

to proposal labels like:

- `failure_mode = "stale"`
- `basis = "source-divergence"`

This matters because `check_stale` explicitly includes `lines_moved` results that are **not stale**. A naive integration would need to exclude those. No such filtering/mapping is present in the observations.

### 5. No gating tests

The combined search:

```text
stale.*propose|propose.*stale|gate|gating
```

returned zero matches.

Existing tests cover `check_stale` in `tests/test_check_stale.py` and `propose_update` in `tests/test_propose_update.py` / `tests/test_mcp_server.py`, but there are no observed tests asserting that stale results filter or label proposals.

## Consequence

The system currently supports two separate workflows:

1. Run `check-stale` to inspect source divergence.
2. Run `propose-update` to get LLM-generated update/retraction proposals.

What it does **not** support, based on these observations, is an automatic policy such as:

- “Only propose updates for nodes reported stale by `check_stale`”
- “Force `failure_mode="stale"` when `check_stale` reports source divergence”
- “Annotate proposal labels with the mechanical stale reason”
- “Block `propose_update` labels unless `check_stale` confirms staleness”

Without an external script or manual step, the stale label is left to the LLM prompt and prior metadata, not mechanically gated by `check_stale`.

The observations do not include the full bodies of `cmd_check_stale` and `cmd_propose_update`, so we cannot quote every local line. However, the reference list and zero-match combined searches strongly indicate that the wiring is absent rather than merely hidden behind an unlisted helper.

## Topics to Explore

- [function] `reasons/cli.py:cmd_check_stale` — Read the full function body to confirm whether it writes stale reasons, prints only, or passes results anywhere else.
- [function] `reasons/cli.py:cmd_propose_update` — Confirm all arguments passed to `api.propose_update` and whether any stale filtering exists outside the observed call site.
- [function] `reasons/api.py:check_stale` — Check whether the API wrapper persists check results as node metadata or only returns them to the caller.
- [general] `stale-to-proposal-label-contract` — Define how `check_stale` reasons such as `content_changed` and `source_deleted` should map to `failure_mode="stale"` and `basis="source-divergence"`.
- [file] `tests/test_propose_update.py` — Inspect existing proposal tests to see where integration tests for stale gating should be added.

## Beliefs

- `check-stale-cli-is-separate-from-propose-update-cli` — `cmd_check_stale` at `reasons/cli.py:1135` calls `api.check_stale` at line 1136, while `cmd_propose_update` at `reasons/cli.py:3113` calls `api.propose_update` at line 3142; no observed call connects them.
- `propose-update-path-has-no-observed-check-stale-dependency` — `api.propose_update` at `reasons/api.py:5274` imports `propose_updates` from `reasons/propose_update.py`, but no observed API or CLI path invokes `check_stale` first.
- `check-stale-results-are-not-observed-persisted-as-stale-reason` — `check_stale` returns result dictionaries, while `format_belief_for_update` reads `metadata["stale_reason"]`; no observed caller writes the former into the latter.
- `check-stale-results-include-non-stale-lines-moved-entries` — The `check_stale` docstring states its results include `lines_moved` entries, which are not stale, so any future gating logic must filter them explicitly.
- `stale-proposal-taxonomy-exists-without-mechanical-gating` — `reasons/propose_update.py` defines `"stale"` as a failure mode and `"source-divergence"` as a basis, but no observed orchestration forces those labels from `check_stale` results.
