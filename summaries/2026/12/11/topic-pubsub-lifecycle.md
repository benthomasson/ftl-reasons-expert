---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Whether any production path (server, CLI) calls `subscribe`/`unsubscribe`, and whether anything prunes dead subscribers; the current `clear()` is documented only for test teardown.

## Explanation

### Production callers of `subscribe` / `unsubscribe`

There are no observed production call sites for `subscribe` or `unsubscribe`.

- The only definitions are in `reasons/pubsub.py:38` (`subscribe`) and `reasons/pubsub.py:50` (`unsubscribe`).
- The usage scan found `subscribe` / `unsubscribe` calls only in `tests/test_pubsub.py` (for example lines 80, 85, 87, 92, 100, and many integration tests after that).
- `reasons/api.py` imports `pubsub` and uses it, but only for:
  - `pubsub.has_subscribers(db_path)` at `reasons/api.py:139`
  - `pubsub.compute_changes(...)` at `reasons/api.py:155`
  - `pubsub.publish(events, db_path)` at `reasons/api.py:158`
- `reasons_lib/pubsub.py` is only a backwards-compatibility re-export shim.
- The observed `reasons/cli.py` content contains no `subscribe` / `unsubscribe` calls. It is described as thin wrappers around `reasons.api`.
- The observed `reasons/mcp_server.py` content also contains no `subscribe` / `unsubscribe` calls. It calls `api` functions directly.

So, for the CLI and MCP server paths, no subscriber is registered. Because `reasons/api.py:139` only does event snapshot/diff/publish work when `pubsub.has_subscribers(db_path)` is true, normal CLI/MCP use will typically have no pubsub subscribers and therefore no pubsub event delivery unless some external/library code registers one.

Caveat: the observations cannot prove that external consumers of the `reasons` package never call `reasons.pubsub.subscribe`. A long-running server outside this repo could import and subscribe directly. Within the observed repository code, however, only tests call `subscribe` / `unsubscribe`.

### Pruning of dead subscribers

There is no automatic pruning of dead subscribers.

- `unsubscribe` in `reasons/pubsub.py:50` manually removes a callback from the registry and removes the `db_path` key when the list becomes empty.
- `publish` in `reasons/pubsub.py` catches subscriber exceptions and logs them via `logger.exception("pubsub subscriber raised an exception")`, but it does **not** remove the failing subscriber.
- `has_subscribers` only checks list presence; it does not test callback liveness.
- `_subscribers` stores strong references in a `dict[str | None, list[Subscriber]]`.
- `clear()` clears the entire registry, but its docstring says: `"Remove all subscribers. Intended for test teardown."`
- Tests use `clear()` in the autouse `cleanup_subscribers` fixture at `tests/test_pubsub.py:16-18`.
- The pruning-related search found no pubsub dead-subscriber cleanup. The matches are for unrelated systems such as embedding vector pruning (`reasons/embeddings.py:383`) and wiki/output cleanup.

In short: subscribers must be removed explicitly with `unsubscribe` (or globally wiped with `clear()`), and failing/dead subscribers remain registered unless the application does that manually.

## Topics to Explore

- [file] `reasons/api.py` — Confirms where `has_subscribers`, `compute_changes`, and `publish` are called from write transactions and whether write behavior changes when no subscribers exist.
- [file] `reasons/cli.py` — Full 4,468-line CLI should be checked to verify no command path dynamically imports or registers pubsub subscribers outside the observed scan.
- [file] `reasons/mcp_server.py` — Full MCP server should be checked for lifecycle hooks or tool paths that might subscribe callbacks.
- [function] `reasons/pubsub.py:publish` — Error handling logs subscriber exceptions but does not evict failing subscribers; this is the key behavior to revisit if production robustness is required.
- [repo] `reasons` — Search package entrypoints and external embedding patterns to determine whether library consumers are expected to register subscribers directly.

## Beliefs

- `subscribe-unsubscribe-only-called-in-tests` — The only observed call sites of `subscribe` and `unsubscribe` are in `tests/test_pubsub.py`; production modules do not call them.
- `api-publishes-without-subscribing` — `reasons/api.py` uses `pubsub.has_subscribers`, `compute_changes`, and `publish`, but never calls `subscribe` or `unsubscribe`.
- `cli-and-mcp-do-not-register-subscribers` — The observed `reasons/cli.py` and `reasons/mcp_server.py` code contains no `subscribe` or `unsubscribe` calls.
- `publish-logs-but-retains-failing-subscribers` — `pubsub.publish` catches subscriber exceptions and logs them but does not remove the failing subscriber from `_subscribers`.
- `clear-is-documented-for-test-teardown` — `reasons/pubsub.py:clear()` is documented as intended for test teardown and is used by the autouse cleanup fixture in `tests/test_pubsub.py`.
