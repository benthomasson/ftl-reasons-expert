---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Function: test_dual_calls_three_times in tests/test_ask.py

# `test_dual_calls_three_times` — Test for dual-mode `ask()`

## Purpose

This is a unit test for `reasons.ask.ask()` when called in **dual mode** (`dual=True, simple=True` with a `sources_db`). Dual mode is a "two-leg + merge" pipeline:

1. **TMS leg** — synthesize an answer from the belief network (TMS = Truth Maintenance System DB).
2. **FTS leg** — synthesize an answer from full-text search over source document chunks.
3. **Merge step** — pass both answers to the LLM a third time to produce a combined answer.

The test's job is to lock in that **contract**: exactly three LLM invocations happen, in that order, and the value returned to the caller is the *third* (merge) response — not either leg's raw output.

## Contract

- **Preconditions**
  - The `db_path` fixture yields a writable path; the test seeds it via CLI (`reasons init`, `reasons add a "Alpha belief"`).
  - The `sources_db` fixture yields a path to a SQLite DB that already contains a `chunks` table plus an `chunks_fts` FTS5 index, seeded with a chunk whose text (`"Doc about alpha topic"` / filename `alpha.md`) will match the query `"alpha"`. This is important: the FTS leg is only meaningful if it actually matches something.
  - `ask(..., dual=True, ...)` requires `sources_db` to be set — `test_dual_without_sources_db_raises` confirms the failure mode is a `ValueError("--dual requires --full-sources")`.
  - `reasons.ask.invoke_model` must be patched; the test does this with `unittest.mock.patch(..., side_effect=mock_invoke)`.
- **Postconditions / invariants asserted**
  - `calls[0] == 3` — exactly three LLM invocations, no more, no fewer.
  - `"Merged" in result` — the return value equals (or contains) the third step's output.
- **Implicit invariants the test relies on (not enforced by types)**
  - The mock must accept the **same signature** that the real `invoke_model` exposes (`prompt, model="claude", timeout=300`); extra kwargs would break the mock.
  - The first call corresponds to the TMS leg, second to FTS, third to merge — but this test doesn't verify prompt contents (that's `test_dual_propagates_natural`'s job). It only verifies the **call count and final result**.
  - The FTS leg is expected to run even though the LLM is mocked. If the code short-circuited when no source chunks matched, it would not reach 3 calls. The fixture is deliberately built to guarantee a match (`alpha` ↔ `"Doc about alpha topic"`, `alpha.md`).
  - The merge step is assumed to run unconditionally after both legs succeed (no timeouts/errors in the mock), and its output is what's returned.

## Parameters

- `self` — bound to `TestAskDual`; not meaningful to the logic.
- `db_path` (fixture) — `str` temp path to the beliefs DB. Used only via `run_cli` for `init` and `add`.
- `sources_db` (fixture) — `str` temp path to a SQLite file with a `chunks` table and an `chunks_fts` FTS5 virtual table rebuilt from `chunks` (`INSERT INTO chunks_fts(chunks_fts) VALUES('rebuild')`). Contains one row: `(1, 'Doc about alpha topic', 'docs', 'alpha.md', NULL)`.

