---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Capture real Hub responses for a name collision, a private/public mismatch, and a type mismatch to see whether all produce 409

## What the code currently does

The Hub creation path is implemented in `reasons/hf.py:create_repo` (`reasons/hf.py:92`). It sends a raw HTTP `POST` to `https://huggingface.co/api/repos/create` with a JSON payload containing:

- `name`
- `organization`
- `private` (`reasons/hf.py:103`)
- `type: "model"` hardcoded

Then it catches `HTTPError` and, for status `409`, simply does `pass`:

```python
if e.code == 409:
    pass  # repo already exists
```

That is `reasons/hf.py:120`. The body of the Hub response is not read or parsed, so the code cannot distinguish *why* the Hub returned `409`.

The only observed test for this behavior is `tests/test_hf_default_org.py:94`, which mocks:

```python
mock_urlopen.side_effect = HTTPError("url", 409, "Conflict", {}, BytesIO(b""))
```

and then calls `create_repo("org/repo", token="tok")` at `tests/test_hf_default_org.py:95`. That test only proves that an empty-bodied `409` is swallowed. It does not capture or verify real Hub responses for:

1. a name collision,
2. a private/public mismatch,
3. a type mismatch.

## Can we tell whether all three produce `409`?

No. The observations do not contain any real Hub response captures, fixtures, or tests for those three scenarios. The code is *written as if* any `409` means “repo already exists,” but it does not document or verify whether private/public mismatches or type mismatches also produce `409`.

To answer the question, you would need to make real `POST /api/repos/create` calls and record both:

- `HTTPError.code`
- `HTTPError.read()` / response body

For example:

- **Name collision**: create `org/name` when it already exists.
- **Private/public mismatch**: create `org/name` with `private=True` when `org/name` already exists as public, or vice versa.
- **Type mismatch**: create `org/name` as `type="model"` when `org/name` already exists as a dataset or Space.

Because `create_repo` currently swallows `409` at `reasons/hf.py:120`, you cannot observe the Hub body through `create_repo` as-is. You would need to either instrument that `except` block or make the raw `urllib.request` call directly.

## Impact of the current behavior

If all three scenarios produce `409`, the current code treats all three identically: it silently succeeds and returns `parsed_id`.

That is potentially dangerous for private/public and type mismatches. Later, `upload_file` sends data to:

```text
/api/models/{parsed_id}/upload/main/{path_in_repo}
```

So if `create_repo` silently accepted a collision with a dataset or Space, the failure would surface later during upload, or the code might incorrectly assume the existing repo matches the requested privacy/type.

## Topics to Explore

- [general] `hub-create-repo-conflict-capture` — Add a network-marked script or test that makes real Hub `POST /api/repos/create` calls for name, privacy, and type collisions and records status plus body.
- [function] `reasons/hf.py:create_repo` — Shows exactly where `409` is collapsed into silent success and where `private` and hardcoded `"type": "model"` are sent.
- [function] `reasons/hf.py:upload_file` — Shows the downstream failure mode if a type or privacy mismatch is silently accepted during repo creation.
- [file] `tests/test_hf_default_org.py` — Contains the existing mocked `409` test and reveals the current coverage gap for response-body inspection.
- [file] `reasons/api.py` — Shows how the higher-level API passes `private` into `create_repo` at `reasons/api.py:2444`.

## Beliefs

- `create-repo-swallows-409` — `create_repo` treats any HTTP `409` from `/api/repos/create` as success and returns the resolved repo ID (`reasons/hf.py:120`).
- `create-repo-ignores-409-body` — The `409` handler does not read or parse the Hub response body, so the collision cause is not distinguishable in code.
- `create-repo-hardcodes-model-type` — The create-repo payload always sends `"type": "model"` alongside the requested `private` flag (`reasons/hf.py:103`).
- `existing-409-test-uses-empty-body` — The only observed `409` test mocks an empty response body and asserts silent success (`tests/test_hf_default_org.py:94`).
- `upload-file-targets-models-endpoint` — After `create_repo` returns, `upload_file` PUTs to `/api/models/{repo_id}/upload/...`, so a dataset or Space type collision would surface downstream.
