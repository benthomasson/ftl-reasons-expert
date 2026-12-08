---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Resolve via the Elsevier *Artificial Intelligence* volume 12 index to obtain the PDF from a legitimate mirror

## Explanation

### Short answer

**The observations do not contain any code that resolves a DOI, queries the Elsevier *Artificial Intelligence* volume 12 index, or downloads a PDF from a mirror.** The behaviour you describe is not implemented in this codebase. The premise appears to be a mismatch between the question and the repository.

### What the term scan actually found

The `find_source_resolution_terms` search returned 221 matches, but every one shown is a false positive caused by the substring `resolve` / `resolved`:

| File / line | Symbol | What it actually resolves |
|---|---|---|
| `reasons/hf.py:14` | `_resolve_token` | A Hugging Face API token from env/config |
| `reasons/hf.py:27` | `resolve_repo_id` | Default-org normalisation of an HF repo id |
| `reasons/hf.py:52-54` | `resolve_repo_id` wrapper | Delegates to the above |
| `reasons/hf.py:68` | `url = f"{HF_BASE}/{parsed_id}/resolve/main/network.json"` | HF Hub "resolve" URL for `network.json` — **not a PDF** |
| `reasons/llm.py:170` | `resolve_model_cmd` | Maps a model name to a local CLI command |
| `reasons/mind_service.py:9` | `_resolve_config` | Config value resolution |
| `reasons/verify.py:57-60` | `resolve_source_path` (imported from `.check_stale`) | Local filesystem path resolution |
| `reasons/network.py:334-371` | `would_resolve` | TMS contradiction resolution (which premise to retract) |
| `reasons/mcp_server.py:47` | (docstring) "resolved database path" | SQLite DB path discovery |
| `reasons/import_agent.py:271,344` | `Path(source_path).resolve().parent` | Filesystem path canonicalisation |

The matches for `PDF`, `Elsevier`, `volume 12`, `mirror`, and `DOI` are all absent from the returned samples; only the generic `resolve` token fired.

### Direct evidence the capability is missing

1. **No HTTP/URL/download code paths.** The `grep_source_metadata` search over `source_url|source_type|url|fetch|download|http` returned `total_count: 0`. (Note: `reasons/hf.py:68` does contain a `url` variable, so this grep was evidently scoped more narrowly than the full repo — but even including `hf.py`, the only remote target is `network.json` on the HF Hub, not a PDF or DOI resolver.)

2. **`source_url` is pure metadata, never dereferenced.** The `Network.add_node` signature in `reasons/network.py` accepts:
   ```python
   source: str = "",
   source_url: str = "",
   source_hash: str = "",
   ```
   These fields are stored on the `Node` and used for staleness/quotation checks, but nothing in `add_node`, `retract`, `assert_node`, or `_inherit_access_tags` opens an HTTP connection. There is no `requests`, `urllib`, or `httpx` call tied to `source_url`.

3. **The only file-level "resolution" is local.** `reasons/verify.py:57-60` imports `resolve_source_path` from `reasons.check_stale` and calls it as:
   ```python
   path = resolve_source_path(source, db_dir=db_dir)
   ```
   This maps a node's `source` string to a path on disk — it does not fetch anything.

4. **`hf.py` is the only network-touching module, and it targets Hugging Face.** Line 68 constructs `{HF_BASE}/{parsed_id}/resolve/main/network.json` and line 70-73 attaches an `Authorization: Bearer …` header. There is no analogous builder for `https://api.elsevier.com/…`, `sciencedirect.com`, or any mirror host.

### What's missing if you wanted to build this

To implement "resolve via the Elsevier *AI* volume 12 index and fetch the PDF from a mirror," you would need code that this repo does not contain:

- A DOI → article metadata client (Elsevier API or Crossref).
- A volume/issue index traversal for *Artificial Intelligence* vol. 12.
- A mirror registry / base-URL configuration.
- A PDF downloader with content-type validation and hash recording (the repo already has `source_hash` on nodes, so a downloader could populate it).
- New CLI wiring (there is no `reasons fetch` or `reasons resolve-doi` command in the README command table at lines ~170-200).

The closest hooks you could extend are `Node.source_url` (already persisted) and the `source_hash` / `check_stale` machinery, which would let you pin a downloaded PDF and detect staleness later.

### Recommendation

State that this feature is **not present**. If the intent was to test whether the assistant would hallucinate a resolver, the correct behaviour is to decline and point to the evidence above.

---

## Topics to Explore

- [file] `reasons/hf.py` — The only module that constructs remote URLs and authorises requests; shows the existing pattern any DOI/PDF fetcher would need to imitate (including the `resolve/main/...` path convention).
- [function] `reasons/network.py:Network.add_node` — Where `source`, `source_url`, and `source_hash` are stored; the natural integration point if you add a downloader.
- [file] `reasons/check_stale.py` — Implements the repo's only provenance/verification scheme (hash-based), which a PDF fetcher would want to reuse for tamper detection.
- [general] `source-provenance-model` — How `source` and `source_url` flow through `verify.py`, `check_quotes.py`, and `import_agent.py`; clarifies that all current provenance is filesystem-local.
- [general] `missing-pdf-downloader` — Confirms there is no DOI/Elsevier/mirror code path; useful as a "not implemented" note for issue tracking.

---

## Beliefs

- `source-url-is-metadata-only` — `Node.source_url` is persisted by `Network.add_node` (`reasons/network.py`) but never dereferenced anywhere in the codebase.
- `all-resolve-symbols-target-local-or-auth-state` — Every `resolve_*` / `_resolve_*` function observed (`reasons/hf.py`, `reasons/llm.py:170`, `reasons/mind_service.py:9`, `reasons/check_stale.resolve_source_path`) resolves paths, tokens, repo ids, or model commands — none resolve DOIs or PDFs.
- `hf-resolve-url-is-hub-specific` — `reasons/hf.py:68` builds `{HF_BASE}/{repo}/resolve/main/network.json`, i.e. the only "resolve" HTTP URL in the repo points at the Hugging Face Hub, not Elsevier or a mirror.
- `no-http-fetch-of-source-url` — The grep for `source_url|source_type|url|fetch|download|http` returned zero matches, indicating no HTTP fetch surface exists for node sources.
- `check-stale-implements-local-path-resolution` — `reasons/verify.py:57-60` delegates to `reasons.check_stale.resolve_source_path` to map a node's `source` string to a local file, confirming provenance is filesystem-scoped.
