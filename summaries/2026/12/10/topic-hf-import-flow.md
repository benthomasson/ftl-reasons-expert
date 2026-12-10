---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Follow `reasons/hf.py:download_network` → `reasons/api.py:import_json` to see how a remote JSON string becomes a `Network`.

# Remote JSON → `Network`: following the import path

## 1. `reasons/hf.py:download_network` (line 57)

This function is deliberately narrow: it fetches bytes over HTTPS and returns them as a `str`. It does **not** parse JSON, validate schema, or touch `Network`.

Step by step:

1. **Repo ID normalization** — `_parse_repo_id` (line 39, ~line 51 definition) delegates to `resolve_repo_id` (line 21). That function:
   - Strips whitespace and trailing `/`.
   - Accepts a full URL (`https://huggingface.co/org/repo` → `org/repo`) and raises `ValueError` for non-HF URLs.
   - If the ID already contains `/`, returns it unchanged.
   - Otherwise prefixes the default org: `ddia-expert` → `EEM-Hub/ddia-expert` (overridable via `REASONS_HF_ORG`).

2. **URL construction** — a fixed path: `f"{HF_BASE}/{parsed_id}/resolve/main/network.json"`, where `HF_BASE = "https://huggingface.co"`. The filename `network.json` and branch `main` are hard-coded — the repo is expected to publish exactly one network artifact.

3. **Token resolution** — `_resolve_token` (line 12) checks, in order:
   explicit argument → `HF_TOKEN` env var → `~/.cache/huggingface/token`. If found, sets `Authorization: Bearer <token>`.

4. **Fetch** — `urllib.request.Request` + `urlopen(req, timeout=30)`, then `resp.read().decode("utf-8")`. Return type is `str` (docstring: *"JSON string of the network"*).

5. **Error semantics** — only two HTTP codes are translated:
   - `401` → `RuntimeError("Authentication required ... Run 'huggingface-cli login' or pass --token.")`
   - `404` → `RuntimeError("Repository or file not found: ...")`
   - Any other `HTTPError` is re-raised bare; `URLError`/`TimeoutError` propagate untouched. So callers must handle both `RuntimeError` and urllib exceptions.

**Key invariant:** at the boundary, the payload is an opaque UTF-8 string of unknown validity.

## 2. The gap: `reasons/api.py:import_json` (line 2176, body not visible)

The observations only include the first 500 of `api.py`'s 6702 lines, so line 2176 is **outside the returned slice**. We have the definition line only:

```python
def import_json(json_file: str, db_path: str = DEFAULT_DB,
```

Two things worth flagging:

