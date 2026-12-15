---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Authentication, qualifiers such as `org:` and `language:`, rate limits, and pagination.

# Authentication, Qualifiers, Rate Limits, and Pagination

Short version up front: **Auth and pagination are implemented; `org:`-style qualifiers exist only in a limited repo-name form; `language:`-style qualifiers and rate-limit handling are not present in the observed code.** Details below, with pointers.

## Authentication

All HuggingFace auth lives in `reasons/hf.py`, and it uses a clean precedence chain.

### Token resolution
`_resolve_token` (`reasons/hf.py:14-24`) picks a token in this order:

1. Explicit argument (`token`)
2. `HF_TOKEN` environment variable
3. Cached credential file at `~/.cache/huggingface/token`

```python
def _resolve_token(token: str | None = None) -> str | None:
    if token: return token
    token = os.environ.get("HF_TOKEN")
    if token: return token
    token_path = Path.home() / ".cache" / "huggingface" / "token"
    if token_path.exists():
        return token_path.read_text().strip()
    return None
```

The tests in `tests/test_import_hf.py:TestResolveToken` (`test_explicit_over_env`, `test_env_var`, `test_cached_file`, `test_no_token_returns_none`) lock this precedence down — including that explicit beats env, which is the ordering people usually get wrong.

### Applying the token
- `download_network` (`reasons/hf.py:57-90`) resolves the token and, if present, sets `Authorization: Bearer <token>` (lines 70-73). If no token resolves, the header is omitted entirely — `tests/test_import_hf.py:test_no_auth_header_without_token` asserts `req.has_header("Authorization")` is false.
- `create_repo` (`reasons/hf.py:92-133`) **requires** a token (non-optional parameter), always sends `Bearer`, and treats `409` as "repo already exists" and `401` as a fatal auth failure.
- `upload_file` sends the same `Bearer` header in a `PUT` to `/api/models/{id}/upload/main/{path}`.

### Error semantics
Auth failures raise `RuntimeError` with a human hint, not a custom exception type:
- `download_network`: 401 → `"Authentication required for {parsed_id}. Run 'huggingface-cli login' or pass --token."` (lines 82-86); 404 → `"...file not found"`.
- `create_repo`: 401 at line 118-121.
- `upload_file`: 401 at lines 200-204 (pattern identical).

There is no token *validation* step — auth is exercised implicitly on the first real request. Private repos are supported simply by supplying a token with read scope; `create_repo(..., private=True)` sets the visibility at creation.

## Qualifiers such as `org:` and `language:`

**There is no search-query DSL with `org:` / `language:` qualifiers in the observed code.** The grep for `(org:|language:|author:|filter=)` returned 10 hits, and every one is either a Python `_filter` parameter or CLI *help text*, not a parsed query operator:

- `reasons/derive.py:439` — `max_depth_filter` (prompt-building logic, unrelated).
- `reasons/cli.py:329` — `defeater_type_filter` argument.
- `reasons/cli.py:468` — `status_filter` (a distinct filtering feature — see below).
- `reasons/cli.py:1714` — bumps `min_depth`/`max_depth_filter` through to derive.
- `reasons/cli.py:3802, 3809` — help strings: `"...default org: EEM-Hub"`, describing the *repo* default, not a query qualifier.

### The closest thing to `org:` — repo resolution
The only "org" concept is in `resolve_repo_id` (`reasons/hf.py:27-49`):

| Input | Output |
|-------|--------|
| `ddia-expert` | `EEM-Hub/ddia-expert` (default org) |
| `myuser/my-eem` | `myuser/my-eem` (explicit org preserved) |
| `https://huggingface.co/org/repo` | `org/repo` (URL stripped) |

The default org is overridable via `REASONS_HF_ORG`, and `_parse_repo_id` (line 51-56) delegates to it so download/upload/create all share the same behavior. `tests/test_import_hf.py:TestParseRepoId` covers `user/repo`, `https://`/`http://` URLs, trailing slash stripping, and rejection of non-HF URLs (`"Not a HuggingFace URL"`).

### The closest thing to filtering/qualifiers — tag filters
`_filter_by_tags` (`reasons/api.py:~78-105`) implements a qualifier-like system, but over *internal tags*, not a query language:
- Recognized keys: `topic`, `status`, and generic `tag`
- Prefix keys auto-prefix and use `contains`; `tag` uses exact match
- **Semantics: AND across filter groups, OR within a group** (documented in the docstring)

The callers (`status_filter` at `cli.py:468`, `defeater_type_filter` at `cli.py:329`) are separate filtering paths, not unified query qualifiers.

### What's missing
There is no `language:` qualifier anywhere: no enumeration, no ISO-639 handling, no field on the node model in the observed code (`add_node` in `reasons/api.py` takes `node_id, text, sl, cp, unless, label, source, source_url, namespace, any_mode, access_tags, example, source_type, accepted_pr` — no language). If `language:` is expected, **the observations are insufficient** — that feature does not appear to exist in the inspected surface.

## Rate Limits

**No rate-limit handling exists in `reasons/hf.py`.**

The grep for `(rate.?limit|429|Retry-After|backoff|retry|sleep)` produced only two matches, both in tests:
- `tests/test_ask.py:226` — `test_retry_no_results_preserves_initial_beliefs`, which is about the *ask* pipeline retrying an empty result, not HTTP.
- `tests/test_network_cache.py:93` — `time.sleep(0.05)` used to differentiate file mtimes.

