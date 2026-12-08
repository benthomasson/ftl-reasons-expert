---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# File: tests/test_embeddings.py

## Purpose

`tests/test_embeddings.py` is the regression/acceptance suite for the embeddings feature. It validates semantic search over stored embedding vectors, including:

- Low-level vector utilities: packing/unpacking, cosine similarity, endpoint URL normalization.
- HTTP embedding client behavior: request/response shape, auth, errors, index validation.
- API-level embedding ingestion: storing vectors, idempotence, stale text detection, model separation, batching, fidelity checks, pruning.
- Similarity search: ranking, filters, visibility, OUT nodes, missing/stale vectors, query prefixes.
- Formatting and CLI behavior for `embed` and `similar`.

The file explicitly avoids real network calls. It uses a deterministic fake embedder injected through the API, monkeypatches `emb.http_embedder`, and patches `urllib.request.urlopen` for HTTP-client tests.

## Key Components

### Test doubles

- `VOCAB` — Fixed vocabulary used by `FakeEmbedder.vector`: `["cache", "parser", "network", "disk", "memory", "query"]`.
- `FakeEmbedder`
  - Callable embedder: `__call__(texts)` records every request in `self.calls` and returns deterministic vectors.
  - `vector(text)` lowercases text, replaces `.` with spaces, splits into words, counts vocabulary words, and appends a constant `0.1`.
  - `embedded` property flattens all recorded texts, useful for asserting exactly what was embedded.
- `AlteringEmbedder`
  - Subclass of `FakeEmbedder`.
  - For multi-input requests, adds `0.5` to every component, simulating servers whose batched embeddings differ from single-text embeddings.
  - Used to test fidelity-check failure and `FidelityError`.

### Fixtures and helpers

- `clean_env(monkeypatch)` — Autouse fixture deleting `ENV_URL`, `ENV_MODEL`, `ENV_QUERY_PREFIX`, and `ENV_API_KEY` before every test, preventing environment leakage.
- `db_path(tmp_path)` — Creates isolated SQLite DB, calls `api.init_db`, and inserts three known nodes:
  - `cache-flush`
  - `parser-strict`
  - `disk-io`
- `fake()` — Returns a fresh `FakeEmbedder`.
- `_set_text(db_path, node_id, text)` — Directly mutates storage via `Storage.load()/save()` to simulate changed text, then calls `api.clear_network_cache()`.
- `_remove_node(db_path, node_id)` — Directly deletes a node from storage to test orphan-vector pruning.
- `run_cli(*args, db_path=None)` — Builds `sys.argv`, patches `sys.argv`, stdout, stderr, calls `reasons.cli.main`, catches `SystemExit`, and returns `(stdout, stderr, exit_code)`.

### Test classes

- `TestVectors`
  - `emb.pack`/`emb.unpack` round-trip.
  - `emb.cosine` behavior including zero vector => `0.0`.
  - `emb.cosine_scores` over packed blobs.
  - `emb.endpoint_url` normalization for base URLs ending in `/`, `/v1`, or `/v1/embeddings`.

- `TestHttpEmbedder`
  - Verifies request URL, JSON body `{"model": ..., "input": [...]}`, timeout, and optional `Authorization: Bearer ...`.
  - Verifies environment-provided URL and API key.
  - Verifies error wrapping for missing endpoint, `URLError`, `TimeoutError`, `HTTPError`, invalid JSON, wrong vector count, and bad response indices.
  - `emb.parse_response` must reject duplicate/out-of-range/non-integer/`None`/boolean indices and reorder vectors by index.

- `TestEmbedNodes`
  - Tests `api.embed_nodes`.
  - Verifies stored vectors are normalized, dimensioned, model-tagged, and accompanied by `text_hash`.
  - Verifies idempotence, stale-text re-embedding, `force=True`, model separation, batching, fidelity checks, zero-vector rejection, dimension consistency, status/visibility filtering, pruning of removed node vectors, and PG unsupported behavior.

- `TestSimilar`
  - Tests `api.similar`.
  - Verifies ranking, `top`, query prefix precedence, OUT filtering, `include_out`, `visible_to`, missing/stale reporting, dimension errors, and `embed_missing`.
  - Confirms default search only embeds the query and does not silently embed missing/stale nodes.