The `mock_invoke` callable signature `(prompt, model="claude", timeout=300)` mirrors what `ask` passes to `reasons.ask.invoke_model`. It uses a mutable singleton list `calls = [0]` (a closure trick — not a module global, so it's safe for concurrent test execution within the same Python process).

## Return Value

- `ask(...)` returns whatever the third `invoke_model` call returns — here `"Merged: alpha is described in both sources."`
- The test asserts on the **substring** `"Merged"` rather than exact equality, which is intentional tolerance so formatting changes to the merge prompt/output don't break the test.
- No exception expected from `ask` here, since the mock never raises.

## Algorithm (step-by-step, as observed by the test)

1. Test setup
   - `run_cli("init", db_path=db_path)` → seed schema in the beliefs DB.
   - `run_cli("add", "a", "Alpha belief", db_path=db_path)` → one belief that will match the query `"alpha"` in the TMS DB.
2. Define `mock_invoke`:
   - Call 1 → `"TMS answer about alpha [a]."`
   - Call 2 → `"FTS answer about alpha [alpha.md]."`
   - Call ≥3 → `"Merged: alpha is described in both sources."`
   - (Returning a distinct string per call lets the test triangulate call ordering via output.)
3. Patch `reasons.ask.invoke_model` with this side-effect within a `with` block.
4. Call `ask("alpha", db_path=..., simple=True, dual=True, sources_db=sources_db)`.
   - `dual=True` triggers the two-leg pipeline.
   - `simple=True` means the belief leg uses the "simple prompt" (no tool-calling loop) — see `build_simple_prompt` and `TestAskSimple`.
5. The code path plausibly does:
   - Build the TMS prompt from the belief DB → `invoke_model(prompt_tms)` → `"TMS answer about alpha [a]."`
   - Build the FTS prompt from `sources_db` (searching `chunks_fts` for `"alpha"`) → `invoke_model(prompt_fts)` → `"FTS answer about alpha [alpha.md]."`
   - Build a merge prompt combining both answers → `invoke_model(prompt_merge)` → `"Merged: alpha is described in both sources."`
6. Assertions:
   - `calls[0] == 3` — verifies each of the three LLM hops was made exactly once.
   - `"Merged" in result` — verifies the caller-visible answer is the merge output, not either leg's.

## Side Effects

- **Filesystem**: Creates/uses three temp SQLite files (beliefs DB, sources DB, FTS index) inside pytest's `tmp_path`.
- **In-process monkey-patching**: `patch("reasons.ask.invoke_model", ...)` replaces the module-level reference for the duration of the `with` block; restored on exit. Any code path that captured `invoke_model` at import time (rather than looking it up as `reasons.ask.invoke_model(...)`) would **not** be patched — so the test implicitly assumes `ask` resolves `invoke_model` through the module namespace at call time.
- **No real subprocess** is spawned by `invoke_model`; the real `claude` CLI is never invoked.
- **`run_cli`** stubs `sys.argv`, `sys.stdout`, `sys.stderr` and calls `reasons.cli.main`, catching `SystemExit` — so no real CLI exit is triggered.

## Error Handling

- This test does **not** exercise error paths. But related tests in the same class/file document them:
  - `ask(dual=True)` without `sources_db` → `ValueError("--dual requires --full-sources")` (see `test_dual_without_sources_db_raises`).
  - If `invoke_model` raises `subprocess.TimeoutExpired` or `RuntimeError`, `ask` is expected to fall back to raw search results rather than propagate (see `TestAskNoBeliefs.test_timeout_after_successful_tool_search_returns_beliefs` and `TestAskWithMockedLLM.test_simple_timeout_returns_beliefs`).
  - `dual` without `simple` and without `sources_db` behaves consistently — the same ValueError.
- **Assumption the type system doesn't enforce**: nothing prevents `dual=True` from being passed with a `sources_db` that has no matching chunks; the fixture sidesteps this by seeding a matching row.

## Usage Patterns

- This is a **pure pytest test function** in class `TestAskDual`; it is not production code.
- Run it in isolation: `pytest tests/test_ask.py::TestAskDual::test_dual_calls_three_times`.
- The `patch(..., side_effect=mock_invoke)` pattern is the standard way to deterministically assert call counts and reconstruct call sequences for a mocked function.
- If you refactor `ask` to change the number of LLM calls in dual mode (e.g., batch TMS+FTS into one prompt, or add a citation-polishing step), this test will fail at `calls[0] == 3` — it acts as a **regression signal** on the dual-mode call graph.
- To change the assertion to exact output, replace `"Merged" in result` with `result == "Merged: alpha is described in both sources."` — but that would be more brittle.

## Dependencies

- `pytest` — fixtures (`tmp_path`, `db_path`, `sources_db`), test discovery.
- `unittest.mock.patch` — replaces `reasons.ask.invoke_model` for the `with` block.
- `reasons.ask.ask` — system under test; `dual=True` is the trigger for the three-call pipeline.
- `reasons.cli.main` — invoked via `run_cli` to seed `db_path`.
- `sqlite3` (through the `sources_db` fixture) — creates `chunks` + `chunks_fts`; the FTS5 extension must be compiled into the Python version under test.
- Module-level import contract: `reasons.ask` must resolve `invoke_model` through its module attribute (tested by `test_dual_propagates_natural` asserting `**Status:**` is not in the first prompt, which confirms the mock actually intercepts).

## Topics to Explore

- [function] `reasons/ask.py:ask` — The actual dual-mode implementation: how it builds the two legs and merge prompt, and how it treats empty results from either leg.
- [file] `tests/test_ask.py` — The sibling tests (`test_dual_without_sources_db_raises`, `test_dual_propagates_natural`) reveal the required preconditions and how `natural=True` propagates to the TMS leg's prompt.
- [function] `reasons/ask.py:build_simple_prompt` — Builds the TMS-leg prompt; useful to understand what the first mocked call receives.
- [function] `reasons/ask.py:_search_source_chunks` — The FTS lookup that feeds the second leg; explains why the fixture had to seed a chunk matching `"alpha"`.
- [general] `dual-mode-vs-simple-mode` — Compare how many LLM calls each mode makes, and under which inputs dual mode short-circuits versus runs all three.

## Beliefs

- `dual-requires-sources-db` — `ask(dual=True)` raises `ValueError("--dual requires --full-sources")` if no `sources_db` is provided.
- `dual-mode-makes-three-llm-calls` — In dual mode with a populated beliefs DB and a matching sources DB, `ask` invokes `invoke_model` exactly once per leg plus once for the merge (three calls total).
- `dual-returns-merge-response` — The value returned by `ask(..., dual=True)` is the third LLM call's output (the merge step), not either leg's response.
- `mock-invoke-signature-matches-invoke-model` — The test's `mock_invoke(prompt, model="claude", timeout=300)` signature must be callable-compatible with however `ask` invokes `reasons.ask.invoke_model`.
- `sources-fixture-provides-matching-chunk` — The `sources_db` fixture seeds `"Doc about alpha topic" / alpha.md` specifically so the `"alpha"` query matches, guaranteeing the FTS leg actually runs and the merge step is reached.
