---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Decide whether to document non-thread-safety, add external locking, or redesign the registry.

# Decision: Document non-thread-safety first; add external locking only if concurrent access is real; do not redesign yet

## Bottom line

The observations do **not** identify an actual runtime `Registry` class: `find_registry_symbol` returns `count: 0`. Most `registry` matches are the belief-registry Markdown format (`reasons/export_markdown.py:32`, `reasons/api.py:1966`, `reasons/cli.py:3595`) or tests around belief imports/exports. The only test-level runtime registry reference is `TestSubscriberRegistry` in `tests/test_pubsub.py:76`, but no implementation was observed.

For the observable shared-state code—`Storage` and `Network`—there is no visible locking, and the only observed `threading.Lock` is the LLM cost lock in `reasons/llm.py:57`. `Storage.__init__` creates a single `sqlite3.connect(...)` connection, and `Storage.save()` rewrites tables inside `with self.conn:`. That transaction protects the database write sequence, but it does **not** make the in-memory `Network` or a shared `Storage` object thread-safe.

So the safest engineering decision is:

1. **Document non-thread-safety now** for `Storage`/`Network` and any discovered registry.
2. **Add external locking at the owning boundary if** multiple threads/processes are expected to access the same instance.
3. **Redesign only if** concurrent mutation is a first-class product requirement, not just an accidental access pattern.

## Why not redesign now?

A redesign is expensive and should be justified by actual concurrency requirements. The evidence does not show that:

- `Storage` is shared across threads in tests: `tests/test_storage.py` is entirely single-threaded round-trip testing.
- `Network` has locking or concurrency tests in the observed code.
- The `registry` references are mostly import/export terminology, not a concurrent in-memory component.
- Threading exists in `reasons/mcp_client.py` for a background asyncio loop and in `reasons/llm.py` for `_cost_lock`, but neither proves shared `Storage`/`Network` access.

Without evidence that concurrent access is intentional, redesigning the registry/storage layer would be speculative.

## When to choose each option

| Option | Appropriate when | Fit with observations | Recommendation |
|---|---|---|---|
| Document non-thread-safety | No evidence of shared multi-threaded access; callers use one instance per thread/request | High: no locks in `Storage`, single-threaded storage tests, no `Registry` definition | Do this first |
| Add external locking | Multi-threaded callers exist, but registry/storage internals do not need a redesign | Medium: possible if API/MCP server serves concurrent requests | Add a lock around the owning service boundary if needed |
| Redesign registry/storage | Concurrent mutation is a core requirement; many writers must share one in-memory registry | Low: no observed concurrent use or registry implementation | Do not do yet |

## What “external locking” should look like

Do **not** just wrap individual `Storage.save()` calls if callers do `load()` → mutate `Network` → `save()`. That leaves a race window. Lock the whole unit of work:

```python
with storage_lock:
    network = storage.load()
    # mutate network
    storage.save(network)
```

Also note that `Storage.save()` in `reasons/storage.py` clears and rewrites `nodes`, `justifications`, `nogoods`, `network_meta`, etc. inside `with self.conn:`. SQLite WAL and transactions can serialize database writes, but they cannot prevent two threads from mutating the same in-memory `Network` or interleaving load-modify-save sequences.

## What to document

For `Storage` and `Network`, document something like:

- `Storage` is not thread-safe unless callers provide external serialization.
- A single `sqlite3.Connection` is owned by `Storage.__init__`; do not share one `Storage` instance across threads without a lock or per-thread connections.
- `Network` mutation is not synchronized; propagate/retract/assert operations must not run concurrently on the same `Network`.
- Export/import of the belief registry (`reasons/export_markdown.py:32`, `reasons/api.py:1966`, `reasons/cli.py:3595`) is a file/format operation, not a thread-safe in-memory registry service.

## Missing information

The observations are insufficient to decide about a true `Registry` implementation because none is defined. To decide specifically about `SubscriberRegistry`, inspect `tests/test_pubsub.py:76` and the corresponding production implementation. Also inspect whether `reasons/api.py` or `reasons/mcp_server.py` constructs one `Storage`/`Network` per request or shares a singleton across threads.

## Topics to Explore

- [file] `reasons/storage.py` — `Storage` owns one SQLite connection and rewrites state in `save()`; confirm thread-affinity and transaction boundaries.
- [function] `reasons/storage.py:Storage.save` — Multi-step clear/rewrite transaction; check whether callers can interleave load-modify-save.
- [file] `tests/test_pubsub.py` — Contains `TestSubscriberRegistry`; locate the implementation and determine what “registry” means there.
- [file] `reasons/api.py` — API entry points may serve concurrent requests; inspect whether `Storage`/`Network` instances are shared.
- [file] `reasons/mcp_server.py` — MCP server handlers may be invoked concurrently; check for shared mutable state.

## Beliefs

- `no-registry-symbol-defined` — Searching for `Registry` found zero definitions in the observed codebase.
- `belief-registry-references-are-format-labels` — Observed `registry` matches in `reasons/export_markdown.py:32`, `reasons/api.py:1966`, and `reasons/cli.py:3595` refer to the beliefs Markdown import/export format, not a runtime registry class.
- `storage-owns-single-sqlite-connection` — `Storage.__init__` in `reasons/storage.py` creates one `sqlite3.connect(...)` connection and no storage-level lock is visible.
- `storage-save-uses-transaction-but-not-network-lock` — `Storage.save()` rewrites tables inside `with self.conn:`, which protects the SQL write sequence but not shared in-memory `Network` mutation.
- `observed-threading-lock-only-in-llm-cost-tracking` — The only observed `threading.Lock` is `_cost_lock` in `reasons/llm.py:57`; no locking appears in `Storage` or a registry implementation.
