---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: The README's `POST {url}/v1/embeddings` and the `reasons embed`/`similar` commands are outbound client calls; tracing them confirms the only HTTP the package speaks is outbound, not inbound.

# The `/v1/embeddings` URL is one the package *dials*, not one it *hosts*

**Short version:** Every occurrence of `POST {url}/v1/embeddings` in this codebase documents an **outbound** request. The package acts as an HTTP *client* to a user-supplied embedding server; it never binds a port. The single HTTP code path is `http_embedder()` in `reasons/embeddings.py`, built entirely on `urllib.request` — the standard library's client — and the only module named "server" (`reasons/mcp_server.py`) speaks stdio, not HTTP.

## 1. The docs are written in client grammar

Three places reference the endpoint, and all three read as instructions for where to *send*:

- `reasons/embeddings.py:3` — module docstring: vectors are "**requested** with ``POST {url}/v1/embeddings``"
- `reasons/api.py:3416` — "Vectors **come from** an OpenAI-compatible endpoint (POST {url}/v1/embeddings)"
- `reasons/cli.py:3949` and `reasons/cli.py:3976` — `--url` help text: "Endpoint base URL; **POSTs to** {url}/v1/embeddings (or set REASONS_EMBED_URL)"

The tells: the URL is a `{url}` placeholder the *user* fills in (a server never needs to be told its own address), the verbs are request-direction, and the fallback is an environment variable (`REASONS_EMBED_URL`) — configuration for where to *connect*. (The README itself wasn't captured by the observations — see "Gaps" — but the identical phrasing lives in the module and API docstrings, and the CLI help mirrors it.)

## 2. Trace: CLI flag → URL → one outbound POST

Following `reasons/embeddings.py` top to bottom, every stage is client-side:

1. **Resolution** — `resolve_url()` (just before line 99) raises `EmbeddingError` if neither `--url` nor `REASONS_EMBED_URL` is set, and the error text names who runs the server: *"e.g. http://localhost:8080 for a local llama.cpp server"*. The embedding service is someone else's program; this package just needs its address. `REASONS_EMBED_API_KEY`, if set, becomes an `Authorization: Bearer` header — a credential the package *presents*, never one it verifies.

2. **Destination construction** — `endpoint_url()` (`embeddings.py:99–105`) normalizes any base onto a URL ending in `/v1/embeddings` (trailing slashes, a base already ending in `/v1`, etc.); `tests/test_embeddings.py:135–138` pin all four cases.

3. **The wire** — `http_embedder()` (immediately after `endpoint_url`) returns a closure containing the only networking in the package:

   ```python
   request = urllib.request.Request(endpoint, data=body, headers=headers, method="POST")
   with urllib.request.urlopen(request, timeout=timeout) as response:
       raw = response.read()
   ```

   `urllib.request.urlopen` is the stdlib HTTP **client** entry point. There is no bind/listen/accept anywhere. The module's imports are `urllib.request`/`urllib.error` and nothing else network-related (the docstring's "using only the standard library" explains the absence of `requests`/`httpx`). Every error path is client semantics: `HTTPError` ("returned HTTP {code}"), `URLError`/`TimeoutError`/`OSError` ("did not answer"). Even `DEFAULT_TIMEOUT = 60.0` is a client knob — how long *we* wait for *them*.

4. **Response validation** — `parse_response()` enforces the OpenAI wire contract (`data` list, one entry per input, `index` 0..n-1, float `embedding`s); vectors are L2-normalized before storage.

5. **Similarity stays local** — per the module docstring, cosine similarity is plain Python over stored vectors. `reasons similar` uses HTTP only to embed the query text through the same `http_embedder()` path; the comparison itself never touches the network.

The two CLI commands funnel through this one transport: the `--url` options at `cli.py:3949` and `:3976` belong to `reasons embed` and `reasons similar` — `embed` posts stored node texts and persists vectors; `similar` posts the query and scores locally. Even the module's quirks are client quirks: texts go **one per request by default** (`DEFAULT_BATCH_SIZE = 1`), with batching unlocked only after a fidelity check, because a multi-slot llama.cpp server returned corrupted batched vectors. You write that workaround when you're the client.

## 3. Nothing listens

Two independent lines of evidence:

- **Greps come up empty.** The search for `HTTPServer|BaseHTTPRequestHandler|Flask|FastAPI|uvicorn|socketserver|serve_forever|wsgiref|listen(` matched nothing.
- **Import blocks are clean.** Direct reads show `reasons/api.py` importing copy/json/logging/os/re/sqlite3/sys plus internal modules — no sockets; `reasons/mcp_server.py` importing only json, os, and `mcp.server.fastmcp`.

