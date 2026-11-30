---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Confirm the wrapping behavior on the deployed Python (the union-syntax type hints imply 3.10+) by reading `urllib.request.AbstractHTTPHandler.do_open` and `urllib.error` in the target runtime.

## Summary

The task is to confirm that on the deployed Python runtime (inferred to be ≥3.10 from `requires-python = ">=3.10"` in `pyproject.toml` line 11 and the CI matrix `["3.10", "3.11", "3.12", "3.13"]` in `.github/workflows/tests.yml` line 14), `urllib.request.AbstractHTTPHandler.do_open` does **not** raise `HTTPError` itself — it wraps *connection/socket* problems in `URLError` and returns the raw response — and that non-2xx responses are wrapped into `urllib.error.HTTPError` later in the handler chain.

**The observations do not contain the stdlib source needed to do this confirmation.** The `stdlib_http_error_definition` probe returned `{"symbol": "HTTPError", "definitions": [], "count": 0}`, and no `urllib/request.py`, `urllib/error.py`, or `inspect.getsource(...)` output is present. What the observations *do* establish, and the behavior that follows from stable CPython machinery, are below.

## What the observations establish

- **Syntax floor is 3.10.** `reasons/network.py` uses PEP 604 unions in annotations (`list[Justification] | None = None`, `metadata: dict | None`, plus builtin generics `dict[str, str]`, `set[str]`, `deque`), which is exactly why the project pins `requires-python = ">=3.10"` (`pyproject.toml:11`). So the deployed runtime is at least 3.10, matching the CI matrix (`tests.yml:14`).
- **No runtime is pinned.** There is no Dockerfile, lockfile, or `sys.version`/`sys.executable` match in `ci_and_runtime_python_versions`. "Deployed Python" is therefore *inferred* as "some version in 3.10–3.13", not observed. Confirming the *deployed* behavior literally requires inspecting the installed interpreter.
- **Catch sites.** `reasons/hf.py` (lines 77–79, 117–119, 157–159) and `reasons/mind_service.py` (lines 37–39, 74–76) all do `with urlopen(req, timeout=…): … except HTTPError as e:`. So the code assumes the standard contract: non-2xx ⇒ `HTTPError`.
- **Constructor signature confirmed by tests.** `tests/test_hf_default_org.py:94` and `:100` construct `HTTPError("url", 409, "Conflict", {}, BytesIO(b""))` and `HTTPError("url", 401, "Unauthorized", {}, BytesIO(b""))`, i.e. `HTTPError(url, code, msg, hdrs, fp)`. This matches the CPython 3.x positional signature and shows the tests are pinning *their own* fixture, not exercising the stdlib.

## The wrapping behavior (from CPython 3.10–3.13, to be verified against the runtime)

The relevant flow in `urllib.request` is:

1. `AbstractHTTPHandler.do_open(http_class, req, …)` builds `headers`, sets `Connection: close`, and calls `h.request(...)` / `h.getresponse()`. The request block is wrapped:
   ```python
   try:
       try:
           h.request(...)
       except OSError as err:       # timeout, DNS, connect refused
           raise URLError(err)
       r = h.getresponse()
   except:
       h.close()
       raise
   ```
   So **`do_open` wraps only `OSError` (socket/timeout) failures as `URLError`** — it never raises `HTTPError` for a status code, and it always returns the raw `http.client.HTTPResponse` for 2xx *and* 4xx/5xx.
2. The status check happens in `HTTPErrorProcessor.http_response`, which does `if not (200 <= code < 300): return self.parent.error('http', request, response, code, msg, hdrs)`. The default error chain lands in `HTTPDefaultErrorHandler.http_error_default`, which raises `HTTPError(req.full_url, code, msg, hdrs, fp)`.
3. `urllib.error.HTTPError` is declared as `class HTTPError(URLError, urllib.response.addinfourl)`, so it **is-a `URLError`** (hence **is-an `OSError`**) *and* is a file-like wrapper around the error body (`fp`), with `.code`, `.msg`, `.hdrs`, `.filename`.

Consequences for this codebase:

- `except HTTPError as e:` in `reasons/hf.py:79,119,159` and `reasons/mind_service.py:39,76` will fire for **every non-2xx** (401, 404, 409, 429, 5xx), but **not** for a bare `URLError` (DNS failure, TLS failure, connection reset, `socket.timeout`) — those are siblings raised by `do_open` and would propagate uncaught. The tests only simulate the `HTTPError` path (`tests/test_hf_default_org.py:94,100`), so the non-HTTP `URLError` path is untested here.
- The same union-syntax gate that forces 3.10 (`network.py`) is orthogonal to this behavior: `do_open` and `urllib.error` have not changed in the request/error wrapping path across 3.10–3.13, so the contract above holds for any interpreter selected by the CI matrix.

## What is missing to "confirm on the deployed Python"

To actually confirm (rather than infer), you need the runtime source, e.g.:

```bash
python - <<'PY'
import inspect, urllib.request, urllib.error
print(inspect.getsource(urllib.request.AbstractHTTPHandler.do_open))
print(inspect.getsource(urllib.error.HTTPError))
print(inspect.getsource(urllib.error.URLError))
PY
```

None of that output is present in the observations. Also missing: a pinned deployment descriptor (Dockerfile / `uv.lock` / CI `python-version` used by the deploy job, as opposed to the test matrix). Without those, the answer is "consistent with 3.10–3.13 semantics; confirmed only by design intent, not by reading the target interpreter."

## Topics to Explore

- [file] `reasons/hf.py` — Read the full `except HTTPError as e:` blocks at lines 79, 119, 159 to see whether they branch on `e.code` (401/409) and whether a sibling `except URLError` is needed for network failures.
- [file] `reasons/mind_service.py` — Same question at lines 39 and 76; check whether DNS/timeout failures are currently surfaced as raw exceptions.
- [file] `tests/test_hf_default_org.py` — The fixtures at lines 94 and 100 exercise only the `HTTPError` path; there is no test for a bare `URLError` side effect, so the untested branch is easy to spot here.
- [general] `runtime-python-pinning` — The repo states `>=3.10` and tests 3.10–3.13, but nothing pins the actual deploy interpreter; inspect the deployment pipeline (Dockerfile/lockfile) to turn "deployed Python" from an inference into a fact.
- [general] `urlerror-vs-httperror-contract` — Establish the team's rule for whether call sites should catch `HTTPError`, `URLError`, or both, since `HTTPError` is-a `URLError` (and `OSError`) but `do_open` network failures are only `URLError`.

## Beliefs

- `http-error-processor-wraps-non-2xx-as-http-error` — `HTTPErrorProcessor.http_response` routes any status outside `200 <= code < 300` into `OpenerDirector.error`, which the default handler re-raises as `HTTPError`.
- `do-open-wraps-only-oserror-as-urlerror` — `AbstractHTTPHandler.do_open` converts socket/timeout `OSError`s to `URLError` and returns the raw response for 2xx/4xx/5xx; it does not raise `HTTPError` itself.
- `http-error-is-a-urlerror-subclass` — `urllib.error.HTTPError(URLError, addinfourl)` makes it both an `OSError` subtype and a file-like wrapper over the error body.
- `hf-and-mind-service-catch-http-error-only` — `reasons/hf.py:79,119,159` and `reasons/mind_service.py:39,76` catch `HTTPError`, so bare `URLError` network failures fall through.
- `network-module-requires-python-3-10` — PEP 604 unions and builtin generics in `reasons/network.py` annotations (`list[Justification] | None`, `dict[str, str]`, `set[str]`) require 3.10+, matching `pyproject.toml:11` and `tests.yml:14`.
