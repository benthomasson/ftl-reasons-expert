---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Audit other module-level mutables (`_cost_tracker`, `_langfuse_handler` at `reasons/llm.py:158`, `_db` at `reasons/mcp_server.py:48/593`) to see whether they follow the same reset discipline.

# Audit: Reset Discipline Across Module-Level Mutables

## Short answer

Only one of the three follows a real reset discipline. `_cost_tracker` has a lock, a dedicated reset function, and a deep-copying snapshot API. `_langfuse_handler` (with its latch flag `_langfuse_checked`) is a one-shot lazy singleton with **no reset path at all**. `_db` is a lazy/eager singleton with **no reset path and no lock**.

The provided grep results are also suspicious — they returned `total_count: 0` for symbols that visibly exist in the source (e.g., `_cost_tracker`, `reset_cost_tracker`, `_db`). That means the grep observations **cannot be used** to confirm or deny call-site/test usage of these mutables.

---

## 1. `_cost_tracker` — full discipline (the reference implementation)

Declared in `reasons/llm.py` alongside `_cost_lock = threading.Lock()`.

Discipline features:

- **Initialized explicitly** as a full dict literal (`calls`, `input_tokens`, `output_tokens`, `total_cost_usd`, `elapsed_seconds`, `by_model`).
- **Every mutation goes through `_record_cost()`**, which acquires `_cost_lock` before `+=` on each field and before lazily adding `by_model[model]`.
- **Every read goes through the lock**: `format_cost_summary()` reads inside `with _cost_lock:`; `get_cost_summary()` acquires the lock and returns `copy.deepcopy(_cost_tracker)`, so external callers cannot accidentally mutate internal state.
- **Reset exists and is complete**: `reset_cost_tracker()` re-assigns every key inside the lock — including clearing `by_model` to `{}`. Nothing is left stale.
- **Re-entry semantics are clean**: after reset, all counters/`by_model` are zero/empty, so `format_cost_summary()` correctly returns `""` on `s["calls"] == 0`.

This is the only mutable in the audit that a test could reset without monkeypatching.

## 2. `_langfuse_handler` + `_langfuse_checked` — no reset discipline

```python
_langfuse_handler = None
_langfuse_checked = False
```

Behavior in `_get_langfuse_handler()`:

1. If `_langfuse_checked` is `True`, return the cached `_langfuse_handler` (which may be `None`).
2. Otherwise set `_langfuse_checked = True` **first**, then optionally return `None` for missing `langfuse` import or missing `LANGFUSE_PUBLIC_KEY`.
3. If both checks pass, construct `LangfuseCallbackHandler()` and store it.

Consequences:

- This is a **one-way latch**, not a cache that can be invalidated. If `LANGFUSE_PUBLIC_KEY` is set *after* the first call (a real scenario in test suites, notebooks, or code that loads `.env` lazily), the handler will never be created for the rest of the process.
- There is **no `_reset_langfuse()`** and no way to force re-evaluation. Worse, `_HAS_LANGFUSE` is fixed at import time, so even removing `_langfuse_checked` would not help if the first import failed.
- No lock: `_langfuse_checked` and `_langfuse_handler` are read/written without `_cost_lock` or any other. Under concurrent first-call it could build two callback handlers, though in practice `llm.invoke()` is per-request and the check is cheap.
- If Langfuse breaks after construction, there's no reset to base state.

Contrast with `_cost_tracker`: same module, but the discipline was not carried over.

## 3. `_db` — partial discipline, no reset

Declared at `reasons/mcp_server.py:48` as `_db: str | None = None`.

Two write paths:

- **Lazy**: `_get_db()` reads `global _db`; if `None`, calls `_find_db()` and stores it. Called from every tool body (`search`, `show`, `explain`, `list_gated`, `export_markdown`, `topics`, …).
- **Eager**: `main()` (line ~591) does `global _db; _db = _find_db()`, so the CLI entry point pins the path before `mcp.run()` starts serving.

What it lacks, compared to `_cost_tracker`:

| Concern | `_cost_tracker` | `_db` |
|---|---|---|
| Explicit reset function | ✅ `reset_cost_tracker()` | ❌ none |
| Lock around mutation | ✅ `_cost_lock` | ❌ none |
| Snapshot returned to caller | ✅ deepcopy | n/a (str is immutable) |
| Re-evaluation on env change | ✅ via reset | ❌ first `_find_db()` wins |
| Eager init in entry point | n/a | ✅ `main()` |

