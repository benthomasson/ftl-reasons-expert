---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Confirm the documented 2xx/409 schemas and error conditions for `POST https://huggingface.co/api/repos/create`

## Summary

The observations confirm the **client-side behavior and test expectations** for `create_repo`, but they do **not** confirm the externally documented 2xx/409 response schemas for `POST https://huggingface.co/api/repos/create`.

There is no Hugging Face API spec, OpenAPI document, or response-schema fixture in the provided observations. What we can confirm is:

- `create_repo` is defined at `reasons/hf.py:92`.
- It targets `f"{HF_BASE}/api/repos/create"` at `reasons/hf.py:108`.
- The tests assert the URL is `https://huggingface.co/api/repos/create` at `tests/test_hf_default_org.py:78`.
- A 409 is explicitly caught at `reasons/hf.py:120`, and the test at `tests/test_hf_default_org.py:94` simulates a 409 with an empty body.
- There is no explicit `status_code`, `raise_for_status`, or `HTTPStatus` handling in the observations; the relevant grep returned zero matches.

## Observed 2xx Behavior

The tests confirm the success path only at the level of request construction and returned repo ID:

- `TestCreateRepo.test_creates_repo` mocks a 2xx-style response using `_mock_response()`, whose default body is `{}`.
- It asserts `create_repo("test-eem", token="tok") == "EEM-Hub/test-eem"`.
- It asserts the request body includes:
  - `name == "test-eem"`
  - `organization == "EEM-Hub"`
  - `private is False`
- `TestCreateRepo.test_private_repo` confirms `private: true` is sent when requested.

However, the tests do **not** assert:

- whether the HTTP status is 200, 201, or another 2xx,
- any response body fields from the create endpoint,
- whether `create_repo` reads or validates the response body,
- any documented 2xx response schema.

Because the default mocked response body is `{}` and the returned value is still `EEM-Hub/test-eem`, the code appears to derive the return value from the input repo ID rather than from the API response. At minimum, no test proves that the 2xx response body schema is consumed or validated.

## Observed 409 Behavior

The 409 path is explicitly handled:

- `reasons/hf.py:120` contains `if e.code == 409:`.
- `tests/test_hf_default_org.py:94` simulates:
  ```python
  HTTPError("url", 409, "Conflict", {}, BytesIO(b""))
  ```
- `TestCreateRepo.test_already_exists_ignored` expects `create_repo("org/repo", token="tok")` to return `"org/repo"` instead of raising.

So the observed contract is:

> A 409 response is treated as “already exists” / idempotent success, with no response-body schema required.

The test uses an empty 409 body, so there is no evidence that the code expects or validates any documented 409 JSON schema.

## Observed Error Conditions

| Condition | Observed behavior | Evidence |
|---|---|---|
| 2xx | Success path; response body schema not validated by tests | `TestCreateRepo.test_creates_repo`; `_mock_response()` defaults to `{}` |
| 409 | Treated as already-exists success; returns repo ID | `reasons/hf.py:120`; `tests/test_hf_default_org.py:94` |
| 401 | Raises `RuntimeError` matching `"Authentication failed"` | `TestCreateRepo.test_auth_failure_raises` |
| 500 | Raises `RuntimeError` matching `"HTTP 500"` | `TestCreateRepo.test_other_error_raises` |
| No explicit 2xx check | No `status_code`, `raise_for_status`, or `HTTPStatus` handling found | `grep_status_code_handling` returned zero matches |

The implementation appears to rely on `urlopen` raising `HTTPError` for non-2xx responses. It special-cases 409, special-cases 401, and raises for other HTTP errors such as 500.

## What Is Missing

To confirm the **documented** schemas, we would need:

- the official Hugging Face API documentation or OpenAPI spec for `POST /api/repos/create`,
- the full body of `reasons/hf.py` around `create_repo`, especially lines 92–130,
- tests that simulate 200/201 responses with realistic response bodies,
- tests that simulate realistic 409 response bodies,
- coverage for other statuses such as 403, 404, 422, and 429.

Also note that `grep_create_repo_calls_in_tests` returned zero matches, but the provided `tests/test_hf_default_org.py` clearly imports and calls `create_repo`. That search result appears stale or incorrect.

## Topics to Explore

- [file] `reasons/hf.py` — Inspect the full `create_repo` implementation around lines 92–130 to confirm exact exception handling, request method, response reading, and return-value derivation.
- [function] `reasons/hf.py:create_repo` — Verify whether the function parses any response JSON and how it distinguishes 200, 201, and 409.
- [file] `tests/test_hf_default_org.py` — Review `TestCreateRepo` for missing assertions around response schemas and status-code-specific behavior.
- [general] `huggingface-repos-create-api-contract` — Compare the observed client behavior against the official Hugging Face API docs or OpenAPI schema for documented 2xx and 409 responses.
- [general] `urllib-http-error-semantics` — Confirm how `urllib.request.urlopen` raises `HTTPError` and how response bodies/status codes behave for POST requests.

## Beliefs

- `create-repo-sends-json-name-organization-private` — `create_repo` sends a JSON body containing `name`, `organization`, and `private` fields to the repo-create endpoint.
- `create-repo-treats-409-as-success` — A 409 `HTTPError` is caught and converted into a successful return of the resolved repo ID.
- `create-repo-does-not-explicitly-check-2xx-status` — No `status_code`, `raise_for_status`, or `HTTPStatus` handling appears in the observed code or grep results.
- `create-repo-2xx-response-schema-unverified` — The 2xx tests mock an empty `{}` response and assert only the returned repo ID and request body, not any Hugging Face response schema.
- `create-repo-409-response-schema-unverified` — The 409 test uses an empty body and asserts only that no exception is raised and the repo ID is returned.