- The trailing comma means there are **additional parameters** we cannot see (likely `force`, `pg_conninfo`, `domain_id` — the pattern every other `api.py` function follows, e.g. `init_db` at line ~230 and `add_node`).
- The first parameter is named **`json_file: str`**, not `json_string`. This is the crux of the ambiguity: either `import_json` accepts a filesystem path (meaning the caller must first persist `download_network`'s string to disk), or the name is legacy and it accepts the raw string (detecting `{...}` vs a path, or trying `Path.exists()`). **The observations cannot settle this.**

The zero-hit result for `find_json_deserialization_helpers` (pattern `json\.loads|from_json|from_dict|deserialize`, count 0) is *not* evidence that no deserializer exists — `hf.py` itself imports `json` and calls `json.dumps`, and `api.py` line 12 imports `json`. The search was evidently scoped narrowly. Treat that result as inconclusive.

## 3. What `import_json` must reconstruct (`reasons/network.py`)

Whatever the string/path resolution, the target object is a `Network` (line 17). From the visible `Network` code we can enumerate exactly what a deserializer has to rebuild:

- **Container state**: `self.nodes: dict[str, Node]`, `self.nogoods: list[Nogood]`, `self.repos: dict[str, str]`, `self.log: list[dict]`, `self.meta: dict[str, str]` (schema_version, project_name). A faithful import must populate all five — the DB schema in `storage.py` (`PROPOSALS_SCHEMA` is imported at `api.py` line ~21) presumably maps to these.
- **Nodes**: `Node` requires `id`, `text`, `justifications`, `source`, `source_url`, `source_hash`, `date`, `metadata`, plus the timestamp fields (`created_at`, `updated_at`, `reviewed_at`, `verified_at`, `retracted_at`). `Network.add_node` (line 62) is the canonical constructor and does four things beyond instantiation: registers the node in antecedents'/outlists' `dependents` sets, computes Merkle hashes (`compute_text_hash`, `compute_content_hash`), calls `_inherit_access_tags`, and computes the initial truth value.
- **Truth values**: `add_node` **recomputes** truth from justifications (premise → `"IN"`). An import that wants to preserve a retracted/`OUT` state cannot just call `add_node` — it must also replay `metadata["_retracted"]`, `retracted_at`, and any `reason`/`retract_reason` fields, or set `truth_value` directly.
- **Reverse index**: `_rebuild_dependents` (line 30) exists precisely for this — it wipes and rebuilds every node's `dependents` set from justifications. A deserializer that constructs `Node` objects directly (bypassing `add_node`) would need to call it, and `verify_dependents` is the consistency check for that.
- **Persistence + cache**: `api.py` caches `Network` objects in `_network_cache` keyed by `(mtime, Network)`, with `_with_network(db_path, write=True)` (line ~137) saving via `Storage.save` and refreshing the cache on `__exit__`. An import must go through that pattern (or invalidate with `clear_network_cache`) or subsequent read calls in the same process will serve stale data.

### Sketch of the likely path (subject to confirmation)

```
download_network(repo_id)          → JSON string
        │
        ▼
import_json(json_file=…)           → resolve string vs path
        │
        ▼
json parse → build Network (meta, repos, nodes, nogoods, log)
        │
        ▼
Storage(db_path).save(network)     → SQLite rows
        │
        ▼
_network_cache[db_path] = (mtime, network)
```

## What's missing to complete the answer

To describe the second half definitively, the following are needed:

1. `api.py` lines 2176–2320 (or wherever `import_json` ends) — the actual parameter list and body.
2. `reasons/storage.py` — `Storage.load` / `Storage.save` and `PROPOSALS_SCHEMA`; whether import writes rows or reuses `save`.
3. `reasons/__init__.py` (or a models module) — `Node`, `Justification`, `Nogood` constructor signatures, since `Network` imports them at line 14.
4. The CLI/tool call site that chains `download_network(...)` into `import_json(...)` — this settles the string-vs-path question.

---

## Topics to Explore

- [function] `reasons/api.py:import_json` — The body starting at line 2176 is the missing link; confirms whether the argument is a path or a raw string, and how truth values/retractions are restored
- [file] `reasons/storage.py` — `Storage.load`/`Storage.save` and `PROPOSALS_SCHEMA` define the JSON↔SQLite mapping that import presumably reuses
- [file] `reasons/__init__.py` — `Node`, `Justification`, and `Nogood` constructors dictate the shape the deserializer must produce
- [function] `reasons/network.py:_rebuild_dependents` — The canonical reverse-index rebuild; likely called after reconstructing nodes without `add_node`
- [general] `hf-import-call-site` — Locate the CLI command that pipes `download_network`'s return value into `import_json` to resolve the string-vs-path ambiguity

## Beliefs

- `download-network-returns-unparsed-json-string` — `download_network` returns `resp.read().decode("utf-8")` verbatim and performs no JSON parsing or schema validation
- `download-network-resolves-bare-names-to-default-org` — A repo ID without `/` is prefixed with `REASONS_HF_ORG`, defaulting to `EEM-Hub`, and full HF URLs are stripped to `org/repo`
- `download-network-maps-only-401-and-404-to-runtime-error` — Other `HTTPError` codes and network-level exceptions propagate uncaught, so callers must handle `RuntimeError` and urllib exceptions separately
- `import-json-accepts-a-parameter-named-json-file` — The signature at `api.py:2176` names its first parameter `json_file: str` and has additional unseen parameters after a trailing comma
- `network-has-five-top-level-collections` — A complete `Network` reconstruction must populate `nodes`, `nogoods`, `repos`, `log`, and `meta`; omitting any yields a partial object
- `network-add-node-recomputes-truth-values` — `Network.add_node` derives `truth_value` from justifications and ignores any serialized value, so preserving retracted state requires post-construction correction
