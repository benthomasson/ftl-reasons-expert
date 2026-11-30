---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: The `huggingface.co/` split has untested inputs (non-HF hosts containing the substring, `/datasets/` prefixed URLs).

## What the concern is about

`resolve_repo_id` in `reasons/hf.py` is the single arbiter that turns a user-supplied string (bare name, `org/repo`, or full URL) into a canonical `org/repo` id. Everything downstream — `download_network`, `create_repo`, `upload_file`, and the URL echo in `reasons/api.py:2470` — assumes the value it returns is a well-formed HuggingFace *model* repo id.

The URL parsing at the top of that function is a naive substring split:

```python
# reasons/hf.py:32 (docstring) and :39
parts = repo_id.split("huggingface.co/", 1)
if len(parts) == 2:
    return parts[1]
raise ValueError(f"Not a HuggingFace URL: {repo_id}")
```

Two classes of input are **not tested** by the current suite and are silently mishandled.

## Failure mode A — non-HF host containing the substring

`split("huggingface.co/", 1)` matches regardless of what appears *before* `huggingface.co/`. It does not anchor to the scheme, the host boundary, or a `://` split. Confirmed from `reasons/hf.py:39`.

| Input | Current result | Why |
|---|---|---|
| `https://not-huggingface.co/org/repo` | `"org/repo"` | substring present before the `huggingface.co/` prefix |
| `https://evil.com/huggingface.co/org/repo` | `"org/repo"` | same |
| `https://my-huggingface.co-mirror.example/org/repo` | `"org/repo"` | same |

Consequence: `download_network("https://evil.com/huggingface.co/org/repo")` fetches `https://huggingface.co/org/repo/resolve/main/network.json` — the URL is *silently rewritten* to the real HF host. This is a phishing-facilitator / confused-deputy pattern: a user pasting a lookalike URL fetches the "wrong" repo, and the sanitization step hides the mismatch. `reasons/api.py:2470` then echoes `"url": f"https://huggingface.co/{parsed_id}"` as if the input were trusted.

Note the current tests *do* catch the trivially-wrong case (`https://github.com/...` raises) — `test_non_hf_url_raises` in `tests/test_import_hf.py` and `tests/test_hf_default_org.py` — but they only exercise hosts that **do not contain** `huggingface.co/`. That's exactly what allows the bug through.

## Failure mode B — `/datasets/` (and `/spaces/`, `/models/`) prefixed URLs

Real HF repo URLs carry a repo-type segment:

- `https://huggingface.co/datasets/org/repo`
- `https://huggingface.co/spaces/org/repo`
- `https://huggingface.co/models/org/repo` (usually omitted, so models are the default)

The split at `reasons/hf.py:39` leaves the type segment untouched, so `resolve_repo_id` returns `"datasets/org/repo"`. Two things then go wrong:

1. **`create_repo` misinterprets the id.** At `reasons/hf.py` (in `create_repo`), `org, name = parsed_id.split("/", 1)` yields `org="datasets"`, `name="org/repo"`. The JSON body becomes `{"name": "org/repo", "organization": "datasets", "type": "model"}`, i.e. it tries to create a **model** repo called `org/repo` inside a bogus organization `datasets`. Correct would be to either reject, or to hit `/api/datasets/...` (the API path used for datasets differs).
2. **`upload_file` builds a model endpoint.** `f"{HF_BASE}/api/models/{parsed_id}/upload/main/{path_in_repo}"` becomes `.../api/models/datasets/org/repo/upload/main/network.json` — wrong endpoint, wrong type.
3. **`download_network` happens to work by accident.** `f"{HF_BASE}/{parsed_id}/resolve/main/network.json"` → `https://huggingface.co/datasets/org/repo/resolve/main/network.json`, which is the correct resolution URL for a dataset file on HF. So the read path may succeed while the write path silently corrupts.
4. **The API echo leaks the wrong shape.** `reasons/api.py:2470` returns `"url": "https://huggingface.co/datasets/org/repo"` and `result["repo_id"]` becomes `"datasets/org/repo"` — callers (and tests) start treating `datasets` as an org.

The `find_datasets_path_handling` search returned **0 matches** across the codebase, confirming nothing anywhere special-cases `/datasets/` (or `/spaces/`).