The missing reset matters because `_find_db()` reads both `REASONS_DB` **and** `os.getcwd()` each call. Once `_db` is pinned (either by the first tool call or by `main()`), a subsequent change to `REASONS_DB` or a `chdir` is silently ignored. Because no reset helper exists, any test that imports `reasons.mcp_server` and calls a tool binds the database path for the remainder of the interpreter.

Also note: `_get_db()` is not lock-protected. In CPython the assignment is atomic and idempotent-ish (both callers would resolve the same path), so this is a *correctness non-issue* today but is asymmetric with the llm module's care — an indicator the discipline is module-specific rather than project-wide.

## 4. Cross-module summary

| Mutable | File:line | Reset fn | Lock | Latch-proof |
|---|---|---|---|---|
| `_cost_tracker` | `reasons/llm.py:158` | `reset_cost_tracker()` | `_cost_lock` | yes |
| `_cost_lock` | `reasons/llm.py:~157` | n/a | self | n/a |
| `_langfuse_handler` | `reasons/llm.py:158` | none | none | no — latched by `_langfuse_checked` |
| `_langfuse_checked` | `reasons/llm.py:159` | none | none | no |
| `_db` | `reasons/mcp_server.py:48` | none | none | no — pinned at first resolve or `main()` |

So the answer to *“do they follow the same reset discipline?”* is **no**. `_cost_tracker` is the outlier that has it; the two others have no reset API.

## 5. What's missing from the observations

- The grep observations returned zero matches for `_cost_tracker`, `_db`, `reset_`, etc., despite the source clearly containing them. **Do not trust those greps** until re-run; they likely used a wrong path, wrong glob (`*.py` vs package root), or hit a path-resolution issue.
- `reasons/llm.py` was only returned through line 240 of 327. The remainder (rest of `_invoke_api`, plus likely the public `invoke()`/`get_cost_summary()` caller) is unseen — so we cannot confirm whether `reset_cost_tracker()` is called per-run or only externally.
- No test files for `reasons/llm.py` or `reasons/mcp_server.py` were surfaced, so we cannot verify whether the missing resets on `_langfuse_handler` and `_db` cause existing flakiness.
- No observation of how `main()` is invoked in tests (e.g., `mcp_server.main()` vs. `__main__` guard), which determines whether `_db` is pre-pinned or lazily pinned in test runs.

## Topics to Explore

- [function] `reasons/llm.py:reset_cost_tracker` — Find actual call sites; if none exist, the reset function is dead API and cost totals accumulate for process lifetime.
- [function] `reasons/llm.py:_get_langfuse_handler` — Confirm the latch semantics and whether `LANGFUSE_PUBLIC_KEY` is expected to be set before any LLM call (import-order dependency).
- [function] `reasons/mcp_server.py:_get_db` — Evaluate adding a `_reset_db_for_tests()` alongside `_find_db()` to make tools testable across `REASONS_DB` values.
- [file] `reasons/llm.py` — Lines 240–327 were not observed; verify how `_invoke_api` closes out and whether `_get_langfuse_handler` is called on every invoke.
- [general] `grep-tooling-reliability` — Re-run the greps; zero matches for `_cost_tracker` in a file that literally defines it implies the observation pipeline itself is broken.

## Beliefs

- `cost-tracker-has-explicit-reset-with-lock` — `_cost_tracker` is the only audited mutable reset through a lock-protected function (`reset_cost_tracker()`), which reinitializes every key including `by_model`.
- `cost-summary-returns-deepcopy` — `get_cost_summary()` deep-copies `_cost_tracker` under `_cost_lock`, so callers cannot mutate module state through the returned dict.
- `langfuse-handler-cache-is-latched` — `_langfuse_checked` flips to `True` before any `LANGFUSE_PUBLIC_KEY` check, so a first call made with the env var unset permanently caches `None`.
- `db-global-lacks-reset` — `_db` is written by `_get_db()` (lazy) and `main()` (eager) at `reasons/mcp_server.py:48/591` but has no reset helper, pinning the resolved path for the process lifetime.
- `db-global-is-not-lock-protected` — `_db` assignments are unsynchronized, unlike every mutation of `_cost_tracker`.
