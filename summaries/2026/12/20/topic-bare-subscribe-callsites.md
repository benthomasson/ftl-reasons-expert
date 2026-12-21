---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Search for `subscribe(` and imports from `reasons.pubsub` or `reasons_lib.pubsub` to catch direct-import call sites.

# Why this search exists

The pubsub module keeps its subscriber registry in **module-level global state** — the `_subscribers` dict just above the `subscribe` definition at `reasons/pubsub.py:38`:

```python
_subscribers: dict[str | None, list[Subscriber]] = {}
```

That registry is reachable through **two import paths**: the canonical `reasons.pubsub` and the legacy shim `reasons_lib/pubsub.py`. Before renaming `subscribe`, changing its signature, deleting the shim, or converting the registry to per-instance state, you need a complete inventory of every place that (a) *calls* `subscribe(` and (b) *binds names from* either pubsub module.

The two patterns cover complementary blind spots:

- A bare `subscribe(...)` call is decoupled from its import (`from reasons.pubsub import subscribe` at the top of the file), so the call pattern finds call sites the import pattern cannot.
- The import pattern catches modules that bind pubsub names even if they don't call them on the searched pattern, or call them under an alias.

"Direct-import call site" here means a bare `subscribe(...)` call made possible by a direct `from reasons.pubsub import subscribe` — as opposed to a qualified `pubsub.subscribe(...)` call through a module reference.

# What the searches found

**One definition.** `subscribe` is defined exactly once, at `reasons/pubsub.py:38`: `def subscribe(callback: Subscriber, db_path: str | None = None) -> None:`. The shim at `reasons_lib/pubsub.py:2` is `from reasons.pubsub import *` — not a second definition, but a re-binding of the *same function objects*. Subscribing through either path therefore mutates the same `_subscribers` dict. (Note also: `reasons/pubsub.py` has no `__all__`, so the wildcard re-export leaks incidental names like `logging`, `dataclass`, and `Callable` into `reasons_lib.pubsub`.)

**30 regex matches, but only 26 real calls.** The pattern `subscribe\s*\(` has a known flaw: `unsubscribe(` contains the substring `subscribe(`. Discounting the false positives — `def unsubscribe` at `reasons/pubsub.py:50`, `def test_unsubscribe` at `tests/test_pubsub.py:83`, `unsubscribe(cb)` at `tests/test_pubsub.py:87` — and the `def subscribe(` definition itself, there are **26 genuine calls, every single one in `tests/test_pubsub.py`**. Three pass the `db_path` keyword (lines 100, 115, 299); the rest register global (`db_path=None`) subscribers.

**Only two direct importers.** `tests/test_pubsub.py:6` imports the full public surface (`ChangeEvent`, `clear`, `compute_changes`, `has_subscribers`, `publish`, `subscribe`, `unsubscribe`) from `reasons.pubsub`, and `reasons_lib/pubsub.py:2` is the wildcard shim itself. Strikingly, **nothing in the repo imports from `reasons_lib.pubsub`** — the legacy path has zero internal consumers.

**What the first two searches missed — and why the third was needed.** `reasons/api.py` is the only production consumer of pubsub, and both regexes whiff on it:

- `reasons/api.py:23` uses `from . import pubsub` — a *relative* import, invisible to the `(from|import)\s+(reasons|reasons_lib)\.pubsub` pattern.
- Lines 139, 155, and 158 make *qualified* calls — `pubsub.has_subscribers(...)`, `pubsub.compute_changes(...)`, `pubsub.publish(...)` — invisible to the `subscribe(` pattern.

Only the broad `pubsub` search caught it. This is the triangulation payoff: **api.py sits on the publishing side and never subscribes.**

# What this tells you

1. **The subscriber side has no production callers.** `subscribe` is an extension point exercised only by the test suite (e.g., `test_add_node_emits_event` at `tests/test_pubsub.py:159`, `test_retract_cascade_emits_events`, `test_assert_emits_events`). A signature change to `subscribe(callback, db_path=None)` has an in-repo blast radius of exactly one file.
2. **The registry is process-global and shared across import paths.** That's why the tests need the autouse `cleanup_subscribers` fixture (top of `tests/test_pubsub.py`) calling `clear()` after every test — otherwise subscribers leak between tests. It also means you can't isolate yourself by importing through `reasons_lib.pubsub`; both paths hit the same dict.
3. **The shim is a deprecation candidate internally**, but repo searches cannot see external consumers, so removing `reasons_lib/pubsub.py` is a public-API decision, not a refactor decision.

# Gaps in the observations

- `tests/test_pubsub.py` is 347 lines but only the first 200 were returned, so context for the call sites at lines 222–339 (e.g., `subscribe(bad_sub)` at 251, `subscribe(check_db)` at 266, the paired global/scoped subscriptions at 298–299) is missing.
- No data on `reasons/__init__.py` or `reasons_lib/__init__.py`. If either re-exports pubsub names via a relative import, that's a third import path both regexes would miss.
- Aliased imports (`from reasons.pubsub import subscribe as register`) would evade both patterns.
- `_with_network` in `reasons/api.py` — the hook the pubsub docstring says invokes `publish` after save — was never read; the publish trigger mechanics are inferred from docstrings and api.py lines 139–158 only.

## Topics to Explore

- [file] `reasons/api.py` — The only production consumer of pubsub; shows the publishing side (`has_subscribers`/`compute_changes`/`publish` at lines 139–158) embedded in the write-transaction path.
- [file] `tests/test_pubsub.py` — Lines 200–347 weren't in the observations; the remaining integration tests (scoped subscribers, error paths, the `check_db` test at line 266) complete the picture of subscriber behavior.
- [function] `reasons/pubsub.py:publish` — Dispatch semantics: fan-out to global plus db-scoped subscribers, the empty-list short-circuit, and exception isolation via `logger.exception` at line 86.
- [general] `shim-deprecation-policy` — `reasons_lib.pubsub` has zero internal importers; deciding whether it can be removed requires checking external consumers and the package's public-API promises.
- [general] `module-level-registry-tradeoffs` — The global `_subscribers` dict vs. per-database or instance-based registries; drives test isolation (the autouse `clear()` fixture) and any future multi-database concurrency work.

## Beliefs

- `subscribe-has-single-definition` — `subscribe` is defined exactly once, at `reasons/pubsub.py:38`; `reasons_lib/pubsub.py:2` merely re-exports it via wildcard import.
- `production-code-never-subscribes` — All 26 genuine `subscribe(` call sites live in `tests/test_pubsub.py`; `reasons/api.py` only calls `pubsub.has_subscribers`, `pubsub.compute_changes`, and `pubsub.publish`.
- `subscribe-pattern-matches-unsubscribe` — The regex `subscribe\s*\(` produces false positives on `unsubscribe(` at `reasons/pubsub.py:50` and `tests/test_pubsub.py:83` and `:87`.
- `relative-import-evades-import-regex` — The direct-import pattern `(from|import)\s+(reasons|reasons_lib)\.pubsub` misses `from . import pubsub` at `reasons/api.py:23`, which is why the broader `pubsub` search was required.
- `dual-import-paths-share-registry` — Importing `subscribe` from either `reasons.pubsub` or `reasons_lib.pubsub` mutates the same module-level `_subscribers` dict, because the shim re-binds the same function objects.
