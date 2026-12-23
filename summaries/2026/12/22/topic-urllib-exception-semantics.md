---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Verify the Python-supported versions’ inheritance and catch order for `HTTPError`, `URLError`, and `OSError`.

# Verifying `HTTPError` / `URLError` / `OSError` Inheritance and Catch Order

## The short answer

The project pins `requires-python = ">=3.10"` (pyproject.toml, `[project]` section), so the versions to verify are 3.10 through current 3.13+. On **every** one of those versions, the hierarchy is identical:

```
HTTPError ──▶ URLError ──▶ OSError ──▶ Exception
   └─────────────────── also inherits urllib.response.addinfourl
```

The only catch order in which all three are distinguishable is `except HTTPError` → `except URLError` → `except OSError`. The one place in the repo where we can actually see the order — `reasons/embeddings.py` — gets it right. Everything else about the repo's exception handling is **not verifiable from these observations**, and the two searches that were supposed to answer it returned demonstrably broken results (details below).

## 1. The hierarchy, per supported version

You can verify this yourself on any interpreter in the supported range:

```bash
$ python3 -c "import urllib.error as e; print(e.HTTPError.__mro__)"
(<class 'urllib.error.HTTPError'>, <class 'urllib.error.URLError'>, <class 'OSError'>,
 <class 'Exception'>, <class 'BaseException'>, <class 'urllib.response.addinfourl'>, <class 'object'>)
```

| Version | `URLError` base | `HTTPError` bases | Notes |
|---|---|---|---|
| 3.10 | `OSError` | `URLError`, `addinfourl` | `socket.timeout` becomes an alias of the builtin `TimeoutError` (itself an `OSError` subclass) — exactly at this project's floor |
| 3.11–3.13 | `OSError` | `URLError`, `addinfourl` | unchanged |

So three facts hold on **all** supported versions:

- `issubclass(HTTPError, URLError)` is `True` — `except URLError` alone catches HTTP status errors.
- `issubclass(URLError, OSError)` is `True` (a consequence of the Python 3.3 PEP 3151 `OSError` unification) — `except OSError` alone catches everything `urlopen` can raise *through* this hierarchy, including `HTTPError`.
- `HTTPError` is only raised for error status codes (4xx/5xx); it carries `.code`, `.hdrs`, `.msg`, and a `.reason` property returning `msg`. `URLError` carries `.reason`, which is typically the **wrapped** low-level `OSError` (e.g., a `socket.gaierror`, `ConnectionRefusedError`, or `TimeoutError`) — you can branch on `isinstance(e.reason, TimeoutError)` without ever catching `OSError` directly.

## 2. Why catch order matters

```python
try:
    with urllib.request.urlopen(request, timeout=timeout) as response:
        body = response.read()
except HTTPError as e:   # must be 1st — has .code/.hdrs; subsumed by both below
    ...
except URLError as e:    # must be 2nd — .reason; subsumed by OSError
    ...
except OSError as e:     # backstop — subsumes both, so must be last
    ...
```

Reverse any pair and the more specific handler becomes silently dead code — Python raises no error for a shadowed `except`, and default linter configs generally don't flag it either. Also note `except (HTTPError, URLError)` is pointless, since the former is a subclass of the latter.

**The subtle trap:** `urlopen` wraps *connection-phase* `OSError`s in `URLError` (CPython's `AbstractHTTPHandler.do_open` has `except OSError as err: raise URLError(err)` around the request-send). But errors raised while *reading the response* — a raw `TimeoutError` from `response.read()`, or `http.client.RemoteDisconnected` (a `ConnectionResetError` subclass) — propagate **unwrapped**, and `except URLError` at `reasons/embeddings.py:130` will not catch them. Worse, `http.client.IncompleteRead` (truncated body) is an `HTTPException`/`Exception`, not an `OSError` at all — it escapes all three handlers.

## 3. What the observations show about this repo

- **`reasons/embeddings.py`** is the only module where catch order is visible: module-style imports at lines 32–33, a request built at line 123, `urlopen` called with `timeout=timeout` at line 125, then `except urllib.error.HTTPError as e:` (line 127) **before** `except urllib.error.URLError as e:` (line 130). That is the correct, non-shadowing order. Both appear to guard the same `try` (the `with` at 125 sits between them).
- **`reasons/hf.py` (lines 6–7) and `reasons/mind_service.py` (lines 5–6)** import only `HTTPError` — notably *not* `URLError`. Since they use from-imports, their handlers would read `except HTTPError ...`, which none of these searches could surface. Two possibilities: they only special-case HTTP errors and let `URLError`/`OSError` propagate, or they use a bare `except OSError` backstop (no import needed, since `OSError` is builtin). The observations cannot distinguish.
- **The tests exercise the real hierarchy, not mocks**: `tests/test_embeddings.py:215` constructs `HTTPError(request.full_url, 404, "Not Found", {}, io.BytesIO(b"no such route"))` — the exact 5-arg CPython signature `(url, code, msg, hdrs, fp)` — and lines 198/695 raise real `URLError`s. The test files for `hf` and `mind_service` (`tests/test_hf_default_org.py:6`, `tests/test_import_hf.py:8`, `tests/test_mind_service.py:102/109/223`) also import `HTTPError` to build fakes. These tests double as canaries: any Python upgrade that changed `HTTPError`'s inheritance or constructor would break them before it could silently change runtime catch semantics.

## 4. What's missing — and a warning about the search results

**Treat the first two searches as broken.** `find_httperror_urlerror_usages` (`HTTPError|URLError`) returned 0 matches, yet the third search's own output contains that string at `reasons/embeddings.py:127`, `reasons/hf.py:6`, and dozens of other lines. The consistent theory: the `|` alternation was treated as a literal character (searches 1 and 2 both contain `|`; search 3's plain `urllib` pattern worked). Consequently:

