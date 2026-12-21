---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# File: tests/test_embeddings.py

# `tests/test_embeddings.py`

## 1. Purpose

This is the test suite for the semantic-search layer of the `reasons` belief graph: embedding node texts (`reasons embed`) and searching them by cosine similarity (`reasons similar`). It covers three layers:

1. **Math/serialization primitives** in `reasons/embeddings.py` — `pack`/`unpack`, `cosine`, `cosine_scores`, `endpoint_url`.
2. **The HTTP client** `emb.http_embedder` — tested against a patched `urllib.request.urlopen`, never a real socket.
3. **Orchestration + CLI** — `api.embed_nodes`, `api.similar`, `api.embed_check`, and `reasons.cli.main`, run end-to-end against a real SQLite DB in `tmp_path`.

The module docstring states the suite's central constraint: **no network**. Every remote interaction is replaced either by injecting a deterministic fake through the API's `embedder` parameter or by monkeypatching `emb.http_embedder` / `urllib.request.urlopen`. Because the fake is deterministic (word counts over a fixed `VOCAB`), tests can assert exact rankings, exact request/batch sequences, and exact stored bytes.

## 2. Key Components

### Test doubles

- **`VOCAB`** — `["cache", "parser", "network", "disk", "memory", "query"]`; the fake embedder's feature space (7-dim vectors: 6 counts + a `0.1` constant).
- **`FakeEmbedder`** — spy + stub. `vector(text)` lowercases, replaces periods, splits, and returns per-word counts plus `0.1`. `__call__` records every batch in `self.calls`; the `embedded` property flattens them. Tests assert exact call patterns against it, e.g. `[len(c) for c in fake.calls] == [1, 1, 2, 2, 1]` in `test_batches_after_fidelity_check`.
- **`AlteringEmbedder`** — deliberately breaks batch/alone equivalence: any request with >1 text gets `+0.5` on every component, simulating embedding servers that perturb batched inputs. It exists to exercise the **fidelity gate**.

### Fixtures

- **`clean_env` (autouse)** — deletes `emb.ENV_URL`, `ENV_MODEL`, `ENV_QUERY_PREFIX`, `ENV_API_KEY` for every test, so a developer's shell can't leak configuration into the suite.
- **`db_path`** — creates `tmp_path/"reasons.db"`, then three nodes (`cache-flush`, `parser-strict`, `disk-io`) whose texts are built from `VOCAB` words so rankings are predictable.
- **`fake`** — a fresh `FakeEmbedder`.

### Helpers

- **`_set_text` / `_remove_node`** — mutate the network *under* the API via `Storage(db_path)` load/save, then call `api.clear_network_cache()`. The required cache-clear is itself evidence that `reasons.api` caches the loaded network per DB path.
- **`run_cli(*args, db_path=None)`** — in-process CLI harness: builds `sys.argv = ["reasons", ("--db", path)?, *args]`, patches `sys.stdout`/`sys.stderr` with `StringIO`, calls `main()`, catches `SystemExit`, and returns `(stdout, stderr, code)` — defaulting `code` to 0 if `main()` returns without exiting.

### Test classes and what they pin down

| Class | Contract verified |
|---|---|
| `TestVectors` | `pack` is 4 bytes/float (4-dim → 16-byte blob); `cosine` handles identity/orthogonal/opposite and returns exactly `0.0` for zero vectors; `endpoint_url` normalization (`http://h:8080`, `/`, `/v1`, full path all → `/v1/embeddings`). |
| `TestHttpEmbedder` | Request body is exactly `{"model", "input"}`; timeout propagation; `Authorization: Bearer` only when `ENV_API_KEY` is set; URL falls back to env; error mapping (`URLError`/`TimeoutError` → "did not answer", `HTTPError` → "HTTP 404", non-JSON → "invalid JSON", count mismatch → "0 vector"). `parse_response` reorders by `index` and strictly validates indices. |
| `TestEmbedNodes` | The write path: staleness, batching, fidelity, filtering, pruning, result-dict shape `{"embedded", "current", "fidelity", "removed", "model", "total"}`. |
| `TestSimilar` | The read path: ranking, `top`, query prefixing, OUT/access-tag filtering, `missing`/`stale` accounting, `embed_missing`. |
| `TestFidelity` | `emb.fidelity_check` (singles vs. batch cosines, `min`, threshold) and `api.embed_check` (read-only; source `"store"` or `"samples"` via `emb.SAMPLE_TEXTS[:4]`). |
| `TestFormats` | `emb.format_similar` markdown / json / names-only, including the empty case → `"No results found."`. |
| `TestCli` | Flag→API mapping, exit codes 0/1, stdout/stderr split, remediation hints. |

