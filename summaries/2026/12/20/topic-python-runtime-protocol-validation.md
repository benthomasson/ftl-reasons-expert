---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Explore `typing.Protocol`, `@runtime_checkable`, and why Python runtime protocol checks do not validate signatures.

# `typing.Protocol`, `@runtime_checkable`, and why runtime checks don't validate signatures

> Line numbers below are 1-based, counted from the returned excerpts (the tool reports `start_line: 0`), so expect ±1.

## What the searches found — and one reliability caveat

All four pattern searches came back empty:

| Search | Pattern | Matches |
|---|---|---|
| `find_runtime_checkable_usages` | `runtime_checkable` | 0 |
| `find_protocol_class_definitions` | `class \w+\((\w+\.)*Protocol[^)]*\)` | 0 |
| `find_isinstance_runtime_checks` | `isinstance\(` | 0 |
| `find_protocol_references_in_tests` | `Protocol\|runtime_checkable` | 0 |

Taken at face value: this codebase uses no protocols and no runtime type checks. But one result contradicts the visible code — `find_isinstance_runtime_checks` reports zero `isinstance\(` matches, yet `reasons/llm.py:_parse_cli_json` plainly contains `if not isinstance(data, dict): return output` (≈ line 133). So either the grep corpus didn't include `reasons/llm.py`, or the search tooling is unreliable. Treat every "0 matches" above as *"not found in whatever scope was searched"*, not *"absent from the repo."*

That caveat aside, the three module excerpts are a surprisingly good lens for this topic, because `reasons/pubsub.py` contains a textbook "should this be a Protocol?" situation.

## `typing.Protocol` in one minute

`Protocol` (PEP 544, Python 3.8) gives you **structural subtyping**: an interface defined by *shape*, not by inheritance. Compare with `abc.ABC`, which is *nominal* — you must explicitly subclass it.

```python
from typing import Protocol

class Subscriber(Protocol):
    def __call__(self, events: list[ChangeEvent]) -> None: ...
```

Any object whose `__call__` *matches that signature* satisfies `Subscriber` — no inheritance, no registration. The crucial part: **"matches that signature" is only ever verified by a static checker** (mypy/pyright), which compares parameter names, kinds, defaults, and types under variance rules. The CPython interpreter ignores all of it.

## `@runtime_checkable`: what it turns on

By default, protocols are static-only:

```python
isinstance(sub, Subscriber)   # TypeError: Instance and class checks can only
                              # be used with @runtime_checkable protocols
```

Decorating the protocol with `@runtime_checkable` enables `isinstance()` and `issubclass()` against it — with two famous gotchas:

- `issubclass()` raises `TypeError` if the protocol has **non-method members** (data attributes).
- Both checks verify only **member presence**.

## What the runtime check actually does — and why it stops at names

The implementation is essentially a `hasattr` loop: the protocol's metaclass probes whether each member *name* defined in the protocol body exists on the instance. That is the entire check. Signatures, arity, and types are never compared. Concretely:

```python
@runtime_checkable
class Handler(Protocol):
    def handle(self, events: list[ChangeEvent]) -> None: ...

class Broken:
    def handle(self, completely, different, args): ...   # incompatible signature

isinstance(Broken(), Handler)   # True — "handle" exists; nothing else is checked
issubclass(Broken, Handler)     # True — also signature-blind
```

Why Python stops at names:

1. **Type erasure.** Even if the runtime wanted to compare annotations, it can't evaluate them. `isinstance(events, list[ChangeEvent])` itself raises `TypeError` — parameterized generics can't be checked at runtime because values don't carry their declared element types. Annotations may also be strings (`from __future__ import annotations`) or absent.
2. **Compatibility isn't equality.** A *correct* signature check isn't string/shape equality: parameters may be renamed (positional-only), extra optional parameters are fine, parameters may accept supertypes (contravariance) and returns may be subtypes (covariance). Implementing that relation correctly means implementing a type checker — mypy's job, not `isinstance`'s.
3. **Cost.** `inspect.signature()` builds objects by parsing code objects — far too slow for a check people put in hot paths. A `hasattr` loop is the cheap, approximate compromise.
4. **Deliberate scope.** PEP 544 explicitly positions runtime checks as a coarse duck-typing gate ("does this plugin look like a Handler?"), with precise verification left to static analysis. The `typing` docs say it outright: `runtime_checkable()` checks only the presence of required members, not their type signatures.

## The same problem, solved without protocols, in this codebase

### `reasons/pubsub.py` — call-time checking (EAFP)

The module types its extension point with a plain alias (≈ line 33):

```python
Subscriber = Callable[[list[ChangeEvent]], None]
```

`subscribe()` (≈ line 38) appends the callback with **zero validation**. The contract is enforced *at dispatch*: `publish()` (≈ line 69) calls each subscriber inside `try/except Exception` (≈ lines 81–85), logging failures with `logger.exception("pubsub subscriber raised an exception")` and continuing — the docstring (≈ line 73) promises "Exceptions in subscribers are logged but do not propagate."

