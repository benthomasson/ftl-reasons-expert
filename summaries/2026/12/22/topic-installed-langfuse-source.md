---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Run `pip show langfuse` + `inspect.getsource(CallbackHandler.__init__)` to see the real env-var mapping

# Why you have to run those two commands

The short version: **this repo deliberately knows as little about Langfuse configuration as possible.** It checks exactly one environment variable, then delegates everything else to the SDK. The "real env-var mapping" — which variables the Langfuse SDK reads, in what precedence, with what defaults — lives in the *installed* `langfuse` package, not in this codebase. So the only reliable way to see it is to inspect what's actually installed in your environment.

## What the repo actually does

The integration surface in `reasons/llm.py` is tiny. The import is guarded (`reasons/llm.py:35-39`):

```python
try:
    from langfuse.langchain import CallbackHandler as LangfuseCallbackHandler
    _HAS_LANGFUSE = True
except ImportError:
    LangfuseCallbackHandler = None
    _HAS_LANGFUSE = False
```

And the whole initialization strategy lives in `_get_langfuse_handler()` (`reasons/llm.py:157-167`):

```python
def _get_langfuse_handler():
    global _langfuse_handler, _langfuse_checked
    if _langfuse_checked:
        return _langfuse_handler          # one-shot memoization
    _langfuse_checked = True
    if not _HAS_LANGFUSE:                 # gate 1: package importable?
        return None
    if not os.environ.get("LANGFUSE_PUBLIC_KEY"):   # gate 2: the ONLY env var this repo names
        return None
    _langfuse_handler = LangfuseCallbackHandler()   # zero-arg construction!
    return _langfuse_handler
```

Note line 166: `LangfuseCallbackHandler()` is constructed with **no arguments**. That means secret key, host, and any other credentials are resolved entirely inside the SDK's `__init__` — via env vars this repo never mentions. `LANGFUSE_PUBLIC_KEY` (line 164) is the only variable named anywhere in the repo's Python.

## What `pip show langfuse` tells you

Three things you can't learn from this repo:

1. **Whether it's installed at all.** `pyproject.toml` has `dependencies = []` — Langfuse exists only in the optional extras `langfuse = ["langfuse>=2.0"]` and `llm = [...]`. A bare `pip install ftl-reasons` means the import at line 35 fails, `_HAS_LANGFUSE` is `False`, and the handler is permanently `None` no matter what env vars you set.
2. **Which version you have.** `langfuse>=2.0` is a floor, not a pin. The `CallbackHandler` constructor and its env handling have changed across SDK major versions, so the version printed determines which `__init__` you're about to read — and what a teammate or CI box might see differently.
3. **The `Location:` field** — the site-packages path, which is the alternative to `inspect.getsource`: just open the file there.

## What `inspect.getsource(CallbackHandler.__init__)` tells you

```python
import inspect
from langfuse.langchain import CallbackHandler
print(inspect.getsource(CallbackHandler.__init__))
```

This dumps the constructor of the version *actually installed in your venv*, revealing:

- Which kwargs it accepts (`public_key`, `secret_key`, `host`, …) and their defaults;
- Whether it constructs a `Langfuse` client internally (if so, also run `inspect.getsource(Langfuse.__init__)` — that's often where the `os.environ.get(...)` calls live);
- The real env vars and their precedence versus explicit arguments;
- **The failure mode**: does it raise, warn, or silently no-op when only the public key is set? This matters because the repo's gate at line 164 only checks the public key, and there's **no try/except** around line 166 — if the SDK raises on a missing secret key, that exception propagates out of `_get_langfuse_handler()` into its caller at `reasons/llm.py:234`.

## Why the repo itself can't answer this

Three reinforcing facts from the observations:

1. **Docs are silent**: zero `angfuse`/`LANGFUSE` matches in the docs — no in-repo documentation of the mapping exists.
2. **Tests never touch the real SDK**: `tests/test_llm.py:292` and `:312` patch `LangfuseCallbackHandler` with a mock, and `:293` injects a fake `LANGFUSE_PUBLIC_KEY: pk-test`. The real constructor is never exercised by the test suite — the tests document what the repo *assumes*, not what the SDK *does*.
3. **`reasons_lib/llm.py` is a 3-line re-export shim**, so there's no second implementation to cross-check against.

## Gotchas worth knowing while you're in there

- **One-shot memoization**: env vars are evaluated at most once per process (lines 159-161). Setting `LANGFUSE_SECRET_KEY` *after* the first `_get_langfuse_handler()` call does nothing. The tests work around this by resetting `_langfuse_handler`/`_langfuse_checked` (`tests/test_llm.py:282-287`, `190-191`, `206-207`, etc.).
- **Version drift**: because the floor is `>=2.0`, the mapping you discover locally may not match production. That's exactly why the instruction says *run it yourself* rather than trust memory or a README.

## What the observations don't cover

- `reasons/llm.py` was only gathered through line 200 of 333. We can't see how `handler` (line 234) is actually attached to the LangChain invocation — presumably something like `config={"callbacks": [handler]}` guarded by an `if handler`, but that's inference, not observation.
- The installed `langfuse` package source itself (third-party, outside this repo — that's the point of the instruction).
- Any `.env` example or README section on tracing config (the docs search returned nothing, and README content wasn't gathered).

## Topics to Explore

- [function] `reasons/llm.py:_get_langfuse_handler` — The one-shot memoized gate; trace how a `None` vs. handler return value changes downstream behavior at the call site on line 234
- [file] `reasons/llm.py` — The unobserved tail (lines ~200-333), especially how the handler is passed into the API-based invocation path and whether any error handling wraps it
- [file] `tests/test_llm.py` — The `TestLangfuseHandler` class (line 279+) encodes the repo's assumptions about the SDK contract; compare them against the real `__init__` source
- [general] `langfuse-sdk-version-drift` — Compare `CallbackHandler.__init__` across langfuse major versions given the unbounded `>=2.0` floor in pyproject.toml
- [file] `pyproject.toml` — The optional extras (`langfuse`, `llm`) that determine whether the import at `reasons/llm.py:35` can ever succeed

## Beliefs

- `langfuse-tracing-requires-langfuse-extra` — Tracing is inert unless the optional `langfuse` extra is installed; the guarded import at `reasons/llm.py:35-39` sets `_HAS_LANGFUSE = False` on a bare install, and `_get_langfuse_handler()` then always returns `None`.
- `langfuse-handler-requires-public-key-env` — `_get_langfuse_handler()` returns `None` unless `LANGFUSE_PUBLIC_KEY` is set (`reasons/llm.py:164`), making it the only Langfuse env var the repo checks.
- `langfuse-handler-is-memoized-per-process` — Environment variables are read at most once per process; `_langfuse_checked` short-circuits all later calls (`reasons/llm.py:159-161`), which is why tests must reset `_langfuse_handler` and `_langfuse_checked` (`tests/test_llm.py:282-287`).
- `callback-handler-receives-no-arguments` — `LangfuseCallbackHandler()` at `reasons/llm.py:166` is constructed with zero arguments, so secret key and host resolution happens entirely inside the installed SDK via env vars this repo never names.
- `tests-never-exercise-real-sdk` — Every Langfuse test patches `LangfuseCallbackHandler` with a mock and injects fake env vars (`tests/test_llm.py:292-313`), so the SDK's real constructor never runs under the test suite.