Notable details: `test_request_and_response` returns response data deliberately out of order (`index: 1` first) to prove reordering; `test_bad_indices_refused` parametrizes eight malformed index cases — duplicates (`[0,0]`, `[1,1]`), out-of-range (`[5,9]`, `[0,2]`), negative (`[-1,0]`), missing (`[0,None]`), and wrong types (`[0,"1"]`, `[0,True]` — the last meaning `parse_response` rejects bools despite `bool` being an `int` subclass).

## 3. Patterns

- **Dependency injection as the hermetic seam** — the API's `embedder` callable parameter lets most tests bypass HTTP entirely.
- **Monkeypatching at two boundaries** — `monkeypatch.setattr(emb, "http_embedder", make)` (the `patched` fixture records `(url, model, timeout)` and returns the fake) for CLI tests; `patch("urllib.request.urlopen", ...)` for transport tests.
- **Protocol-level spy assertions** — tests assert the *sequence and shape* of embedder calls, not just outcomes (`[1, 1, 2, 2, 1]`).
- **Below-API verification** — direct `sqlite3` reads of `node_embeddings` (`node_id, model, dim, vector, text_hash`) verify the storage contract independently; `test_embed_check_writes_nothing` compares raw DB bytes before/after to prove read-only behavior.
- **In-process CLI execution** with `SystemExit` capture instead of a subprocess — fast, real exit codes.
- **Cache-busting helpers** (`api.clear_network_cache()`) after raw `Storage` edits.

## 4. Dependencies

Imports (test side): `io`, `json`, `sqlite3`, `sys`, `urllib.error`, `StringIO`, `unittest.mock.patch`, `pytest`.

Modules under test, with the exact symbols exercised:

- `reasons/embeddings.py` (`emb`): `pack`, `unpack`, `cosine`, `cosine_scores`, `endpoint_url`, `http_embedder`, `parse_response`, `fidelity_check`, `format_similar`, `load_vectors`, `text_hash`, `normalize`, `EmbeddingError`, `FidelityError`, `SAMPLE_TEXTS`, `ENV_URL`/`ENV_MODEL`/`ENV_QUERY_PREFIX`/`ENV_API_KEY` (`ENV_URL` is `REASONS_EMBED_URL`, per `test_no_endpoint_error`).
- `reasons/api.py`: `init_db`, `add_node`, `retract_node`, `embed_nodes`, `similar`, `embed_check`, `clear_network_cache`.
- `reasons/cli.py`: `main` (subcommands `embed` and `similar`; global `--db`, `--pg`, `--domain-id`).
- `reasons/storage.py`: `Storage` for direct network mutation.

Nothing imports this file — it is a leaf in the dependency graph. Note the repo carries a mirrored `reasons_lib/` package; these tests target `reasons` only.

## 5. Flow

The embed flow, reconstructed from assertions:

1. `db_path` seeds 3 nodes.
2. `api.embed_nodes(model="m1", embedder=fake, db_path=...)`:
   - selects nodes (`status` filter, `visible_to` access filter);
   - diffs `emb.text_hash(text)` against stored `text_hash` → the stale set; `current` counts the rest;
   - **probe**: if nothing needs embedding but vectors exist for the model, it still sends one text to the embedder to validate the endpoint's dimension (`test_second_run_embeds_nothing` shows exactly one probe call and unchanged vectors; `test_dimension_change_without_new_text_is_an_error` shows the probe catching an 8-vs-7 dimension change);
   - if `batch_size > 1`, runs `fidelity_check` first on up to 4 sampled texts — each alone, then all together — and refuses to proceed on failure;
   - embeds remaining nodes in batches of `batch_size`;
   - validates responses (zero vectors rejected; dimension must match stored `dim`);
   - `emb.normalize`s, `emb.pack`s to float32 blobs, writes `(node_id, model, dim, vector, text_hash)` rows;
   - prunes vectors of nodes deleted from the network (`removed`); nodes merely excluded by filters keep their vectors;
   - returns the summary dict.
3. `api.similar(query, ...)`: prepends `query_prefix` (arg > `ENV_QUERY_PREFIX` > none; empty string explicitly disables), embeds the query alone, loads the model's vectors, filters OUT nodes (unless `include_out`) and access tags (`visible_to`), cosine-scores, sorts descending, truncates to `top`. Missing/stale nodes are *reported and excluded*, not silently embedded, unless `embed_missing=True` (which runs an embed pass first and adds `"embedded"` to the result).
4. `emb.format_similar(result, fmt)` renders markdown (`### <id>` / `**Score:**` / `**Status:**` / node text), JSON, or names-only.
5. CLI tests: `run_cli` → `main()` parses flags (`--url --model --timeout --batch-size --no-fidelity-check --check --status --visible-to` for embed; `--format --top --show-out --embed-missing` for similar), constructs the embedder via `emb.http_embedder(url, model, timeout=60.0, api_key=None)`, and prints results to stdout, diagnostics to stderr.

