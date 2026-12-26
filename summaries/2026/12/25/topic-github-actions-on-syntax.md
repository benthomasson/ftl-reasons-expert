---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Understand how nested event keys and filters are evaluated independently.

# Nested Event Keys and Filters: A Reality Check

**Short version: this codebase doesn't have nested event keys or filters.** The event system in `reasons/pubsub.py` uses a flat, single-level registry keyed by `db_path`, and a search for filter logic came back empty. What it *does* have is a form of independent evaluation worth understanding: global and db-scoped subscribers are looked up as two independent branches and merged at publish time — with no deduplication and no content filtering.

## Evidence the premise doesn't hold

Two of the observation searches are the smoking guns:

- `find_filter_logic_in_pubsub` (pattern `"filter"`) — **0 matches**.
- `find_event_key_usage` (pattern `"event_key|event key|subscribe"`) — **0 matches**. (Note: `subscribe` obviously appears in the pubsub files, so this particular search was clearly scoped somewhere other than the pubsub modules — treat its zero count accordingly.)
- The only `"nested"` hits are unrelated to events: `reasons/import_beliefs.py:25` (a comment noting its `key: value` format deliberately has "no nested structures") and `tests/test_check_quotes.py:93–97, 314–317` (tests about nested quotation marks in markdown *prose*).

So there is no hierarchical key scheme like `db.node.field`, and no filter-chain machinery — at least not in the pubsub layer, which is the only event system in these observations.

## What actually exists: a flat, two-branch registry

`reasons/pubsub.py` is the real implementation — `reasons_lib/pubsub.py` is a 3-line `from reasons.pubsub import *` backwards-compatibility shim. Everything lives in one module-level dict (`reasons/pubsub.py:35`):

```python
_subscribers: dict[str | None, list[Subscriber]] = {}
```

One level of keys: `None` (global — receive events from every database) or a `db_path` string (scoped to one database file). `subscribe()` (line 38) does a plain `setdefault(db_path, []).append(callback)` — a flat append, no tree traversal.

## Where independent evaluation *does* happen

The closest real analog to your question is `publish()` (`reasons/pubsub.py:69–85`), which performs **two independent registry lookups and concatenates the results**:

```python
# reasons/pubsub.py:78–79
targets = list(_subscribers.get(None, []))
targets.extend(_subscribers.get(db_path, []))
```

Consequences of this independent-then-merge design:

1. **Both branches always run.** A db-scoped publish reaches global subscribers *and* matching scoped subscribers. `test_global_subscriber` and `test_db_scoped_subscriber` in `tests/test_pubsub.py` pin each branch separately.

2. **Matching is exact string equality, not hierarchical.** `_subscribers.get(db_path)` is a dict lookup — no prefix matching, no wildcards. A subscriber scoped to `"my.db"` gets nothing from `publish(events, "other.db")`, which `test_db_scoped_subscriber` asserts exactly. Nested-key semantics are impossible by construction.

3. **No deduplication.** If the *same* callable is registered once globally and once with `db_path="x.db"`, a publish to `"x.db"` puts it in `targets` twice and it will be invoked twice with the same batch. Each branch is evaluated as if the other didn't exist.

4. **Subscribers are isolated from each other.** The dispatch loop (lines 81–85) wraps each call in `try/except Exception` with `logger.exception(...)`. One subscriber raising doesn't stop the rest — `test_subscriber_exception_logged` proves a good subscriber still receives events after a bad one throws.

5. **No content filtering at dispatch.** Every target receives the *entire* batch. There is no per-subscriber predicate on `node_id`, `type`, or truth values. Any "filtering" is the subscriber's job, client-side, inside its callback.

The same flat/independent pattern appears elsewhere: `has_subscribers()` (lines 60–66) short-circuits over the two branches — check global first, then the db-specific list — meaning `has_subscribers()` with no args returns `False` if *only* scoped subscribers exist. And `compute_changes()` (lines 88–117) diffs the before/after snapshots in two independent loops: one pass over `after` (new/changed nodes, `old_truth_value=None` for new ones), one pass over `before` (deleted nodes, `new_truth_value=None`).

## Events themselves are flat

`ChangeEvent` (lines 19–30) is a frozen dataclass with exactly five fields: `type`, `node_id`, `old_truth_value`, `new_truth_value`, `db_path`. The module docstring is explicit about what's *not* there: no cause, no `cascade_root`, because the `_with_network` hook only sees before/after snapshots. Events ship only after the write transaction commits — intermediate cascade states are never observable. That's why `test_retract_cascade_emits_events` sees one batch containing `a`, `b`, and `c` all flipping IN→OUT, rather than a sequence of per-step events.

## What the observations can't tell us

- Where `publish()` is invoked from — the docstring says `_with_network.__exit__`, but that context manager lives in a file we haven't read.
- The tail of `tests/test_pubsub.py` (only the first 200 of 347 lines were returned); more `TestApiIntegration` cases may exist.
- If some *other* subsystem implements nested keys or filters, nothing here covers it — the greps that would find it returned zero matches within the scopes searched.

## Topics to Explore

- [general] `with-network-hook` — The docstring says `publish()` fires from `_with_network.__exit__` after save; locating that context manager explains event timing (post-commit batching) and why cause/cascade_root metadata is unavailable.
- [file] `tests/test_pubsub.py` — Only the first 200 of 347 lines were read; the remainder of `TestApiIntegration` likely covers additional cascade and integration scenarios beyond retract/assert.
- [general] `subscriber-side-filtering` — Since the pubsub layer delivers full batches with no predicates, explore how consumers select events (by `node_id`, truth value, or type) inside their callbacks, and whether any non-test consumers exist.
- [file] `tests/test_check_quotes.py` — The only "nested" matches in the codebase (lines 93–97, 314–317); confirming they concern nested quotation marks in prose explains why those grep hits were red herrings for this question.
- [general] `reasons-lib-compat-layer` — `reasons_lib/pubsub.py` is a 3-line re-export shim; determine whether the entire `reasons_lib` package is a backwards-compatibility facade over `reasons`.

## Beliefs

- `subscriber-registry-is-flat` — `reasons/pubsub.py` keys its subscriber registry solely by `db_path` or `None`; no nested or hierarchical event keys exist anywhere in the module.
- `publish-merges-registry-branches-without-dedup` — `publish()` independently concatenates the `None`-keyed and `db_path`-keyed subscriber lists, so a callback registered under both keys receives the same batch twice.
- `db-scoping-is-exact-string-match` — db_path routing is exact dict-key equality; `test_db_scoped_subscriber` shows a `"my.db"` subscriber receives zero events from a publish tagged `"other.db"`.
- `subscriber-exceptions-are-isolated` — `publish()` catches and logs each subscriber's exceptions, so every matching subscriber is invoked even after an earlier one raises.
- `pubsub-layer-has-no-event-filters` — No filter mechanism exists in the pubsub layer; subscribers always receive the full event batch and must filter client-side.