The one module named "server" — `reasons/mcp_server.py` — is a **stdio** server: its docstring says it "exposes belief network tools over stdio," it's launched as a subprocess (`claude mcp add reasons -- reasons-mcp`), and it locates its database by walking up from the cwd (`_find_db()`). FastMCP here is not FastAPI — no port, no HTTP. So the package's full interface surface is: CLI argv, Python function calls, SQLite files, and stdin/stdout JSON-RPC. HTTP appears in exactly one role: outbound.

## 4. The tests prove the arrow's direction

`tests/test_embeddings.py:162` and `:194`:

```python
assert sent["url"] == "http://localhost:9/v1/embeddings"
```

The tests replace the transport with a recording fake and assert on what the code **sent** — aimed at `localhost:9`, the discard port, where nothing ever listens. A test for an HTTP server needs a listening socket; these need none, because the code under test never serves.

## Deployment takeaway

Running this package opens no ports. Its network behavior is opt-in and egress-only: configure embeddings and your process makes outbound calls to whatever `REASONS_EMBED_URL` points at. Trust flows outward — that endpoint receives every belief text you embed, and `REASONS_EMBED_API_KEY` travels *out* as a bearer token.

## Gaps in the observations

- The README-scoped grep returned 0 matches, so the README text itself wasn't observed; the claim rests on identical phrasing at `embeddings.py:3`, `api.py:3416`, and `cli.py:3949/3976`.
- The grep meant to capture the `embed`/`similar` subcommand definitions also returned 0 — even though `cli.py:3949/3976` visibly contain "embeddings" in help text. Those searches were evidently mis-scoped, so mapping those two `--url` options to `embed`/`similar` is a strong inference, not a sighting of the `add_parser` wiring.
- Likewise, `http_client_library_usage` reported 0 matches for `urllib` even though `embeddings.py` visibly imports it — don't read those zero counts as absence. The zero count on *server* libraries is corroborated by the clean import blocks, so that conclusion stands.
- Only 200 of `embeddings.py`'s 452 lines were read; the remainder (fidelity check, storage, similarity loop) is inferred HTTP-free from the docstring's design notes.
- `reasons/pubsub.py`, imported by `api.py` (`pubsub.publish`, `pubsub.compute_changes`), was never inspected — the one remaining module that could hide a transport (nothing suggests it does, and it wouldn't be HTTP).

## Topics to Explore

- [function] `reasons/embeddings.py:http_embedder` — The package's single HTTP touchpoint; read the closure to see the request build, auth header handling, and the three error paths, all phrased from the caller's side.
- [file] `reasons/cli.py` — Around lines 3949 and 3976 sit the `--url` options for `embed`/`similar`; find the `add_parser` wiring and handlers to close the one unverified link in the chain (CLI flag → `http_embedder`).
- [file] `reasons/mcp_server.py` — The only "server" in the package; confirm the stdio transport and see how its tools are thin wrappers over `reasons/api.py` with no sockets involved.
- [file] `reasons/pubsub.py` — Imported by `api.py` for change events; verify its transport is local (file/in-memory) so "no inbound network" holds beyond the HTTP-library greps.
- [file] `tests/test_embeddings.py` — Lines 135–194 show the fake-transport pattern: intercepting the outbound call, recording the sent URL, and pinning response parsing with no live server.

## Beliefs

- `http-embedder-is-the-only-http-code` — `reasons/embeddings.py:http_embedder` is the package's sole HTTP code path: it builds a `urllib.request.Request` with `method="POST"` and calls `urllib.request.urlopen` against the resolved `/v1/embeddings` endpoint; no module binds or listens on a socket.
- `embedding-endpoint-is-always-external` — `resolve_url()` raises `EmbeddingError` unless `--url` or `REASONS_EMBED_URL` names an external OpenAI-compatible server (e.g. a local llama.cpp at localhost:8080); the package never starts one itself.
- `endpoint-url-normalizes-to-v1-embeddings` — `endpoint_url()` maps bare hosts, trailing slashes, `/v1` bases, and full paths onto a URL ending in `/v1/embeddings`, as pinned by the four assertions at `tests/test_embeddings.py:135–138`.
- `mcp-server-transport-is-stdio` — The FastMCP server in `reasons/mcp_server.py` runs as a stdio subprocess (`claude mcp add reasons -- reasons-mcp`) reading a local `reasons.db`; it opens no port and adds no HTTP surface.
- `embed-api-key-is-an-outbound-credential` — `REASONS_EMBED_API_KEY` is attached as an `Authorization: Bearer` header on outbound embedding requests; it is a secret the package sends, never one it verifies inbound.