- `TestFidelity`
  - Tests `emb.fidelity_check` and `api.embed_check`.
  - Faithful embedder passes with cosine `1.0`.
  - Altering embedder fails unless threshold is lowered.
  - Requires at least two texts.
  - `embed_check` writes nothing to the DB; uses stored texts when available, otherwise `SAMPLE_TEXTS[:4]`.

- `TestFormats`
  - Tests `emb.format_similar` for `markdown`, `json`, and `names-only`.
  - Verifies empty result formats to `"No results found."` for markdown/names-only.

- `TestCli`
  - Tests `embed` and `similar` CLI commands via `run_cli`.
  - Covers output text, JSON/names-only/markdown formatting, missing-vector guidance, `--show-out`, status/visibility flags, dimension errors, default batch size, failed fidelity checks, `--check` exit codes, endpoint errors, and `--pg` rejection.

## Patterns

- **Dependency injection for embeddings**: tests pass a callable `embedder=` into `api.embed_nodes`/`api.similar`, avoiding real HTTP.
- **Test doubles**: `FakeEmbedder` and `AlteringEmbedder` are deterministic in-memory stand-ins.
- **Monkeypatching at boundaries**: env vars via `monkeypatch`, CLI args/stdio via `patch.object`, HTTP via `patch("urllib.request.urlopen")`, and CLI embedder via `monkeypatch.setattr(emb, "http_embedder", ...)`.
- **Fixture-driven setup**: temp SQLite DB, known nodes, clean environment, fake embedder.
- **Direct storage inspection**: tests query `node_embeddings` with `sqlite3` to verify persistence contracts.
- **Parametrization**: bad response indices are tested with `@pytest.mark.parametrize`.
- **Arrange/Act/Assert**: each test resets state via fixtures and asserts concrete API results, stored state, CLI output, and exit codes.

## Dependencies

### Depends on

- Standard library: `io`, `json`, `sqlite3`, `sys`, `urllib.error`, `StringIO`, `unittest.mock.patch`.
- `pytest`.
- Project modules:
  - `reasons.api` for `init_db`, `add_node`, `retract_node`, `embed_nodes`, `similar`, `embed_check`, `clear_network_cache`.
  - `reasons.embeddings as emb` for low-level vector functions, HTTP embedder, env constants, errors, formatting, fidelity, `SAMPLE_TEXTS`.
  - `reasons.cli.main` for CLI execution.
  - `reasons.storage.Storage` for direct DB mutation in helpers.

### Imported by

- No production code imports this module. It is discovered and executed by `pytest`.

## Flow

Typical API test flow:

1. `clean_env` deletes embedding-related environment variables.
2. `db_path` initializes a temp SQLite DB and inserts three known nodes.
3. `FakeEmbedder` is passed into `api.embed_nodes`.
4. `embed_nodes` computes/compares text hashes, probes model dimension, selects nodes by status/visibility, optionally runs fidelity checks, embeds missing/stale texts, normalizes vectors, and stores packed blobs.
5. `api.similar` embeds the query, loads stored vectors, filters by visibility/truth value, computes cosine scores, sorts results, and reports `missing`/`stale` counts.
6. Tests assert returned dicts, stored rows, fake embedder call history, and formatted output.

HTTP flow:

1. `emb.http_embedder(url, model, timeout, api_key)` returns a callable embedder.
2. On call, it builds a request to `endpoint_url(url)`, sends JSON with `model` and `input`, optionally adds `Authorization: Bearer <key>`.
3. `urllib.request.urlopen` is patched in tests.
4. `emb.parse_response` validates response length and strict `index` values, reorders vectors, and returns them.
5. Failures are wrapped as `EmbeddingError`.

CLI flow:

1. `run_cli` patches `sys.argv`, stdout, stderr, and calls `main`.
2. Tests patch `emb.http_embedder` so CLI commands use the fake embedder.
3. `main` either returns normally or raises `SystemExit`; `run_cli` captures exit code.
4. Tests assert stdout, stderr, exit code, and storage state.

## Invariants

