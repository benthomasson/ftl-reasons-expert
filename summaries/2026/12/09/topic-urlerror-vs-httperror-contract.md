---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Establish the team's rule for whether call sites should catch `HTTPError`, `URLError`, or both, since `HTTPError` is-a `URLError` (and `OSError`) but `do_open` network failures are only `URLError`.

## Team rule for `HTTPError` vs `URLError`

The codebase does not document an explicit exception-handling rule in `CLAUDE.md`, so the rule has to be inferred from existing call sites and tests.

The key Python fact is that `urllib.error.HTTPError` is a subclass of `urllib.error.URLError` (and ultimately `OSError`). That means:

- `except HTTPError` catches only HTTP response errors.
- `except URLError` catches both bare `URLError` transport/network failures and `HTTPError`.
- If you need different handling for HTTP status errors vs transport failures, catch `HTTPError` **first**, then `URLError`.

A practical team rule that matches the observed code is:

1. **If the call site needs HTTP-status-specific behavior**, catch `urllib.error.HTTPError` first and then `urllib.error.URLError` for remaining network failures.
   - `reasons/embeddings.py:127` catches `urllib.error.HTTPError`.
   - `reasons/embeddings.py:130` then catches `urllib.error.URLError`.
   - This ordering is correct because the `HTTPError` handler gets first chance; the later `URLError` handler catches non-HTTP URL/network failures.

2. **If the call site only needs generic network-failure handling**, catching `URLError` alone is sufficient and will also catch `HTTPError`.
   - The observations do not show a production call site using `URLError` alone, but `tests/test_embeddings.py:198` and `tests/test_embeddings.py:695` raise bare `urllib.error.URLError("connection refused")`, while `tests/test_embeddings.py:215` raises `HTTPError` for a 404. That confirms both failure classes are expected around the embeddings path.

3. **Catching only `HTTPError` is not enough to handle all network failures.**
   - `reasons/hf.py` imports `HTTPError` at line 6 and catches it at lines 79, 119, and 159.
   - `reasons/mind_service.py` imports `HTTPError` at line 5 and catches it at lines 39 and 76.
   - Those sites will handle HTTP errors, but a bare `URLError` such as DNS failure, connection refused, TLS failure, or timeout can escape.
   - The tests mirror that current behavior: `tests/test_hf_default_org.py` raises `HTTPError` at lines 94, 100, 106, 130, and 136; `tests/test_mind_service.py` raises `HTTPError` at lines 103, 110, and 226. There are no observed `URLError` tests for `hf.py` or `mind_service.py`.

So the rule to establish is:

> Catch `HTTPError` alone only when the call site intentionally handles only HTTP response failures and wants non-HTTP `URLError`s to propagate. If the call site must handle all `urlopen`/`do_open` network failures, catch `HTTPError` first and `URLError` second when status-specific handling is needed, or catch `URLError` alone when generic handling is sufficient.

The `do_open` part cannot be fully verified from the observations: `find_do_open_symbol` reports `count: 0`, and `reasons_lib/network.py` is only a three-line compatibility shim (`reasons_lib/network.py:1-3`) that re-exports from `reasons.network`. There is no `do_open` definition in the supplied data. If, as the prompt states, `do_open` raises only `URLError` for network failures, then call sites around `do_open` should catch `URLError` for generic handling, or catch both `HTTPError` and `URLError` if HTTP errors need distinct treatment.

## Topics to Explore

- [file] `reasons/embeddings.py` — Inspect the functions around lines 127–130 to see exactly how HTTP status errors and bare `URLError` transport failures are handled differently.
- [file] `reasons/hf.py` — Check whether the three `HTTPError`-only handlers at lines 79, 119, and 159 are intentionally status-specific or are missing bare `URLError` handling.
- [file] `reasons/mind_service.py` — Review the handlers at lines 39 and 76 to determine whether connection/DNS/timeout `URLError`s can escape.
- [general] `do-open-contract` — Locate the actual `do_open` implementation, since `find_do_open_symbol` found zero definitions in the provided observations, and confirm its raised exception types.
- [general] `urllib-exception-semantics` — Verify the Python-supported versions’ inheritance and catch order for `HTTPError`, `URLError`, and `OSError`.

## Beliefs

- `httperror-is-a-urlerror` — `urllib.error.HTTPError` is a subclass of `urllib.error.URLError`, so `except URLError` catches `HTTPError` unless an earlier `except HTTPError` handles it.
- `embeddings-handles-http-and-transport-failures` — `reasons/embeddings.py` catches `HTTPError` at line 127 before `URLError` at line 130, separating HTTP errors from remaining URL/network errors.
- `hf-and-mind-service-catch-only-httperror` — `reasons/hf.py` lines 79, 119, and 159 and `reasons/mind_service.py` lines 39 and 76 catch only `HTTPError`, so bare `URLError` failures are not caught at those sites.
- `do-open-not-in-observed-code` — The observed `reasons_lib/network.py` is only a backward-compatibility shim, and `find_do_open_symbol` found zero `do_open` definitions, so its exception contract is not verifiable from the observations.
- `tests-exercise-both-error-types-only-around-embeddings` — `tests/test_embeddings.py` raises bare `URLError` at lines 198 and 695 and `HTTPError` at line 215, while the observed `hf` and `mind_service` tests simulate only `HTTPError`.
