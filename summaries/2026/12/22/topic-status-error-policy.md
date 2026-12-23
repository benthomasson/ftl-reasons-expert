---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Define and test raise vs skip vs fall-through behavior for missing and unknown statuses.

# Raise vs Skip vs Fall-Through for Missing and Unknown Statuses

## The short version

**The observations are insufficient to describe this as implemented behavior — and the evidence suggests it may not exist yet.** All four targeted searches came back empty:

| Observation | Pattern | Result |
|---|---|---|
| `grep_status_in_lib` | `status` | 0 matches |
| `grep_status_in_tests` | `status` | 0 matches |
| `grep_unknown_missing_handling` | `unknown\|missing` | 0 matches |
| `grep_skip_fallthrough_behavior` | `skip\|fall.?through` | 0 matches |

The task title — "**Define and test** raise vs skip vs fall-through behavior" — reads like an open work item: a policy that must be decided and then pinned down with tests. Nothing gathered shows the policy has been decided, written, or tested.

## The observations are internally inconsistent — treat the zero counts cautiously

Two red flags before trusting those greps:

1. **CLAUDE.md documents a `status` subcommand** (Commands block, ≈line 60 of 99: `uv run reasons status` — "show all nodes"). If `reasons/cli.py` had been scanned, the literal string `status` would almost certainly match. A zero count implies the real package wasn't covered.
2. **The file reads hit the shim package, not the real one.** `read_import_beliefs` returned `reasons_lib/import_beliefs.py` — a 3-line backwards-compat shim whose only code line (line 2 of 3) is `from reasons.import_beliefs import *` — rather than `reasons/import_beliefs.py`, where the actual parser lives. `read_verify` likewise returned the `reasons_lib/verify.py` shim. If the greps were scoped the same way, zero matches are exactly what a directory of 3-line re-export files produces — and say nothing about the implementation.

There's also a structural discrepancy: `reasons_lib/verify.py` re-exports `reasons.verify`, but **no `verify.py` appears in CLAUDE.md's Project Structure listing** (≈lines 23–34). Similarly, `tests/test_import_json.py` exists and the CLI documents `reasons import-json network.json` ("lossless"), yet no JSON-import module is listed. CLAUDE.md's map is unreliable in both directions: it omits modules that must exist, and (possibly) points at ones that don't.

## Interpreting "status" in this codebase

Here, "status" almost certainly means **node truth status** — the IN/OUT truth value at the core of Doyle's TMS — not a workflow enum:

- CLAUDE.md, Key Concepts (≈line 8): "**Node**: A belief with a truth value (IN or OUT)"
- CLAUDE.md, Design Decisions (≈line 93): "**No STALE status — uses IN/OUT only; staleness triggers retraction**" — the project *deliberately* rejected a richer status vocabulary.

So the topic means: **what happens when a node's truth status is absent (missing) or holds a value outside {IN, OUT} (unknown)**, most plausibly at the data boundaries — `reasons/import_beliefs.py` (beliefs.md parsing), JSON import (backed by `tests/test_import_json.py`), `reasons/storage.py` (SQLite round-trips), and `reasons/api.py` (the layer both CLI and LangGraph sit on). None of those files' contents were captured.

## What the design implies the answer should be

- **Fall-through (defaulting):** The system already has one: a node with no justifications is a premise and **IN by default** (Key Concepts, ≈line 9). And since statuses are *derived* data — `uv run reasons propagate` "recompute[s] all truth values" — a corrupt stored status is recoverable by recomputation. A missing status with no justifications naturally falls through to premise → IN.
- **Raise (fail fast):** At an import boundary, external data seeds the network; an unrecognized status token is a caller error worth rejecting rather than silently ingesting. Note the layering question: `api.py` is documented as returning "dicts, for CLI + LangGraph" (Project Structure, ≈line 26), which favors errors-as-values (`{"error": ...}`) over exceptions at the API boundary — a parser-level `ValueError` would presumably be converted there. That's a hypothesis, not an observation.
- **Skip:** Tolerating malformed lines (markdown import of messy files) is a legitimate option, but silently dropping beliefs is dangerous in a system whose entire purpose is tracking what you believe and why.

## The test matrix this task is asking for

Given `tests/conftest.py` imports `os`, `uuid`, and `pytest` (consistent with per-test temporary SQLite files), the tests would follow that pattern:

| Input | Boundary | Raise | Skip | Fall-through |
|---|---|---|---|---|
| Node JSON with no status field | import-json | reject import | omit node | default to premise (IN) |
| Node JSON with `status: "MAYBE"` | import-json | error dict / `ValueError` | skip + warn | recompute |
| beliefs.md line with unknown status token | import_beliefs | parse error | skip line | treat as premise |
| SQLite row with corrupt status | storage | integrity error | skip row | recompute via `propagate` |

## What's missing to answer definitively

1. Contents of the real modules: `reasons/import_beliefs.py`, `reasons/api.py`, `reasons/storage.py`, `reasons/cli.py`, and `reasons/__init__.py` (where the Node dataclass and its truth-value field live).
2. Contents of `tests/test_import_beliefs.py`, `tests/test_import_json.py`, `tests/test_api.py` — the closest existing tests; they'd reveal current conventions (`pytest.raises` vs. asserting on error dicts).
3. Confirmation of grep scope — whether "in_lib" covered `reasons/` or only `reasons_lib/`.
4. Whether `reasons/verify.py` and the JSON-import implementation actually exist, since both are referenced but unlisted.
5. Any documented error-handling convention — CLAUDE.md has none; the raise-vs-return contract must be inferred from code.

## Topics to Explore

- [file] `reasons/import_beliefs.py` — The real markdown parser (observations only read the 3-line `reasons_lib/` shim); the first place an unknown status token from beliefs.md is encountered, and where raise/skip/fall-through must be decided.
- [file] `reasons/api.py` — Documented as returning dicts for the CLI and LangGraph; determines whether "raise" is idiomatic at the API boundary or whether errors must be captured as dict values.
- [file] `tests/test_import_json.py` — The JSON round-trip tests; the natural home for missing/unknown status-field tests and the best window into existing error-handling conventions.
- [file] `reasons_lib/verify.py` — A shim re-exporting `reasons.verify`, a module absent from CLAUDE.md's structure listing; resolving whether it's dangling or undocumented calibrates how much to trust the other observations.
- [general] `in-out-status-model` — Doyle's TMS semantics: truth is strictly IN/OUT, premises are IN by default, and CLAUDE.md's explicit rejection of a STALE status explains why "status" is a near-absent concept in this codebase.

## Beliefs

- `node-status-domain-is-in-out-only` — The reasons system models node truth status exclusively as IN or OUT; a STALE status was deliberately rejected, with staleness handled by retraction instead (CLAUDE.md, Design Decisions, ≈line 93).
- `premise-defaults-to-in` — A node with no justifications is a premise and is IN by default, which is the system's existing fall-through-to-default semantic for a missing status (CLAUDE.md, Key Concepts).
- `api-returns-dicts` — `reasons/api.py` is a functional API that returns dicts and backs both the CLI and LangGraph layers (CLAUDE.md, Project Structure, ≈line 26).
- `status-grep-zero-matches-contradicts-cli-docs` — Greps for "status" returned zero matches in library and tests even though CLAUDE.md documents a `reasons status` subcommand, indicating the greps likely scanned only the `reasons_lib/` shims rather than the real `reasons/` package.
- `verify-shim-targets-unlisted-module` — `reasons_lib/verify.py` re-exports `reasons.verify`, a module that does not appear in CLAUDE.md's Project Structure listing, so either the documentation is stale or the shim is dangling.