Now suppose the team refactored to a `@runtime_checkable` protocol. Because the protocol's only member is `__call__`, an `isinstance` gate in `subscribe()` would degenerate to "is it callable-ish": `lambda: None` passes, `(lambda a, b: None)` passes, and both explode at first `publish()`. The signature `Callable[[list[ChangeEvent]], None]` simply doesn't exist at runtime. The module's existing call-and-catch is *more* informative than a presence check would be — which is likely why nobody bothered. (Note also `clear()` at ≈ line 120, "Intended for test teardown" — tests exercise this module, yet the test grep found no Protocol references, consistent with duck-typed test doubles.)

### `reasons/llm.py` — nominal `isinstance` where it *is* complete

The one visible runtime type check, `isinstance(data, dict)` in `_parse_cli_json` (≈ line 133), works against a **concrete class**, so the check is complete — dict-ness is a real runtime fact. That's the contrast case: protocols can't be checked completely because a protocol is a *shape*, and shapes live only in annotations. The optional-dependency seams (try/except ImportError + `None` sentinels + `_HAS_LANGCHAIN_ANTHROPIC` / `_HAS_LANGFUSE` / `_HAS_OPENAI` flags, ≈ lines 20–46) and the prefix dispatch in `resolve_model_cmd` (≈ line 170, deferring `api:` / `vertex:` to the unobserved `_invoke_api`) are exactly where a provider `Protocol` would normally appear — but here the "interface" is a naming convention, checked by nothing until a call fails.

### `reasons/storage.py` — presence-only checking as a house idiom

`_init_schema` (≈ line 158) decides migrations from **column names** in `PRAGMA table_info` output (`if "source_url" not in cols`, ≈ line 167) and never validates column *types*. The FTS check (`tokenize='{FTS_TOKENIZE}'` substring match against `sqlite_master` SQL) is presence-of-substring, not semantic equivalence. It's the SQL twin of a runtime protocol check: names yes, shapes no.

**Division of labor, summarized:**

| Mechanism | Enforced by | What it verifies |
|---|---|---|
| `Protocol` structural subtyping | static checker (mypy/pyright) | full signatures + types |
| `@runtime_checkable` `isinstance` | interpreter | member *names* exist |
| call-and-catch (`pubsub.publish`) | interpreter, at dispatch | actual behavior, once, late |

## What the observations can't tell us

- **Search reliability.** The `isinstance` discrepancy means all zero-counts are suspect. The greps need re-running with a verified corpus.
- **Unseen code.** `reasons/llm.py` lines 200–327 (including `_invoke_api` and the main call path), `reasons/storage.py` lines 200–516, and every other module (`network.py`, `metadata.py`, `embeddings.py`, the `api` module implied by a storage.py comment).
- **Whether a static checker exists** (mypy/pyright config, `py.typed`, CI). This is decisive: without one, adopting `Protocol` in this repo would be inert documentation — its only enforcement channel is static.

## Topics to Explore

- [function] `reasons/pubsub.py:publish` — The `try/except Exception` around `subscriber(events)` (≈ lines 81–85) is the module's only runtime enforcement of the subscriber contract; study it to see why presence-only `isinstance` gates would add almost nothing here.
- [file] `reasons/pubsub.py` — The `Subscriber = Callable[[list[ChangeEvent]], None]` alias (≈ line 33) is the natural insertion point for a `typing.Protocol`; sketch the refactor and compare what static vs. runtime checks would (and wouldn't) catch.
- [function] `reasons/llm.py:_invoke_api` — Referenced in `resolve_model_cmd`'s docstring (≈ line 179) but outside the excerpt; the API-provider path is where a provider `Protocol` would most plausibly live.
- [repo] `reasons/` — Manually re-search for `isinstance(`, `Protocol`, and `runtime_checkable`: the automated search reported zero `isinstance` matches despite one being visible in the `llm.py` excerpt, so the corpus needs verification.
- [general] `static-type-checking-setup` — Whether mypy/pyright runs on this repo (config files, `py.typed`, CI): Protocol signature enforcement is static-only, so the value of adopting protocols depends entirely on a configured checker.

## Beliefs

- `pubsub-subscriber-is-alias-not-protocol` — `reasons/pubsub.py` defines `Subscriber` as a `Callable[[list[ChangeEvent]], None]` type alias (≈ line 33), not a `typing.Protocol`, so neither static structural checks nor runtime protocol checks apply to subscribers.
- `publish-catches-subscriber-exceptions-at-dispatch` — `reasons/pubsub.py:publish` invokes each subscriber inside `try/except Exception` (≈ lines 81–85) and logs via `logger.exception`, so an incompatible subscriber signature surfaces only at first dispatch and never blocks other subscribers.
- `llm-parser-has-isinstance-dict-guard` — `reasons/llm.py:_parse_cli_json` guards parsed JSON with `isinstance(data, dict)` (≈ line 133) and falls back to returning raw output — the only runtime type check visible in the excerpts, contradicting the zero-match `isinstance` search result.
- `storage-migrations-check-column-presence-not-types` — `reasons/storage.py:_init_schema` decides migrations from column *names* in `PRAGMA table_info` output (e.g., `"source_url" not in cols`, ≈ line 167) and never validates column types.
- `runtime-protocol-checks-are-presence-only` — `isinstance()` against a `@runtime_checkable` protocol verifies only that the protocol's member names exist on the instance; signatures, arity, and types are never compared at runtime.