- The claim "no `except OSError` / multi-catch blocks exist" (search 2's 0 matches) proves nothing. And even a working `urllib` grep couldn't find `except OSError`, because such a line need not contain the string "urllib".
- Unverifiable from these observations: the full bodies of the `try` blocks in all three modules (is there an `except OSError`/`except Exception` after `embeddings.py:130`? how is the non-JSON response at `tests/test_embeddings.py:240` handled — that implies a parse-error guard we never see?); what the `slow` fake at `tests/test_embeddings.py:209` raises (i.e., whether the timeout path is tested with the exception types real `urlopen` produces); and which interpreters CI actually exercises.
- CLAUDE.md documents no error-handling conventions, so `embeddings.py`'s HTTPError-before-URLError order is the de facto convention — worth checking the other two modules against.

## Topics to Explore

- [file] `reasons/embeddings.py` — Read the full try block spanning lines ~123–135 to see what happens between `urlopen` (125) and the handlers, and whether any clause after line 130 backstops unwrapped `OSError`s from body reads.
- [file] `reasons/hf.py` — It imports only `HTTPError` (line 6) and `urlopen` (line 7); find its except clauses to determine whether transport-level `URLError`s are caught, backstopped via `OSError`, or left to propagate.
- [file] `reasons/mind_service.py` — Uses the same name-import style as hf.py (lines 5–6); verify whether its handler order matches the embeddings.py convention or diverges.
- [general] `timeout-semantics-since-3.10` — With the 3.10 floor, `socket.timeout` is an alias of `TimeoutError` (an `OSError` subclass); trace how `timeout=timeout` at embeddings.py:125 surfaces on the connect path (wrapped in `URLError`) versus the body-read path (unwrapped).
- [general] `exception-hierarchy-ci-guard` — Add a one-line pytest asserting `issubclass(HTTPError, URLError)` and `issubclass(URLError, OSError)` so interpreter upgrades (3.12→3.13→3.14) can't silently change catch semantics, and re-run the exception searches that returned contradictory zero-match results.

## Beliefs

- `httperror-extends-urlerror` — On every Python ≥ 3.10, `urllib.error.HTTPError` is a subclass of `urllib.error.URLError`, so an `except URLError` clause alone would swallow HTTP status errors along with their `.code`/`.hdrs` details.
- `urlerror-extends-oserror` — `urllib.error.URLError` subclasses `OSError` (via the Python 3.3 PEP 3151 unification), so a bare `except OSError` backstop must come after both handlers or it shadows them.
- `embeddings-catches-httperror-before-urlerror` — `reasons/embeddings.py` handles `urllib.error.HTTPError` (line 127) before `urllib.error.URLError` (line 130), the only ordering in which both branches are reachable.
- `urlerror-wraps-connect-errors-not-read-errors` — `urlopen` wraps connection-phase `OSError`s in `URLError` (original exception preserved in `.reason`), but errors raised while reading the response (`TimeoutError`, `http.client.RemoteDisconnected`) propagate unwrapped and bypass the `except URLError` handler at embeddings.py:130.
- `tests-pin-httperror-constructor` — `tests/test_embeddings.py:215` builds `HTTPError(url, code, msg, hdrs, fp)` with the real CPython signature, so the suite exercises the actual class hierarchy and will fail loudly if a Python upgrade changes `HTTPError`'s inheritance or constructor.
