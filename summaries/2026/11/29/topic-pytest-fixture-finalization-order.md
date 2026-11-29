---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Learn reverse-order finalization and how scope boundaries affect teardown timing.

# Reverse-Order Finalization and Scope Boundaries

## First: what the observations actually cover

I have to flag a gap up front. The question is about **reverse-order finalization** (LIFO unwinding, `ExitStack`, `addfinalizer`, `atexit`), but the evidence gathered does **not** contain any of those constructs:

- `find_reverse_order_terms` matched 17 lines, and **every one** is a reverse *index* or a reverse *sort*: `reasons/__init__.py:38` (`dependents: set[str] ... # reverse index`), `reasons/network.py:28` ("Rebuild the dependents reverse index"), `reasons/network.py:859` (`for candidate in reversed(node.justifications)`), `reasons/pg.py:1816`, `reasons/api.py:3178` (`reverse = sort == "newest"`). None of these are teardown code.
- There are **zero** matches for `ExitStack`, `AsyncExitStack`, `addfinalizer`, `on_exit`, or `atexit`.
- `find_scope_symbol` returned `count: 0` for a Python symbol named `scope`. All 165 "scope" hits are **domain vocabulary** in the arguments/knowledge-graph code (`reasons/api.py:1486` `def defeat_with_scope(...)`, `reasons/review.py:78` `"scope-mismatch"`) — not lexical/Python scope.

So the real, evidenced surface for this topic is a small set of hand-written context managers plus one unittest-style teardown hook. I'll explain reverse-order finalization through *those*, and mark clearly where I'm extrapolating.

## The actual finalization inventory

| Location | Shape | Notes |
|---|---|---|
| `reasons/mcp_client.py:126` / `:130` | `__enter__` / `__exit__(self, *exc)` | Exception tuple collapsed into `*exc` |
| `reasons/pg.py:118` / `:121` | `__enter__` / `__exit__(self, exc_type, *exc)` | `exc_type` named explicitly, rest swallowed |
| `reasons/api.py:138` / `:146` | `__enter__` / `__exit__(self, exc_type, exc_val, exc_tb)` | Full three-arg protocol |
| `reasons/pubsub.py:73` | docstring: "Called by `_with_network.__exit__` after save completes." | A decorator-based CM is implied |
| `reasons/pubsub.py:122` | `clear_subscribers` — "Intended for test teardown." | Manual teardown, not RAII |
| `tests/test_llm.py:285` | `def teardown_method(self):` | xunit-style per-test finalizer |

The codebase therefore uses **two** finalization mechanisms: the `with` statement protocol (three classes) and pytest/unittest teardown hooks (`teardown_method`). It does *not* use a stack-based registry, which is exactly the thing that makes explicit reverse ordering necessary.

## Reverse order = the `with` statement's natural unwinding

All three of `McpClient`, `PgApi`, and the `reasons/api.py` class follow the same contract. Consider the nesting pattern that shows up throughout `tests/test_pg_dispatch.py` (lines 24–25, 33–34, 227–228, 252–253, 277–278, 302–303, 327–328, 343):

```python
MockPgApi.return_value.__enter__ = MagicMock(return_value=mock_pg)
MockPgApi.return_value.__exit__ = MagicMock(return_value=False)
```

Two things matter here:

1. **`__enter__` returns the object you bind in `as`**, not `self` by default — the tests deliberately make it return `mock_pg`. This is the standard idiom (see `reasons/pg.py:118`, `reasons/api.py:138`) and is what allows `with PgApi(...) as pg:` to hand you a connection-like handle.
2. **`__exit__` returning `False`** means "do not suppress." So if code inside the `with` raises, the exception propagates outward after teardown runs. The tests assert that same semantics for the mocks.

Now the reverse-order rule. If code writes

```python
with PgApi(...) as pg:        # entered 1st
    with McpClient(...) as m: # entered 2nd
        ...
```

then finalization runs `McpClient.__exit__` (`reasons/mcp_client.py:130`) **first**, and `PgApi.__exit__` (`reasons/pg.py:121`) **second** — exact LIFO. And if you use the multi-manager form `with A(), B():`, the exit order is still `B`, then `A`. This is why connection-pool objects are conventionally entered *outermost*: their teardown is the last thing to happen, after all subordinate resources have released.

The three signatures encode progressively more of the protocol:

```python
# reasons/mcp_client.py:130 — keeps nothing
def __exit__(self, *exc): ...

# reasons/pg.py:121 — keeps the type, discards value/traceback
def __exit__(self, exc_type, *exc): ...

# reasons/api.py:146 — keeps everything
def __exit__(self, exc_type, exc_val, exc_tb): ...
```

`reasons/pg.py:121` naming `exc_type` explicitly is the classic signal of an intent to **branch on the exception class** — e.g. "commit on `None`, roll back on `Exception`." `reasons/api.py:146` naming `exc_val`/`exc_tb` is what you need if you want to log or re-raise with context. `reasons/mcp_client.py:130`'s `*exc` is the least informative form.

## Scope boundaries determine teardown timing

"Scope" here means the extent of the `with` block, and each boundary type fires `__exit__` at a different moment:

**Block scope.** `__exit__` runs at the closing `:` of the block — before the next statement after it. Anything the body returns/propagates passes through `__exit__` first. This is the tightest boundary.

