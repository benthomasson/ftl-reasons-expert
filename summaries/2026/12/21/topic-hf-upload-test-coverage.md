---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Currently zero tests reference `path_in_repo`; adding a test with a space/`#`/`%` filename would lock in the fix.

# Locking in the `path_in_repo` fix with a regression test

**The short version:** `path_in_repo` is interpolated raw into the Hugging Face upload URL at `reasons/hf.py:145`, not a single test in the repo references it, and there's no URL-encoding helper anywhere in the codebase. That combination means whatever fix exists for special-character filenames has no guard against regression — one focused test would convert it from "currently true" into "enforced by CI."

## Where `path_in_repo` flows

All three occurrences are production code, none are tests:

| Location | Role |
|---|---|
| `reasons/hf.py:136` | Parameter declaration: `path_in_repo: str,` |
| `reasons/hf.py:145` | URL construction: `url = f"{HF_BASE}/api/models/{parsed_id}/upload/main/{path_in_repo}"` |
| `reasons/hf.py:165` | Error formatting: `f"Failed to upload {path_in_repo} to {parsed_id}: HTTP {e.code}"` |

One extra wrinkle: `reasons_lib/hf.py` is a three-line backwards-compatibility shim (`from reasons.hf import *`), so the upload function is importable via two module paths — but both resolve to the same implementation, so a test targeting `reasons.hf` covers both.

## Why space, `#`, and `%` specifically

Line 145 does plain f-string interpolation — whatever bytes are in `path_in_repo` land verbatim in the URL. Each of the three characters breaks that in a distinct way:

- **Space** — illegal in a URL. Depending on the HTTP client, it's either rejected, mangled, or "helpfully" encoded. Inconsistent behavior across clients is exactly why the library should encode *before* handing off, rather than relying on client quirks.
- **`#`** — the fragment delimiter. Everything from `#` onward is client-side only and **never transmitted to the server**. `path_in_repo="results #2.csv"` becomes an upload to `.../upload/main/results ` — wrong path, or a 404. Worse, the error message at line 165 echoes the *intended* path, so the failure mode masks itself. That's the sneakiest of the three, and the strongest argument for asserting on the **actual request URL** in the test rather than just asserting success.
- **`%`** — the escape introducer. `100%.csv` yields the invalid escape `%_c`; a literal `%2F` in a filename would decode to `/` and silently restructure the repo path.

There's a fourth subtlety the test should pin down: legitimate subdirectories (`reports/q1/data.csv`) must survive. The correct fix shape is `quote(path_in_repo, safe="/")` — space → `%20`, `#` → `%23`, `%` → `%25`, `/` preserved.

## The gap the claim points at

`verify_no_tests_reference_path_in_repo` confirms **zero** matches for `path_in_repo` outside `reasons/hf.py`. Consequences:

1. Nothing stops a refactor of line 145 back to raw interpolation — CI stays green.
2. The project demonstrably values coverage — the 0.18.0 changelog entry boasts *"CLI test suite: 63 tests covering 27 commands (cli.py 0% -> 60% coverage)"* — but `hf.py` was outside that push.
3. The visible changelog (first 100 of 140 lines) has no entry for an HF upload encoding fix, which suggests the fix is unreleased or uncommitted. That's precisely the moment a locking test belongs in the same change.

A sketch of what the test looks like (function name isn't visible in the observations, hence the placeholder):

```python
@patch("reasons.hf.<http_call>")   # exact mock target depends on the client — see caveat
def test_upload_encodes_special_chars(http):
    upload_file(..., path_in_repo="reports/q1 #final 100%.csv")
    sent_url = http.call_args[0][0]  # or equivalent
    assert "reports/q1%20%23final%20100%25.csv" in sent_url
```

Plus a plain-filename control case to catch over-encoding (e.g., an already-encoded `%20` must not become `%2520`).

## What the observations can't confirm — the fix itself is invisible

`find_url_encoding_or_quoting_code` (`urllib|quote(|quote_plus|urlencode`) returned **zero** matches repo-wide. Two readings:

- The observed snapshot **predates** the fix (the changelog's silence corroborates this), or
- The fix delegates encoding to a dependency (e.g., `huggingface_hub`) or uses an approach the pattern missed.

There's also a small discrepancy worth resolving: line 165 formats `e.code`, which is the `urllib.error.HTTPError` attribute convention, yet no `urllib` token was found anywhere. Either the grep scope didn't cover the module's import block, or a custom exception wraps `.code`. This directly affects the test — it determines whether you patch `urllib.request.urlopen` or a session object.

**Missing observations:** the full body of the upload function (roughly `reasons/hf.py:130–170`), its import block, the test directory layout and existing mocking conventions, and `CHANGELOG.md` lines 100–140.

## Topics to Explore

- [file] `reasons/hf.py` — Read the full upload function (around lines 130–170) to see how the request is issued, how `parsed_id` is validated, and whether any encoding step exists today.
- [general] `percent-encoding-semantics` — RFC 3986 rules: why `#` must become `%23`, `%` must become `%25`, and `/` must be preserved via `safe="/"` so repo subdirectories survive.
- [general] `test-suite-layout` — Find the 63-test CLI suite added in 0.18.0 to reuse its mocking conventions for the new upload test.
- [general] `hub-upload-api` — Behavior of the Hub endpoint `/api/models/{repo_id}/upload/main/{path}` with raw vs. encoded paths, which determines the failure mode (404 vs. silent wrong-path upload) the test should assert against.
- [file] `reasons_lib/hf.py` — The 3-line star-import shim; confirms both import paths deliver the same implementation, so the test can target `reasons.hf` directly.

## Beliefs

- `hf-upload-interpolates-path-in-repo-raw` — `reasons/hf.py:145` builds the Hub upload URL by inserting `path_in_repo` directly into an f-string, with no percent-encoding between parameter and URL.
- `raw-interpolation-causes-malformed-upload-url` — A `#` in `path_in_repo` truncates the request path at the fragment boundary (never sent to the server), and a `%` creates invalid or unintended escape sequences.
- `zero-tests-cover-hf-upload-path` — No test file in the repo references `path_in_repo` (grep count: 0), so the upload URL contract has no regression guard.
- `reasons-lib-hf-re-exports-reasons-hf` — `reasons_lib/hf.py` is a 3-line star-import shim over `reasons.hf`, so both import paths exercise the same upload implementation.
- `codebase-lacks-encoding-helpers` — Repo-wide grep for `urllib|quote(|quote_plus|urlencode` returns zero matches, so any encoding in the fix must come from a dependency or code not present in the observed snapshot.
