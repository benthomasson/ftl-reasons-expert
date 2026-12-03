---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Explore the risks of parsing structured data out of exception messages rather than using structured exception attributes.

# Risk Analysis: Parsing Structured Data from Exception Messages

## What the observations show

The codebase currently **stringifies exceptions heavily but does not visibly parse structured data back out of exception messages**:

- There are 17 `str(e)`-style stringification matches. Examples:
  - `reasons/derive.py:669` — `results.append((p, str(e)))`
  - `reasons/llm.py:242` — `if "timeout" in exc_name.lower() or "timeout" in str(exc).lower():`
  - `reasons/mcp_server.py:142`, `219`, `234`, `314`, `342`, `376`, `416`, `445`, `501`, `520`, `537` — repeated `json.dumps({"error": str(e)})`
  - `reasons/repair.py:486`, `613` — `result["error"] = str(exc)`
  - `reasons/repair_premises.py:126` — `"rationale": str(e)`
  - `reasons/api.py:5040` — `"reason": str(e)`
- `message_split_parse` has **0 matches**, so there is no visible `str(exc).split(...)`, `.partition(...)`, `.replace(...)`, etc.
- `exception_args_access` has **0 matches**, so caught exception `.args` are not being inspected directly.
- `custom_exception_classes` has **0 matches**, meaning no project-defined `class *Error` hierarchy is visible in the observations.
- The `json_from_exception_message` matches are broad false positives: all shown matches are `json.loads(line)`, `json.loads(resp.read())`, `json.loads(metadata)`, `json.loads(meta)`, etc. They are **not** `json.loads(str(e))`.
- The `regex_parsing` matches are also not exception-message parsing. They parse markdown, query terms, URLs, LLM responses, and test output, e.g. `reasons/ask.py:209`, `reasons/import_beliefs.py:75`, `reasons/verify.py:97`, `tests/test_derive_budget.py:49`.
- The 194 `structured_exception_attrs` matches are noisy and mostly **not** exception-attribute access. Many are `file=sys.stderr`, subprocess `result.returncode`, DB row `c.filename`, or `client.responses.create()`. There is no clear evidence of using structured exception attributes such as `.response.status_code`, `.pgcode`, `.diag`, or `.errno`.

So the current risk is less “the code already parses exception messages” and more “the code exposes exception messages as the machine-readable error contract, and one site already classifies errors by substring.” That is the edge of the anti-pattern.

## Risks

### 1. Substring matching makes error classification brittle

`reasons/llm.py:242` is the clearest active risk:

```python
if "timeout" in exc_name.lower() or "timeout" in str(exc).lower():
```

This treats a timeout as a text-search problem. It will break if:

- the LLM client changes wording from `"timeout"` to `"deadline exceeded"` or `"request timed out"` with different phrasing,
- a provider returns a localized message,
- a wrapper exception changes the visible message,
- an unrelated error message contains the word `"timeout"` — e.g. `"invalid timeout parameter"` — causing a false positive.

The safer approach is to catch a specific timeout exception type or inspect structured attributes such as a client-specific exception class, status code, error code, or response object. The observations do not show any custom exception hierarchy, so this classification currently depends on dependency string formats.

### 2. Stringifying loses exception type and structured semantics at API boundaries

`reasons/mcp_server.py` repeatedly catches exceptions and returns:

```python
return json.dumps({"error": str(e)})
```

at lines `142`, `219`, `234`, `314`, `342`, `376`, `416`, `445`, `501`, `520`, and `537`.

Those catch sites include:

- `except (ValueError, KeyError) as e:` at `141`, `218`, `341`, `375`, `415`, `444`, `500`, `519`, `536`
- `except KeyError as e:` at `233`
- `except (KeyError, ValueError, RuntimeError, OSError) as e:` at `313`

After `str(e)`, an MCP client can no longer tell whether the failure was:

- a missing key,
- an invalid argument value,
- a runtime failure,
- an OS-level failure.

`KeyError` is especially unsafe to stringify if clients might parse it: `str(KeyError("x"))` includes quotes, while a `ValueError` message is arbitrary human text. There is no `.args` access anywhere in the observations, so the structured detail available on `KeyError` is discarded.

The same flattening appears in:

- `reasons/derive.py:669` — `results.append((p, str(e)))`
- `reasons/repair.py:486` and `613` — `result["error"] = str(exc)`
- `reasons/repair_premises.py:126` — `"rationale": str(e)`
- `reasons/api.py:5040` — `"reason": str(e)`

This creates an accidental API contract: the human-readable exception message becomes the machine-readable error field. If any downstream consumer needs the error type, code, retryability, missing parameter, HTTP status, or validation field, it must parse the string.

### 3. String-based error contracts invite downstream parsing and version coupling

