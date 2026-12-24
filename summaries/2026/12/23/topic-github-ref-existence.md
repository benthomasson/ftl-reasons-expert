---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Broader search for dynamic URL construction, `requests.Session`, `urllib`, GraphQL, auth headers, and `404` handling to locate the actual existence probe.

# Where the Existence Probe Actually Lives

**TL;DR:** The probe exists — the pattern searches just failed to find it. Every one of the six scans reported `total_count: 0`, yet `reasons/hf.py` — shown almost in full — contains literal matches for `urlopen`, `e.code == 404`, `Authorization`, `Bearer`, and `.exists()`. There is **no dedicated `exists()` / `probe()` / `HfApi` / `dataset_info` function**. Remote existence is inferred in exactly two places: `download_network`'s 404 branch (read path) and `create_repo`'s 409 branch (write path).

(Line numbers below are approximate ±1 — the tool returned file content starting at line 0.)

## 1. Trust the file reads, not the pattern scans

The search results contradict themselves:

- Pattern `urlopen` → 0 matches, but `reasons/hf.py` line ~7: `from urllib.request import Request, urlopen`, with calls at ~77 and ~117.
- Pattern `404` → 0 matches, but line ~85: `if e.code == 404:`.
- Pattern `Authorization|Bearer|headers\s*=` → 0 matches, but lines ~73 and ~110.
- Pattern `exists` → 0 matches, but line ~22: `token_path.exists()`.

Whatever corpus those regexes ran against is **not the corpus the reads came from** — the scans were mis-scoped, filtered, or silently broken. The practical consequence: every "0 matches" in this report is unreliable, *including* for modules we haven't seen. Re-run scoped to the repo root, e.g. `grep -rn -E "urlopen|HTTPError|HF_BASE|Bearer" --include="*.py" .`

One side note: the URL-construction pattern `f["']https?://` would have missed `hf.py` even if the scan worked — the scheme and host are hoisted into the `HF_BASE` constant and interpolated via `f"{HF_BASE}/..."`. Constant-hoisted URLs evade naive "dynamic URL" regexes.

## 2. What the HTTP layer actually is

`reasons/hf.py` (167 lines) is the entire network stack:

- **Transport:** stdlib only — `urllib.request.Request` + `urlopen`, errors via `urllib.error.HTTPError`. No `requests`, no `Session`, no `httpx`, no `huggingface_hub` SDK, no GraphQL. Three plain REST endpoints against `HF_BASE = "https://huggingface.co"`:
  - **GET** `{HF_BASE}/{repo}/resolve/main/network.json` — `download_network` (~line 57)
  - **POST** `{HF_BASE}/api/repos/create` — `create_repo` (~line 92)
  - **PUT** (per docstring) `{HF_BASE}/api/models/{repo}/upload/main/{path}` — `upload_file` (~line 134)
- **Repo-ID normalization:** `resolve_repo_id` (~line 27) maps bare names to `EEM-Hub/<name>` (overridable via `REASONS_HF_ORG`), passes `org/repo` through, and parses full HF URLs. This determines what URL the probe actually hits.
- **Auth:** `Authorization: Bearer <token>` on all three calls, resolved by `_resolve_token` (~line 14): explicit arg → `HF_TOKEN` env → `~/.cache/huggingface/token`. Download works anonymously for public repos; `create_repo`/`upload_file` take `token: str` and therefore require it.

## 3. The two implicit existence probes

**Read path — `download_network` (~lines 57–88).** The GET against `/resolve/main/network.json` *is* the probe: success means the network exists. Its triage:

```python
except HTTPError as e:
    if e.code == 401:  raise RuntimeError("Authentication required ...")
    if e.code == 404:  raise RuntimeError(f"Repository or file not found: {parsed_id}/network.json")
    raise
```

Two consequences: (a) 404 **conflates** "repo doesn't exist" with "repo exists but lacks `network.json`" — callers cannot distinguish them; (b) anything other than 401/404 (e.g., 403 from a gated repo) escapes as a raw `HTTPError`, not the friendly `RuntimeError`. A dedicated probe would more likely be a HEAD request or a `/api/models/{repo}` lookup — neither appears here.

**Write path — `create_repo` (~lines 92–130).** Existence is answered by *attempting the operation*: HTTP 409 from `/api/repos/create` is swallowed (`pass  # repo already exists`), making creation idempotent. On publish, "does it exist?" and "create it" are the same call.

**The decoy:** the only literal `exists()` in the file — `token_path.exists()` in `_resolve_token` — is a local filesystem check for the cached token. It is not the remote probe.

## 4. What the observations can't tell us

- **`hf.py` lines 150–166 are missing.** The dump stops mid-`upload_file` at `headers={`. That tail holds the PUT's headers, method, and error handling. Seventeen lines is probably just enough to finish `upload_file` — a hidden `repo_exists`-style helper is unlikely but not impossible.
- **The callers are invisible.** If a "check before publish" or friendly not-found flow exists, it lives in whatever imports `download_network`/`create_repo` (likely a CLI module). The probe's *semantics* — how the 404 `RuntimeError` is consumed — are defined there, not in `hf.py`.
- **`reasons/check_stale.py` is a red herring** for this question: 765 lines of local SHA-256 hashing, pinned-line tracking, and git-style line numbering. No network I/O anywhere in the shown portion.

## Topics to Explore

- [function] `reasons/hf.py:upload_file` — The last 17 lines (150–166) weren't returned; confirm the PUT's headers, method, and error handling, and rule out (or discover) a hidden helper in the file tail.
- [general] `download-network-callers` — Find the module (likely a CLI) that imports `download_network` and catches its 404 `RuntimeError`; that caller is where "existence" becomes user-facing behavior like overwrite-prevention or not-found messages.
- [general] `search-scope-mismatch` — Diagnose why six regexes returned zero matches against a file that demonstrably contains them; until fixed, treat every "0 matches" result in this codebase as unreliable.
- [general] `hf-error-taxonomy` — Map how 401/404/409/403 flow through download, create, and upload; unhandled statuses (403 on gated repos, 5xx) escape as raw `HTTPError` rather than `RuntimeError`.
- [file] `reasons/check_stale.py` — Confirm it contains no HTTP and understand its local staleness model (source hashes, pinned lines), so it can be definitively excluded from the existence-probe hunt.

## Beliefs

- `search-scans-missed-hf-module` — All six regex scans reported zero matches even though `reasons/hf.py` contains literal `urlopen`, `e.code == 404`, `Authorization`, `Bearer`, and `token_path.exists()`, so the scans did not run against the code that was read.
- `hf-module-uses-only-stdlib-urllib` — `reasons/hf.py` performs all HTTP through `urllib.request.Request`/`urlopen` with `urllib.error.HTTPError` handling; it imports no `requests`, `httpx`, `huggingface_hub`, or GraphQL client.
- `download-network-maps-404-to-runtimeerror` — `download_network` raises `RuntimeError("Repository or file not found: .../network.json")` on HTTP 404, making a missing repo indistinguishable from a repo that exists but lacks `network.json`.
- `create-repo-treats-409-as-existing` — `create_repo` swallows HTTP 409 from `/api/repos/create` as "repo already exists" and returns the resolved repo id, making repo creation idempotent.
- `download-network-re-raises-unhandled-status-codes` — `download_network` converts only 401 and 404 to `RuntimeError`; every other `HTTPError` (e.g., 403 for an inaccessible private/gated repo) propagates uncaught to the caller.
