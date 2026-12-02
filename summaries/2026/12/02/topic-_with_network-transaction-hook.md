---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Locate the implementation that wraps writes and calls `publish`; this is the only place the ordering invariant can be enforced or violated

## Where the write/publish boundary is

The write wrapper is `_with_network` in `reasons/api.py`. The key evidence is the only production call site of `publish`:

- `reasons/api.py:158` — `pubsub.publish(events, db_path)`

The `publish` implementation itself is passive:

- `reasons/pubsub.py:70` — `def publish(events: list[ChangeEvent], db_path: str) -> None:`

Its docstring explicitly says:

> Called by `_with_network.__exit__` after save completes.

That means `_with_network` is the transaction boundary. It is where the code must:

1. snapshot the network before writes,
2. run the write/propagation,
3. persist via `Storage.save` (`reasons/storage.py:206`),
4. compute final truth-value changes,
5. call `pubsub.publish(events, db_path)` only after the save succeeds.

The ordering invariant therefore lives in `_with_network.__exit__`, not in `pubsub.publish` and not in `Storage.save`. `pubsub.publish` only dispatches the event list it is given; it cannot know whether the write was saved, whether intermediate cascade states leaked, or whether an earlier event list should have been published first.

The important risk is any write path that bypasses `_with_network`: if code mutates the network or calls `Storage.save` directly, `pubsub.publish` will not be called from the observed production call site. Conversely, if `_with_network` calls `publish` before save, during a cascade, or after a failed/rolled-back transaction, the ordering/visibility invariant is violated.

One caveat: the observations confirm the call site at `reasons/api.py:158` and the docstring contract, but they do **not** include the full `_with_network` body. To verify the exact ordering, read `reasons/api.py` around line 158 and search for `_with_network`.

## Topics to Explore

- [function] `reasons/api.py:_with_network` — The wrapper that must snapshot, save, compute changes, and publish; verify the exact `__exit__` order.
- [file] `reasons/api.py` — Read around line 158 to inspect the only `pubsub.publish` call site and surrounding transaction logic.
- [function] `reasons/pubsub.py:compute_changes` — Diffs before/after truth-value snapshots and determines the event list order that `publish` receives.
- [function] `reasons/storage.py:save` — Underlying persistence path; confirm it is not itself a publish point and that all writes flow through `_with_network`.
- [general] `write-transaction-bypass-audit` — Search for direct `Storage.save` calls or network mutations outside `_with_network`, since those can skip `publish` entirely.

## Beliefs

- `with-network-is-publish-boundary` — The only observed production call to `pubsub.publish` is inside `_with_network` at `reasons/api.py:158`.
- `publish-requires-save-completion` — `pubsub.publish` is documented to be called by `_with_network.__exit__` after save completes.
- `pubsub-publish-does-not-enforce-ordering` — `pubsub.publish` only dispatches the provided event list to subscribers; it does not persist state or determine transaction order.
- `storage-save-has-no-observed-publish-call` — No `publish` usage appears in `reasons/storage.py`; `Storage.save` at line 206 is not the pubsub call site.
- `direct-writes-can-bypass-publish` — Any write path that mutates the network without going through `_with_network` will not hit the observed `pubsub.publish` call and can violate event ordering.