**Function scope.** A context manager held in a local and entered manually (`cm.__enter__()`, never `__exit__`) is finalized only when the object is garbage-collected — non-deterministic. The presence of `__enter__`/`__exit__` without any `with` usage in `reasons/` would be a smell; the observations don't show `with` call sites, so this is worth verifying (see Topics).

**Decorator scope.** `reasons/pubsub.py:73` — *"Called by `_with_network.__exit__` after save completes."* — describes an ordering guarantee *inside* a single finalizer. That's the `@contextmanager` shape (the generator's `finally` block is the `__exit__`), and it demonstrates a nested ordering: the outer CM's teardown does `save()` **then** releases the network. If that save were moved after the release, the write would fail. This is the most instructive line in the whole observation set for your question, because it shows ordering *within* teardown, not just between nested managers.

**Fixture / method scope.** `tests/test_llm.py:285` `teardown_method` runs **after** the test method body returns, before the next test. Compare with `reasons/pubsub.py:122` `clear_subscribers`, explicitly documented as "Intended for test teardown" — that is a *manual* finalizer relying on the test author calling it, the opposite of RAII. If a test forgets it, subscriber state leaks across tests. That's the concrete cost of not having a scope boundary.

## What the mocks in the tests teach about teardown timing

Because `tests/test_pg_dispatch.py` replaces `__enter__`/`__exit__` with `MagicMock` (lines 24–25 and 7 more repetitions up to line 343), you can assert **whether and how often** teardown ran:

```python
MockPgApi.return_value.__exit__.assert_called_once()
```

That is the observable side of timing: teardown happened exactly once, at the right moment. If a code path in `reasons/` opened the CM but returned early inside the block, `__exit__` still fires; if it returned *before* the `with` body began, `__exit__` never fires. The mock counts distinguish these.

## Summary of the mechanics

1. **Entry order is source order; exit order is reversed** (LIFO), for both nested `with` and the `with A(), B():` form.
2. **`__exit__`'s return value decides exception suppression** — the test mocks pin this to `False` (`tests/test_pg_dispatch.py:25`).
3. **The signature reveals intent**: bare `*exc` (`reasons/mcp_client.py:130`) can't branch on type; `exc_type, *exc` (`reasons/pg.py:121`) can; `exc_type, exc_val, exc_tb` (`reasons/api.py:146`) can also log/inspect.
4. **Ordering inside a finalizer matters as much as ordering between finalizers** — `reasons/pubsub.py:73` documents save-before-release.
5. **Manual teardown is a scope leak risk** — `reasons/pubsub.py:122` `clear_subscribers` depends on a human calling it.

## What's missing from the observations

To fully answer "reverse-order finalization," I'd need to see:

- The **bodies** of `reasons/api.py:138–160`, `reasons/pg.py:118–130`, `reasons/mcp_client.py:126–140`, and `reasons/pubsub.py:60–80` — specifically whether any `__exit__` returns `True`, and whether `_with_network` is decorated with `@contextmanager`.
- The **call sites** using `with PgApi(...)` / `with McpClient(...)` — to confirm nesting depth and therefore the real LIFO order.
- Whether anything approximates `ExitStack` manually (e.g. a list of cleanup callables iterated with `reversed(...)`). The `reversed()` calls at `reasons/network.py:859` and `reasons/pg.py:1816` are graph/row ordering, not cleanup — but a similar pattern in a `finally` block would be the codebase's home-grown equivalent.

## Topics to Explore

- [file] `reasons/pg.py` — Read `__enter__`/`__exit__` at lines 118–130 to see whether it branches on `exc_type` for commit-vs-rollback, which is the clearest example of teardown contingent on exception scope.
- [file] `reasons/pubsub.py` — The `_with_network` context manager around line 73 and `clear_subscribers` at line 122; the docstring is the only explicit teardown-ordering contract in the repo.
- [function] `reasons/api.py:__exit__` — The only finalizer with the full `(exc_type, exc_val, exc_tb)` signature, so it can inspect and potentially suppress the exception.
- [file] `tests/test_pg_dispatch.py` — Eight repetitions of `__enter__`/`__exit__` mocking (lines 24, 33, 227, 252, 277, 302, 327, 343) reveal how many distinct `with` scopes the PG path has.
- [general] `context-manager-call-sites` — No `with`-statement call sites appear in the observations; grep for them to establish the actual nesting depth and hence the real LIFO teardown order.

## Beliefs

- `no-exitstack-in-repo` — The repository contains no `ExitStack`, `AsyncExitStack`, `addfinalizer`, `on_exit`, or `atexit` occurrences; all finalization is via per-class `__enter__`/`__exit__` or `teardown_method`.
- `api-exit-declares-full-exception-tuple` — `reasons/api.py`'s `__exit__` declares `(exc_type, exc_val, exc_tb)`, giving it access to the exception instance and traceback.
- `pg-exit-discards-value-and-traceback` — `reasons/pg.py:121`'s `__exit__(self, exc_type, *exc)` keeps only the exception type explicit, discarding the value and traceback by convention.
- `mock-exit-returns-false` — Every PG test mock sets `__exit__ = MagicMock(return_value=False)`, so exceptions raised inside a mocked `with` block propagate rather than being suppressed.
- `pubsub-save-precedes-network-teardown` — `reasons/pubsub.py:73` documents that the save completes before `_with_network.__exit__` finishes, an intra-finalizer ordering constraint.
- `clear-subscribers-is-manual-teardown` — `reasons/pubsub.py:122`'s `clear_subscribers` is a manually invoked test-teardown helper, not tied to any scope boundary.