- Stored vectors are normalized: unpacked vector norm is approximately `1.0`.
- Each embedding row records `node_id`, `model`, `dim`, packed `vector`, and `text_hash`.
- Embedding identity is `(node_id, model)`; different models coexist independently.
- Unchanged text for the same model is “current” and not re-embedded.
- Changed text hash makes a vector “stale”.
- Missing/stale vectors are reported by `similar` but not embedded unless `embed_missing=True`.
- All vectors for a given model must share the same dimension.
- Dimension is checked even when no new texts need embedding, via an endpoint probe.
- Zero vectors are rejected.
- Batch size defaults to `1`; fidelity checking is relevant when batching.
- When fidelity checking is enabled and `batch_size > 1`, batched outputs must match individual outputs within the fidelity threshold.
- Fidelity failure occurs before storing any vectors.
- `parse_response` requires each response item to have a unique integer index in `[0, n)` and exactly cover the request count. Booleans are rejected.
- `endpoint_url` normalizes base URLs to end with `/v1/embeddings`.
- `api.similar` excludes OUT nodes by default; `include_out=True` includes them with `truth_value == "OUT"`.
- `visible_to` and access tags filter embedded/searched nodes.
- API `status` accepts only supported values; `"STALE"` is rejected.
- PG-backed embedding/search is not supported and raises `NotImplementedError`.

## Error Handling

- `emb.EmbeddingError` is raised for:
  - Missing endpoint/model configuration.
  - Endpoint not answering, timeout, HTTP errors.
  - Invalid JSON.
  - Wrong vector count.
  - Bad response indices.
  - Zero vectors.
  - Dimension mismatches.
- `emb.FidelityError` is raised when batched embeddings differ from individual embeddings; tests assert the message recommends `--batch-size 1` and “single slot”.
- `ValueError` is raised for invalid API `status` values and for `fidelity_check` with fewer than two texts.
- `NotImplementedError` is raised for PG-backed `embed_nodes`/`similar`.
- CLI converts expected failures into exit code `1` and error text on stderr:
  - Missing endpoint similar: `"Error: no embedding endpoint configured"`.
  - Missing endpoint embed: mentions `REASONS_EMBED_URL`.
  - Endpoint connection failure: `"did not answer"`.
  - Dimension change: reports new/existing dimensions.
  - PG usage: `"not supported with --pg"`.
- `embed --check` exits `0` on pass and `1` on fidelity failure.
- `similar` with missing vectors exits `0`, prints guidance to stderr, and outputs `"No results found."` unless `--embed-missing` is used.

## Topics to Explore

- [file] `reasons/embeddings.py` — Core implementation of packing, cosine scoring, HTTP embedder, fidelity check, formatting, and environment constants.
- [function] `reasons/api.py:embed_nodes` — Orchestrates node selection, dimension probing, batching, fidelity checks, storage, and vector pruning.
- [function] `reasons/api.py:similar` — Implements query embedding, vector loading, filtering, ranking, and missing/stale reporting.
- [file] `reasons/cli.py` — Wires `embed`/`similar` commands, output formats, stderr guidance, and exit-code mapping.
- [file] `reasons/storage.py` — Defines SQLite persistence and the `node_embeddings` schema used by these tests.

## Beliefs

- `fake-embedder-records-calls` — `FakeEmbedder` appends every input list to `calls` and exposes flattened texts through `embedded`, enabling batching and query-prefix assertions.
- `embedding-storage-normalizes-and-hashes-vectors` — `node_embeddings` rows store model, dimension, packed normalized vector, and text hash; tests verify unit norm and hash equality.
- `fidelity-check-blocks-altered-batches` — When `batch_size > 1` and fidelity is enabled, `api.embed_nodes` runs a fidelity check and raises `FidelityError` before storing any vectors if batched outputs differ from individual outputs.
- `similar-reports-missing-and-stale-without-embedding-by-default` — `api.similar` returns `missing` and `stale` counts and only embeds the query unless `embed_missing=True`.
- `http-response-index-contract-is-strict` — `emb.parse_response` rejects duplicate, out-of-range, non-integer, `None`, and boolean indices, and reorders vectors by the supplied index.
