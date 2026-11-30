---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Locate the canonical definitions/validators for `IN`, `OUT`, `STALE`, and missing truth values across the network and CLI.

# Canonical Definitions and Validators for Truth Values

## What the observations actually support

The most important finding is that the two token-search results are **not trustworthy as negative evidence**:

- `find_truth_tokens_in_network` reports **0 matches** for `\b(IN|OUT|STALE|MISSING|UNKNOWN)\b` in `reasons/network.py` — yet the `read_network_definitions` payload of the same file visibly contains `node.truth_value = "IN"` and `node.truth_value = "OUT"`.
- The same contradiction applies to `find_truth_tokens_in_cli` vs `read_cli_definitions`, which prints `result['truth_value']` and distinguishes `went_out` from `went_in`.

So the searches look stale/garbled (likely a path, case-sensitivity, or tooling problem), and we must fall back to reading the file bodies to answer the question. That itself is a useful conclusion: **do not rely on the "total_count": 0 results here — re-run `grep -nE '\bIN\b|\bOUT\b' reasons/network.py reasons/cli.py` before drawing conclusions.**

## Canonical truth-value model (the real answer)

The TMS is binary — **`IN` and `OUT` only** — matching Doyle (1979), as stated in the module docstring of `reasons/network.py`.

### 1. Where the literals live (network layer)

Truth values are **bare string literals**, not an enum or constant. They appear in `reasons/network.py`:

- **`Network.add_node(...)`** — for a premise (`if not node.justifications`), assigns `node.truth_value = "IN"`; for a justified node, assigns `node.truth_value = self._compute_truth(node)`.
- **`Network.retract(node_id, reason)`** — sets `node.truth_value = "OUT"`, sets `metadata["_retracted"] = True`, records `retracted_at`, and propagates the cascade via `_propagate`.
- **`Network.assert_node(node_id)`** — flips `node.truth_value = "IN"` and clears `_retracted` / `retracted_at`, then propagates.

These three setters are effectively the **write API** for truth status. There is no `TRUTH_VALUES = {"IN","OUT"}` constant or `is_valid_truth()` validator in the observed code — that is a gap.

### 2. Canonical compute + gate functions

- **`reasons/network.py:960 — Network._compute_truth(self, node) -> str`** is the single canonical derivation function for justified nodes: it walks the node's justifications and returns the resulting `"IN"`/`"OUT"`.
- **`reasons/network.py:976 — Network._justification_valid(self, j: Justification) -> bool`** is the per-justification predicate `_compute_truth` calls to decide whether an SL/CP holds.

Together these two are the authority for **which of `IN`/`OUT` a derived node receives.**

### 3. PostgreSQL mirror (must be kept in sync)

`reasons/pg.py` re-implements the same semantics for the Postgres backend:

- **`reasons/pg.py:3121 — _compute_truth(self, cur, node_id)`** — parallel truth derivation.
- **`reasons/pg.py:3524 — _justification_valid_cached(self, cur, antecedents, outlist)`** — parallel validity check.
- **`reasons/pg.py:3668 — _parse_justifications(self, sl, cp, unless, label)`** — parses the `SL(...)`, `CP(...)`, `unless` structure that feeds validity.
- **`reasons/pg.py:3652 — _validate_refs(self, cur, justifications)`** — validates that referenced node IDs exist (structural, not truth-token validation).

Because these are *separate implementations* (no shared enum, no shared helper), network.py and pg.py can silently diverge on edge cases.

### 4. CLI layer

`reasons/cli.py` **does not define or validate truth values** — it consumes them:

- `cmd_add` prints `f"Added {result['node_id']} [{result['truth_value']}] ({result['type']})"` — the value is whatever `api.add_node` returned from the network.
- `_print_cascade(result)` splits `result["went_out"]` and `result["went_in"]` and prefixes `[-]` / `[+]` — purely a presentation concern.
- `cmd_retract` prints `"{args.node_id} is already OUT"` when `result["changed"]` is empty — again, it reads the network's state, it does not own the token.

So the **CLI is a consumer, not a definer**. Any semantics of `IN`/`OUT` must be traced to `reasons/network.py` (and its `pg.py` twin).

## STALE, MISSING, UNKNOWN

Taken at face value, the searches in `network.py`, `cli.py`, and both test files return **zero matches for `STALE`, `MISSING`, or `UNKNOWN`**. Combined with the docstring's statement that the model is Doyle's binary `IN`/`OUT`, the strongest supported conclusion is:

- **`STALE`, `MISSING`, and `UNKNOWN` are not TMS truth values.** Staleness is handled elsewhere: `reasons/check_stale.py` contains `parse_diff_hunks` (line 251) and analyses a node's underlying source file for changes. That is a *quality* signal, orthogonal to the node's `IN`/`OUT` belief status.
- "Missing" data is not represented as a sentinel truth value; it is handled via absence, `metadata` flags (e.g., `_retracted`), or left undecided by `_compute_truth`.

The caveat from the top applies: since the IN/OUT greps were also reported empty despite visible matches, we cannot fully trust the "zero STALE/MISSING" hit — but the architectural evidence (binary TMS + separate `check_stale.py`) strongly supports it.

## What is missing from the observations

- No file was read showing the body of `_compute_truth` or `_justification_valid` — we only know their signatures and line numbers.
- No constants/enum module for truth values was surfaced, so the exact set of allowed strings is inferred from the three setters in `network.py`.
- The PG implementation (`reasons/pg.py`) was not read; only signatures are known, so equivalence with `network.py` is assumed, not verified.
- The grep results are internally inconsistent with the file bodies and should be re-collected before being cited as evidence.

## Topics to Explore

- [function] `reasons/network.py:_compute_truth` — Read the full body (line 960+) to see exactly how SL/CP justifications resolve to `IN` vs `OUT`, including the `outlist`/`unless` handling.
- [function] `reasons/network.py:_justification_valid` — The per-justification gate that `_compute_truth` depends on; clarifies multi-premise vs `--any` semantics.
- [function] `reasons/pg.py:_compute_truth` — Compare line 3121 with `network.py:960` to confirm the PG backend has not drifted from the SQLite truth model.
- [file] `reasons/check_stale.py` — The actual location where staleness is analyzed, confirming it is not a truth value but a separate source-freshness signal.
- [general] `truth-value-enum-refactor` — Evaluate whether `"IN"`/`"OUT"` should be extracted into a shared constant/enum to prevent network.py ↔ pg.py divergence (no such module exists today).

## Beliefs

- `truth-values-are-string-literals` — Truth values are bare Python strings `"IN"`/`"OUT"` assigned in `reasons/network.py` (`add_node`, `retract`, `assert_node`); there is no enum or constants module.
- `network-compute-truth-is-authority` — `Network._compute_truth` (`reasons/network.py:960`) is the canonical derivation of a justified node's truth value, gated by `_justification_valid` (`reasons/network.py:976`).
- `cli-is-a-consumer-of-truth-values` — `reasons/cli.py` never defines or validates truth tokens; it prints `result['truth_value']` returned from `reasons/api` and splits cascades into `went_in`/`went_out`.
- `pg-mirrors-network-truth-logic` — `reasons/pg.py:3121 _compute_truth` is a separate implementation of the same TMS truth computation, so any change to `network.py`'s semantics must be mirrored there.
- `stale-and-missing-are-not-truth-values` — `STALE`/`MISSING`/`UNKNOWN` do not appear as truth values in the TMS; staleness is analyzed separately in `reasons/check_stale.py`, and the belief model is binary `IN`/`OUT` per Doyle (1979).