## What the tests cover vs. what they miss

Existing coverage (from `tests/test_import_hf.py::TestParseRepoId` and `tests/test_hf_default_org.py::TestResolveRepoId`):

- ✅ `https://huggingface.co/user/repo`
- ✅ `http://huggingface.co/user/repo`
- ✅ `https://huggingface.co/user/repo/` (trailing slash; stripped by `.rstrip("/")`)
- ✅ `https://github.com/user/repo` → `ValueError`
- ✅ bare `user/repo` and `ddia-expert` → default org
- ✅ end-to-end `download_network` / `import_hf` with a URL (`test_url_input`, `test_import_hf_with_url`)

Missing coverage (the gaps the concern names):

- ❌ `https://not-huggingface.co/org/repo` → should raise
- ❌ `https://evil.com/huggingface.co/org/repo` → should raise
- ❌ `https://huggingface.co.evil.com/org/repo` (host-suffix confusion; note this actually raises today because of the trailing `/` in the pattern, but the behaviour is accidental, not intentional)
- ❌ `https://huggingface.co/datasets/org/repo` → should raise or be normalized to a typed identifier
- ❌ `https://huggingface.co/spaces/org/repo` → same
- ❌ Mixed-case scheme/host (e.g. `HTTPS://HUGGINGFACE.CO/...`) — `startswith` is case-sensitive, so this falls through to the `"/" in repo_id` branch and returns the raw URL
- ❌ `https://huggingface.co` with no trailing slash (currently raises, which is fine, but untested)

## Why this matters

`resolve_repo_id` is not just a parser — it is the trust boundary between "arbitrary user string" and "HF API path component". Because it treats `huggingface.co/` as an opaque substring rather than parsing scheme/host/path, it cannot distinguish `huggingface.co` (the host) from `not-huggingface.co` (a different host), and it cannot distinguish a model URL from a `/datasets/` or `/spaces/` URL. The two bugs sit at the same line (`reasons/hf.py:39`) and both propagate into `create_repo`, `upload_file`, `download_network`, and the `url` field echoed by `reasons/api.py:2470`.

## Topics to Explore

- [function] `reasons/hf.py:resolve_repo_id` — The split at line 39 is the root cause; trace every downstream consumer of its return value to see where a wrong id is masked vs. rejected.
- [file] `reasons/api.py` — Around line 2470 `parsed_id` is interpolated into a `url` field; check whether `import_hf` and `publish_hf` validate the resolved id before publishing it back to callers.
- [file] `tests/test_import_hf.py` — `TestParseRepoId` is where the non-HF-substring and `/datasets/` regression tests belong; the `_parse_repo_id` alias makes this the cheapest place to lock down the contract.
- [general] `huggingface-repo-url-scheme` — HF exposes `/datasets/`, `/spaces/`, and model URLs; understanding the type segment is required before deciding whether to reject or normalize non-model URLs.
- [diff] `hf-resolve-repo-id-hardening` — A targeted diff replacing the substring split with `urllib.parse.urlsplit` + host equality check, plus dataset/space rejection, is the minimal fix.

## Beliefs

- `resolve-repo-id-uses-substring-split` — URL detection in `reasons/hf.py:39` is implemented as `repo_id.split("huggingface.co/", 1)`, not host-anchored parsing.
- `non-hf-host-with-substring-is-accepted` — Any URL whose path/query contains `huggingface.co/` (e.g. `https://not-huggingface.co/org/repo`) is silently normalized to `org/repo` and routed to the real HF host.
- `datasets-prefixed-url-produces-org-datasets` — `https://huggingface.co/datasets/org/repo` resolves to `"datasets/org/repo"`, causing `create_repo` to set `organization="datasets"` and `upload_file` to hit the model API path with a fake org.
- `resolve-repo-id-output-is-leaked-to-callers` — The resolved id is echoed as both `result["repo_id"]` and `"url": f"https://huggingface.co/{parsed_id}"` at `reasons/api.py:2470`, so parse errors surface as wrong user-visible URLs.
- `datasets-path-handling-is-absent` — The `/datasets/` search across the repo returns zero matches, so no layer of the stack (parser, API, CLI, tests) special-cases dataset URLs.