Concretely, `download_network` special-cases only `401` and `404`; every other `HTTPError` is re-raised raw (`raise` at line 90). `create_repo` special-cases `409` and `401`, and maps anything else to `RuntimeError(f"Failed to create repo ...: HTTP {e.code}")`. `upload_file` special-cases `401` and maps the rest to `RuntimeError`.

So if the Hub returns `429 Too Many Requests` or a `Retry-After` header, the code will:
- Surface it as a bare `HTTPError` (download), or
- Wrap it in `RuntimeError` with the numeric status (create/upload).

There is no exponential backoff, no jitter, no `Retry-After` honoring, and no request throttling. For a publishing flow that pushes multiple files, this is the most likely operational pain point. If you need reliable publishing, this is the spot to extend.

## Pagination

Pagination exists in **two unrelated senses**, and you almost certainly care about the second.

### 1. HF-side pagination: none
`reasons/hf.py` performs a single `urlopen(req, timeout=30)` per artifact (`network.json`, a repo-create POST, one file PUT). There's no `Link:` header following, no `cursor` parameter, no `next_page` handling. `download_network` fetches one file; listing-related HF endpoints (if any) are not exercised here.

### 2. API/MCP query pagination: `limit` + `offset`
The public API and the MCP server expose `limit`/`offset` parameters and slice **in-memory result lists** — this is not SQL cursor pagination.

Pagination sites in `reasons/api.py`:
- `~787` — `offset: int = 0` parameter; `852-853` does `if offset: nodes = nodes[offset:]`.
- `~3243` — `offset` parameter; `3268` documents `"offset: number of matched results to skip (default: 0)"`; `3273` notes limit/offset are appended to the underlying query; `3341-3342` does `if offset: matched_ids = matched_ids[offset:]`.
- `~3850` — `offset` parameter; `3860` does `offset = max(0, offset)` (clamps negatives); `3884` forwards to the SQL builder; `3965` does `nodes = nodes[offset:offset + limit]`.

MCP exposure (`reasons/mcp_server.py`):
- `~59, 68, 71` — tool signature and docstring for `limit`/`offset`, forwarded as `limit=limit or None, offset=offset`.
- `~102, 111, 118-119` — same on a second tool.
- `~589` — `api.topics(limit=limit, db_path=...)` (limit-only variant).

Also note `reasons/api.py:3990` dispatches to a Postgres backend via `_pg_dispatch(..., "topics", limit=limit)`, so the same `limit`/`offset` contract is expected to hold across SQLite and Postgres implementations.

**Contract implied by the code:**
- `limit` is the maximum count; `offset` is a skip count (default 0, clamped to ≥0 at `api.py:3860`).
- Slicing is applied to `matched_ids` / `nodes` — the identifier list — before the final node lookup, which keeps output deterministic and avoids transporting full node objects for skipped results.
- There is **no `has_more` / `next_page` / `cursor` token** returned; callers must detect end-of-stream by receiving fewer than `limit` results.

`reasons/ask.py:237` and `reasons/api.py:1092` use `conn.cursor()` — that is a plain SQLite query cursor, **not** pagination state, and should not be confused with the `offset` mechanism.

## Topics to Explore

- [file] `reasons/hf.py` — Read the full 167-line module end-to-end; it's small and the auth/error-handling contract is easier to reason about than the grep view suggests.
- [function] `reasons/api.py:_filter_by_tags` — The only qualifier-like filtering that actually exists; worth understanding its AND/OR semantics before proposing a `language:` field.
- [general] `rate-limit-and-retry-policy` — Confirm whether any higher layer (CLI, MCP server, scheduler) wraps `hf.py` calls in retries; the module itself is silent on this.
- [function] `reasons/api.py:import_hf` — See how `download_network` is wired into API calls and what it does with 401/404 outcomes; the tests at `tests/test_import_hf.py:TestImportHfApi` are the spec.
- [general] `postgres-backend-parity` — `_pg_dispatch` at `api.py:~210` routes `limit`/`offset` into `PgApi`; verify the Postgres implementation honors the same clamping and slicing semantics as the SQLite path.

## Beliefs

- `hf-token-precedence` — `_resolve_token` resolves credentials in strict order: explicit argument, then `HF_TOKEN`, then `~/.cache/huggingface/token` (`reasons/hf.py:14-24`).
- `hf-auth-errors-are-runtime-errors` — HTTP 401 from `download_network`, `create_repo`, and `upload_file` is translated to `RuntimeError` with a `huggingface-cli login` hint; no custom exception type is raised.
- `hf-has-no-rate-limit-handling` — `reasons/hf.py` special-cases only 409 (already exists), 401 (auth), and 404 (not found); 429/`Retry-After`/backoff/retry/sleep are absent from non-test code.
- `api-pagination-is-limit-offset-slicing` — API and MCP pagination apply `limit`/`offset` slices to in-memory `matched_ids`/`nodes` lists (`reasons/api.py:852-853, 3341-3342, 3965`), returning no `has_more`/`next_page` token.
- `language-qualifier-is-absent` — No `language:` qualifier, ISO-639 handling, or `language` field exists in the observed `reasons/hf.py`, `reasons/api.py` `add_node`, or tag-filtering code; only a repo-level default `org` (`EEM-Hub`) is supported.
