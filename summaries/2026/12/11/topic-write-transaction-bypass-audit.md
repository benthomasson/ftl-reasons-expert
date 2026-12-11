---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Search for direct `Storage.save` calls or network mutations outside `_with_network`, since those can skip `publish` entirely.

## What this search is for

`pubsub.publish` is the *only* mechanism by which truth-value changes get fanned out to subscribers. In the observations, `publish` has exactly one production caller:

- **`reasons/api.py:158`** — `pubsub.publish(events, db_path)`

And `reasons/pubsub.py:73` documents the invariant explicitly:

> `Called by _with_network.__exit__ after save completes.`

So the delivery pipeline is: `_with_network` block exits → `__exit__` computes before/after diffs → `Storage.save(network)` persists → `pubsub.publish(events, db_path)` fires. If anything writes to SQLite or mutates `Network` state *outside* that context manager, the write lands but subscribers never hear about it.

## What the observations establish

### 1. The save → publish pairing lives in `_with_network.__exit__`

- `reasons/api.py:116` — `def _with_network(db_path: str, write: bool = False):`
- `reasons/api.py:149` — `self.store.save(self.network)` (inside the same context manager class, i.e., `__exit__`)
- `reasons/api.py:158` — `pubsub.publish(events, db_path)` (9 lines later, same method)

This is the only place in the codebase where both calls appear adjacent. No `Storage.save` implementation touches `publish`; the snapshot at `reasons/storage.py` ends right at the start of `def save`, and the comment inside `save` ("extended tags/sources... bypassing the in-memory Network") confirms `Storage` has no subscriber awareness.

### 2. The only production `.save(` call is the paired one

`find_direct_save_calls` returns 32 matches. Of these, **31 are in `tests/`** (e.g., `tests/test_storage.py`, `tests/test_merkle.py`, `tests/test_api.py:109`, `tests/test_cli.py`). The single non-test match is `reasons/api.py:149`, which is *inside* `_with_network.__exit__` and therefore correctly paired with `publish`.

**Implication:** at the level of `.save(` calls, production code is currently clean. Tests deliberately bypass `_with_network` to set up fixtures; subscribers are correctly *not* notified (they haven't subscribed yet).

### 3. The search "definition" step is unreliable

`locate_storage_save_definition` reports `matches: []` for the pattern `class Storage|def save` — but both strings clearly exist in `reasons/storage.py` (line ~152 and ~250 respectively). The tool used here appears to treat the pattern as literal, so `class Storage|def save` never matches. **Any conclusion of the form "Storage.save must not exist" would be wrong** — it exists and is what `reasons/api.py:149` calls.

### 4. Network mutators are the real gap

`reasons/network.py` defines the actual state mutations:

- `Network.add_node` (`reasons/network.py`, ~line 82)
- `Network.retract` (~line 165)
- `Network.assert_node` (~line 192)

Every one of these mutates the in-memory `Network` only. They touch `self.nodes`, `self.log`, and `node.truth_value` — never SQLite, never `pubsub`. Persistence + notification is deferred to `_with_network.__exit__`. This means the *actual* risk isn't `Storage.save` — it's any code path that:

1. Calls `Network.add_node` / `retract` / `assert_node` without wrapping in `_with_network`, **or**
2. Calls `Storage.save` directly (outside the one, paired site).

The `_with_network` hits list in `reasons/api.py` shows 20+ `with _with_network(...) as net:` blocks (lines 230, 253, 336, 451, 487, 527, 594, 662, 765, 777, 803, 953, 1115, 1138, 1162, 1182, 1197, 1209, 1229, 1246, 1264, 1301, 1331, 1372, 1427) — all the public API write paths route through the context manager. So the invariant looks structurally enforced.

## What's missing / what to verify next

The observations are **insufficient for a complete audit** because:

1. **`reasons/cli.py` is not inspected.** It has a `cmd_publish` (`reasons/cli.py:1020`), but no search of CLI code for `add_node`, `retract`, `assert_node`, or `.save(`. CLI commands that mutate via `Network` directly would skip `publish`.
2. **No grep for the mutator names.** Only `.save(` was searched. The strings `add_node(`, `retract(`, `assert_node(` should be scanned and each hit checked for an enclosing `_with_network`.
3. **`_with_network` returns only 30 of 102 matches** in `reasons/api.py`; the other 72 are truncated. Any mutator call in the truncated region deserves a second look.
4. **The `_with_network` body itself isn't shown.** It begins at `reasons/api.py:116` but the implementation (how "before" snapshot is captured, whether a save path can be skipped on `write=False`) isn't in the observations.

## Topics to Explore

- [function] `reasons/api.py:_with_network` — Read the full body to see exactly how before/after snapshots are captured and where the `write=False` guard short-circuits `save`/`publish`.
- [file] `reasons/cli.py` — Search for `add_node(`, `retract(`, `assert_node(`, `.save(`; CLI commands are the likeliest un-audited mutation path.
- [function] `reasons/network.py:add_node` — Confirm it is purely in-memory (no side channel to `pubsub`) so the invariant holds.
- [file] `reasons/storage.py` — Inspect the remainder of `Storage.save` past the returned 260 lines to confirm no post-write `publish` hook exists there.
- [general] `direct-mutator-audit` — Build a CI lint (e.g., an AST walk) that fails if `Network.{add_node,retract,assert_node}` or `Storage.save` appears outside a `_with_network` block in non-test code.

## Beliefs

- `publish-requires-with-network` — `pubsub.publish` is only invoked from `_with_network.__exit__` (`reasons/api.py:158`); any save that bypasses the context manager skips subscriber notification.
- `storage-save-has-no-publication` — `Storage.save` (`reasons/storage.py`) persists state but does not call `pubsub.publish`.
- `network-mutators-are-in-memory-only` — `Network.add_node`, `Network.retract`, and `Network.assert_node` mutate in-memory state without writing SQLite or publishing events.
- `with-network-implements-save-publish-pairing` — The `_with_network` context manager is the single site where `save` and `publish` are coupled (`reasons/api.py:149` then `:158`).
- `test-save-calls-bypass-publish` — All 31 non-production `.save(` calls are in `tests/` and intentionally bypass `publish` for fixture setup.
- `definition-search-pattern-is-literal` — The tool that produced `locate_storage_save_definition` matched `""` against `class Storage|def save`, so pattern-based definition searches must be treated as unreliable and re-run individually.
