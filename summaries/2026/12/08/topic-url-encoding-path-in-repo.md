---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Whether `path_in_repo` should be percent-encoded before interpolation; currently raw, which can break for spaces or reserved characters.

# Should `path_in_repo` be percent-encoded?

**Yes.** As written, `reasons/hf.py:145` interpolates the repo-relative file path directly into a URL string:

```python
url = f"{HF_BASE}/api/models/{parsed_id}/upload/main/{path_in_repo}"
```

That string is handed untouched to `urllib.request.Request` (line 147) and ultimately to `http.client`, which expects a URL that is already valid as an ASCII request-target. `path_in_repo` is a file path chosen by the caller and is *not* constrained by HuggingFace or by any validator in this module — see the empty test grep results for `path_in_repo|huggingface|resolve/main` (0 matches). So any caller-supplied value flows through verbatim.

## What actually breaks without encoding

`path_in_repo` is a filesystem-like path (`data/2024-notes.json`, `figures/plot 1.png`, etc.). It can legitimately contain characters that are reserved in a URI path:

| Character | Failure mode in the current code |
|---|---|
| Space (`" "`, 0x20) | `http.client._validate_path` rejects control/space bytes with `InvalidURL: URL can't contain control characters`. Calls with spaces will raise before a request is even sent. |
| `?` | Everything after `?` is parsed as a query string, not part of the filename. The server uploads to the truncated path. |
| `#` | Everything after `#` is treated as a URL fragment and is **not sent** to the server. The upload lands on the truncated path. |
| `%` | If the following two chars are hex (e.g. `100%25` or a filename literally containing `%20`), `http.client`/the server decode it as a percent-escape — silently corrupting the path. |
| Non-ASCII (é, emoji, CJK) | `urllib` encodes the request line as ASCII; this raises `UnicodeEncodeError` or produces a mangled request. |
| `&`, `=` | Harmless in a path segment, but ambiguous — best encoded for correctness. |
| `/` | **Must stay raw** — it is the directory separator. |

Note that `?`, `#`, and `%` don't just "fail" — they can succeed silently against the *wrong* path, which is worse.

## The correct fix

`safe="/"` is required so directory separators survive:

```python
from urllib.parse import quote

url = f"{HF_BASE}/api/models/{parsed_id}/upload/main/{quote(path_in_repo, safe='/')}"
```

Equivalent alternates:
- `quote(path_in_repo, safe="/")` — keeps `/`, encodes everything else (space → `%20`, `?` → `%3F`, `%` → `%25`).
- Splitting on `/`, calling `quote(seg, safe="")` per segment, and re-joining.

`quote` (not `quote_plus`) is the right choice for a URL path; `quote_plus` would turn a space into `+`, which is not a space in a path.

## Related issues in the same module

- **`parsed_id` is also raw.** Lines 68 (`download_network`) and 145 use `parsed_id` unencoded. In practice `resolve_repo_id` (lines 21–45) only ever produces `org/repo` from user input, and HuggingFace repo names are already restricted, so this is low-risk — but if a future `resolve_repo_id` change permits broader input it inherits the same bug. The `safe="/"` treatment would apply here too.
- **The error message at line 165 is fine.** It interpolates `path_in_repo` for human display; encoding there would produce confusing `%20`-laden messages.
- **`Content-Type: application/octet-stream`** (line 152) means the body is the file bytes — the body needs no encoding. Only the URL path does.
- **`reasons_lib/hf.py`** re-exports this module wholesale (`from reasons.hf import *`), so any fix to `upload_file` is visible to callers importing from either package path.

## What's missing from the observations

- No test file for HF interactions appears in the grep results, so the current (racy) behavior isn't locked in or regressed by tests.
- Callers of `upload_file` aren't shown, so I can't confirm what `path_in_repo` values are actually passed in practice (e.g. whether users can supply a `--path` CLI arg that includes spaces).
- `download_network` at line 68 hardcodes `network.json`, so the download path has no equivalent bug — only the upload path is affected.

## Topics to Explore

- [file] `reasons/hf.py` — Read the full module to confirm no other URL interpolation sites exist and how `HTTPError` handling wraps the new encode step.
- [function] `reasons/hf.py:upload_file` — The single call site where `path_in_repo` reaches a URL; the fix should be scoped here (and any sibling upload helpers).
- [general] `url-encoding-conventions` — Whether the codebase has an existing helper (e.g. `quote`, a `safe_url_path` utility) that should be reused instead of introducing a one-off.
- [general] `hf-upload-test-coverage` — Currently zero tests reference `path_in_repo`; adding a test with a space/`#`/`%` filename would lock in the fix.
- [function] `reasons/hf.py:resolve_repo_id` — Verifies that `parsed_id` is constrained to `org/repo` characters, which is what justifies treating it as low-risk.

## Beliefs

- `path-in-repo-is-raw-interpolated` — `path_in_repo` is interpolated into the upload URL without any encoding at `reasons/hf.py:145`.
- `upload-file-has-no-tests` — The repository contains no test that references `path_in_repo`, `huggingface`, or `resolve/main`.
- `parsed-id-is-also-raw` — `parsed_id` is interpolated unencoded into both the download URL (`reasons/hf.py:68`) and the upload URL (`reasons/hf.py:145`).
- `resolve-repo-id-constrains-parsed-id` — `resolve_repo_id` normalizes URLs and bare names to `org/repo` form, bounding the character set of `parsed_id` but not of `path_in_repo`.
- `raw-path-causes-invalidurl` — A space in `path_in_repo` will cause `http.client` to raise `InvalidURL` before the request is sent.
- `reasons-lib-hf-re-exports` — `reasons_lib/hf.py` re-exports the `reasons.hf` namespace, so any fix to `upload_file` applies to both import paths.