There is currently no visible `str(exc).split(...)` or `json.loads(str(exc))`, which is good. But `reasons/mcp_server.py` and `reasons/api.py:5040` expose only strings. That encourages consumers to compensate by parsing, for example:

- regexing an HTTP status out of an exception message,
- splitting on `:` to separate error code from detail,
- calling `json.loads` on a provider error body embedded in the message.

Those strategies are unstable because exception messages are presentation text, not protocol. They often vary by:

- Python version,
- library version,
- provider implementation,
- locale,
- wrapping layer,
- whether a prefix or suffix was added.

`reasons/hf.py:79`, `119`, `159` and `reasons/mind_service.py:39`, `76` catch `HTTPError`, but the observations do not show use of structured HTTP attributes such as `e.response.status_code` or response body access. If callers later try to infer HTTP status from `str(e)`, they are coupling to an implementation detail.

### 4. Broad exception handling hides programming errors

There are many broad catch sites:

- `reasons/ask.py:457`, `510`, `540`, `558`
- `reasons/build_wiki.py:317`, `327`
- `reasons/contradictions.py:177`, `253`
- `reasons/derive.py:668`
- `reasons/propose_update.py:328`

When these handlers only produce `str(e)`, they can accidentally convert bugs such as `AttributeError`, `TypeError`, or programming mistakes into ordinary user-facing error strings. That makes failures look recoverable when they are not, and it discards traceback context unless logging separately preserves it. Structured error handling should distinguish expected domain errors from unexpected exceptions, rather than reducing both to text.

### 5. Raw `str(e)` can leak sensitive details

Returning `str(e)` directly through MCP or API responses can expose:

- SQL fragments,
- filesystem paths,
- internal URLs,
- request parameters,
- provider response bodies,
- tokens or headers embedded in third-party exceptions.

`reasons/mcp_server.py` does this at 11 response sites. `reasons/api.py:5040` exposes `"reason": str(e)`. A structured error object makes redaction intentional: return an approved error code and safe message, while logging the full exception internally.

### 6. There is no clear structured error contract

The observations show:

- no custom exception classes,
- no `.args` access,
- no apparent use of `.pgcode`, `.diag`, `.errno`, `.status_code`, or `.response` on caught exceptions,
- many broad `except Exception` blocks.

That means there is no consistent project-level error schema. Different call sites return different shapes: `{"error": str(e)}`, `result["error"] = str(exc)`, `"reason": str(e)`, `"rationale": str(e)`, and `(p, str(e))`. This makes retries, client handling, metrics, and alerting depend on message contents instead of error categories.

## What is missing from the observations

The observations are enough to identify the anti-pattern risk, but not enough to prove all downstream behavior. To fully assess it, inspect:

- the full catch blocks around `reasons/llm.py:240-242`,
- whether MCP clients or API clients parse the returned `"error"` / `"reason"` strings,
- whether `HTTPError` handlers in `reasons/hf.py` and `reasons/mind_service.py` have access to `.response.status_code` / `.response.body`,
- whether exception messages are logged with `exc_info=True` separately from the user-facing response,
- whether any tests assert on exact `str(e)` text.

## Topics to Explore

- [file] `reasons/llm.py` — Inspect the timeout handling around lines 240-242 and identify specific exception types or structured attributes the LLM client exposes.
- [file] `reasons/mcp_server.py` — Review the repeated `{"error": str(e)}` handlers and their clients to see whether error strings are consumed programmatically.
- [file] `reasons/derive.py` — Examine catch blocks at lines 551, 558, and 668 to see which `KeyError` / `ValueError` details are discarded by `str(e)`.
- [file] `reasons/hf.py` — Check the `HTTPError` catches at lines 79, 119, and 159 for unused status-code or response-body attributes.
- [general] `structured-error-contract` — Define a stable error schema for API/MCP responses, such as `error_type`, `code`, `message`, and safe `details`.

## Beliefs

- `mcp-server-produces-stringified-error-payloads` — `reasons/mcp_server.py` returns `json.dumps({"error": str(e)})` from 11 catch sites, including lines 142 and 537.
- `llm-timeout-detection-uses-exception-message-substring` — `reasons/llm.py:242` detects timeouts by checking `"timeout"` in the lowercased exception name or `str(exc)`.
- `custom-exception-class-hierarchy-is-not-observed` — The observed `class \w+Error` search has zero matches, so no project-defined exception hierarchy is visible.
- `exception-args-are-not-accessed` — The observed `.args([|)]` search has zero matches, meaning caught exceptions are not inspected through their argument tuple.
- `api-response-exposes-stringified-exception-reason` — `reasons/api.py:5040` places `str(e)` directly into an API response field named `"reason"`.