## 6. Invariants

- **Unit normalization**: stored vectors satisfy `sum(x*x) ≈ 1.0` and equal `emb.normalize(raw)`.
- **Per-`(node, model)` rows**: m1 + m2 over 3 nodes → 6 rows; models never disturb each other.
- **Staleness by content hash**: only changed texts re-embed; `force=True` overrides.
- **Dimension consistency per model**: any mismatch raises, naming both dimensions ("dimension 8" vs "dimension 7"); nothing new is stored.
- **Fidelity gate before batching**: batched embeddings must match single-text embeddings (default threshold ≈ 0.999; sampling capped at 4 texts; requires ≥2 texts). Failure raises **before any write**. Skippable via `fidelity=False` / `--no-fidelity-check`; skipped entirely when `batch_size == 1` (the default — hence `"fidelity": None` in the round-trip result).
- **No zero vectors** — rejected outright (normalization would be undefined).
- **OUT nodes and restricted access tags excluded** from both embedding (`status`, `visible_to`) and search (unless `include_out`/`--show-out` or a granted `visible_to` group).
- **Orphan pruning only on embed runs, only for deleted nodes** — filtered-out nodes keep vectors; embeddings live in their own table, so saving the network never disturbs them (`test_vectors_survive_network_save`).
- **`embed_check` is read-only** — byte-identical DB before/after; falls back to `emb.SAMPLE_TEXTS[:4]` on an empty store.
- **`status` accepts only IN/OUT at the API** (`ValueError` otherwise; the CLI also spells `"all"`).
- **PG unsupported**: `pg_conninfo` → `NotImplementedError`; CLI `--pg` → exit 1 with "not supported with --pg".

## 7. Error Handling

`emb.EmbeddingError` is the domain error, with distinctive matchable messages: "no embedding endpoint configured", "no embedding model configured", "did not answer" (URLError/TimeoutError), "HTTP 404", "invalid JSON", "0 vector", "index", "zero", "dimension N". `emb.FidelityError` carries remediation text: `"--batch-size 1"` and `"single slot"`. `ValueError` covers bad `status` values and fidelity checks with <2 texts; `NotImplementedError` covers PG.

At the CLI these become stderr messages + exit code 1; success is 0 (`run_cli` surfaces this via `SystemExit.code`). Error UX is deliberately differentiated: missing vectors trigger a remediation hint ("3 node(s) have no vector", `reasons embed --model m1`, `--embed-missing`), but a dimension mismatch does *not* — `test_dimension_change_cli` asserts `"reasons embed --model" not in err` — telling the user to fix the model rather than re-run embed.

Tests also assert failures are **transactional**: failed fidelity or dimension checks leave `emb.load_vectors(db_path, "m1") == {}` (or pre-existing rows untouched), verified in `test_altered_batches_stop_before_storing`, `test_zero_vector_is_an_error`, and `test_altered_batches_stop_the_command`.

## Topics to Explore

- [file] `reasons/embeddings.py` — The module under test: float32 `pack`/`unpack` encoding, `cosine_scores`, `http_embedder`, `parse_response`'s strict index validation, `fidelity_check`, `format_similar`, and the `ENV_*`/`SAMPLE_TEXTS` constants this suite leans on.
- [function] `reasons/api.py:embed_nodes` — The orchestrator whose behavior this suite reverse-engineers: staleness diffing, the no-op dimension probe, fidelity gating, filtering, orphan pruning, and the result-dict contract.
- [file] `tests/conftest.py` — Shared fixtures and conventions this suite deliberately does not duplicate; useful for understanding how other test files fake the API layer.
- [general] `pg-dispatch` — How `--pg`/`--domain-id` routing works and why embeddings raise `NotImplementedError` there (see `tests/test_pg_dispatch.py`, `tests/test_pg.py`).
- [file] `reasons_lib/embeddings.py` — The mirrored implementation package; determine whether `reasons/embeddings.py` is a shim and which copy actually executes.

## Beliefs

- `stored-vectors-are-unit-normalized` — Every vector written to `node_embeddings` has unit L2 norm and equals `emb.normalize` of the raw embedder output.
- `node-embeddings-keyed-by-node-and-model` — The `node_embeddings` table holds one row per `(node_id, model)` pair; runs under one model never overwrite another model's vectors.
- `fidelity-failure-prevents-any-write` — A failed batch fidelity check raises `FidelityError` before any vector is stored (`emb.load_vectors` returns `{}` afterwards).
- `similar-excludes-out-nodes-by-default` — `api.similar` filters retracted (OUT) nodes from results unless `include_out=True` (CLI `--show-out`).
- `noop-embed-run-probes-endpoint-dimension` — An `embed_nodes` run with nothing to embed still sends one probe text to the embedder and raises `EmbeddingError` if the returned dimension differs from stored vectors.
