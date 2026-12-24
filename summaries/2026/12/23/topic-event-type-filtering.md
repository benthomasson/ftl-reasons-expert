---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Determines whether future metadata events should use the same subscriber registry or a separate opt-in channel.

# Metadata Events: Same Registry or Opt-In Channel?

## The short answer first

**This phrase describes an unresolved design decision, not implemented behavior.** Nothing in the observed code "determines" anything about metadata events — no metadata events exist, no opt-in channel exists, and the language ("opt-in", "separate channel", "subscriber registry") returned zero grep matches. What the observations *do* give us is a clear picture of the existing single-channel pubsub system that this decision would modify — and that picture is enough to explain why the choice matters and what each path costs.

One caveat before diving in: the three greps returned zero matches, but so did `grep_subscribe_usages` for the pattern `subscribe` — even though `tests/test_pubsub.py` is saturated with `subscribe()` calls. The grep scope evidently excluded the test suite (and likely the `reasons/` package itself). So the zeros prove absence only from the searched scope, not from the repo.

## What exists today

Both `reasons_lib/pubsub.py` and `reasons_lib/metadata.py` are 3-line backwards-compatibility shims — a docstring plus `from reasons.pubsub import *` / `from reasons.metadata import *`. **The real implementations were never read.** Everything we know about the registry comes from its API surface as exercised by `tests/test_pubsub.py` (347 lines):

- **One registry, one event stream.** `subscribe(callback, db_path=None)`, `unsubscribe`, `clear()`, `has_subscribers()`. Subscribers are either global or scoped to a single database (`test_db_scoped_subscriber`: a subscriber for `"my.db"` receives nothing published to `"other.db"`).
- **One event shape.** `ChangeEvent(type, node_id, old_truth_value, new_truth_value, db_path)`. In *every* observed test, `type == "node_changed"` and the payload is truth-value-centric (`"IN"`/`"OUT"`/`None`).
- **One diff engine.** `compute_changes(before, after, db_path)` diffs two `{node_id: truth_value}` snapshots — it cannot describe metadata changes without a new function.
- **Push-all semantics.** A global subscriber receives *everything* published for every database. There is no topic or type-based filtering.
- **Behavioral guarantees** that any new channel would need to replicate or preserve: empty batches skip all subscribers (`test_publish_empty_list_skipped`); a raising subscriber doesn't block others (`test_subscriber_exception_logged`).
- **The test module's own docstring** (line 1 of `tests/test_pubsub.py`) scopes the contract explicitly: *"Tests for the pubsub interface — truth-value change events."* Today's registry is, de facto, a truth-value-change channel.

The API layer already publishes through it: `api.add_node`, `api.retract_node` (cascading — one event per affected node, `test_retract_cascade_emits_events`), and `api.assert_node` (`test_add_node_emits_event`).

## Why the decision is framed as "opt-in"

**Option A — same registry:** metadata events become new `type` values on `ChangeEvent`. Notably, the `type` field already exists as a discriminator, hinting the original author anticipated multiple event kinds on the same wire. But this silently changes behavior for every existing subscriber. Consumers assert exact batches — `test_add_node_emits_event` expects *exactly one* event after `add_node` — and real consumers (UI refreshes, caches) built on the same assumption would start receiving metadata noise and be forced to filter on `e.type` themselves.

**Option B — separate opt-in channel:** a parallel API (`subscribe_metadata`/`publish_metadata`, or a `channel=` parameter on existing functions). Backward compatible by construction — existing subscribers see exactly what they see today. The cost is duplicating or generalizing real machinery: db-scoping, empty-batch skipping, exception isolation, and the teardown contract — the autouse `cleanup_subscribers` fixture calls `clear()` after every test, so a second registry needs its own teardown or tests will leak subscribers across cases.

Whichever wins, the new public names must survive `from reasons.pubsub import *` in the `reasons_lib/pubsub.py` shim or its backwards-compatibility promise breaks (no underscore prefixes, or extend `__all__`).

## What's missing

The observations cannot tell you *who or what decides this*. The deciding artifact — a docstring in `reasons/pubsub.py`, a comment in `reasons/metadata.py`, an ADR, or an issue — was never retrieved. To actually answer the question, you need the real `reasons/pubsub.py` implementation, the real `reasons.metadata` module, and any design docs or commit history where this phrasing originated.

## Topics to Explore

- [file] `reasons/pubsub.py` — The real implementation behind the 3-line shim; contains the registry internals and, most likely, any recorded decision about channel design.
- [file] `reasons/metadata.py` — The real module behind the `reasons_lib/metadata.py` shim; the natural birthplace of any future metadata events.
- [function] `tests/test_pubsub.py:cleanup_subscribers` — The autouse fixture calling `clear()`; shows the teardown contract any second channel must extend to keep tests isolated.
- [general] `event-type-taxonomy` — Enumerate every `ChangeEvent.type` value used across the codebase to see whether the `type` field already anticipates non-truth-value events.
- [diff] `reasons/pubsub.py` — Git history and blame to find when the registry was extracted from `reasons_lib` and whether any commit message discusses the opt-in question.

## Beliefs

- `reasons-lib-pubsub-reexports-reasons-pubsub` — `reasons_lib/pubsub.py` contains no logic; its active line is `from reasons.pubsub import *`, so all real pubsub behavior lives in `reasons/pubsub.py`.
- `pubsub-registry-is-single-channel` — The subscriber registry handles exactly one event stream (truth-value change events); no code in the observed scope publishes or defines metadata events.
- `changeevent-has-type-discriminator` — `ChangeEvent` carries a `type` field exercised only as `"node_changed"` in tests, making it the natural routing key if metadata events were to share the registry.
- `subscribe-supports-db-scoping` — `subscribe` accepts an optional `db_path`; global subscribers receive events from every database, while scoped subscribers receive only events published to their own database.
- `subscriber-exceptions-are-isolated` — A subscriber that raises during `publish` is logged and does not prevent other subscribers in the same batch from receiving their events.
