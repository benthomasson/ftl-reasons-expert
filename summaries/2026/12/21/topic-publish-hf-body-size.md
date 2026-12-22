---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Measure real `network.json` sizes produced by the export path at `reasons/api.py:2432` to see if the HF ceiling is even reachable for current belief networks.

# Measuring Real `network.json` Sizes from the Export Path

## What "the export path at 2432" actually is

Counting from the excerpt (which starts at line 2380), line 2432 is the closing `"""` of the `publish_hf` docstring — the task is pointing at the **body of `publish_hf`**, defined at `reasons/api.py:2409`. That body is the entire export-and-publish pipeline, and everything that determines `network.json` size happens in about twenty lines:

| Line | Code | Size relevance |
|---|---|---|
| 2413 | `visible_to: list[str] \| None = None` | Access-tag filter — subsets what gets exported |
| 2418 | `db_path: str = DEFAULT_DB` | Default backend is presumably the `reasons.db` sitting in the repo root |
| 2445 | `backend = dict(db_path=..., pg_conninfo=..., domain_id=...)` | Selects the data source |
| 2446–2448 | `network_json = json.dumps(export_network(visible_to=visible_to, **backend), indent=2, sort_keys=True)` | **The artifact**, plus its two size-affecting serialization flags |
| 2450 | `beliefs_md = export_markdown(...)` | Second artifact sharing the same repo quota |
| 2452–2456 | `card_md = export_card(...)` | Third artifact (small) |
| 2464 | `upload_file(parsed_id, filename, content.encode("utf-8"), resolved_token)` | Puts the whole file on the wire in one shot |

So the byte stream HuggingFace receives as `network.json` is *exactly* `json.dumps(export_network(...), indent=2, sort_keys=True).encode("utf-8")` — built at 2446–2448, PUT at 2464. Measuring "real network.json sizes" reduces to measuring that one expression, offline.

## What in this code drives size

1. **`indent=2` pretty-printing** — typically 30–60% overhead versus compact JSON, worse for deeply nested objects with short values (which is exactly what node/edge records look like).
2. **`sort_keys=True`** — no size effect, but it makes output deterministic for a given DB state. This means size measurements are reproducible and could become a regression-budget test.
3. **Default `ensure_ascii=True`** — `json.dumps` escapes all non-ASCII to `\uXXXX`, so the `.encode("utf-8")` at line 2464 is nearly a no-op and non-ASCII belief text is stored *inflated* (a 3-byte CJK character becomes 6 bytes of escape text). Belief networks full of quoted source text will feel this.
4. **`visible_to` semantics** — export size is a function of visibility policy, not raw DB size. Measurements should sweep this parameter.
5. **No streaming anywhere** — the full JSON exists as a `str` *and* a second UTF-8 `bytes` copy before `urllib` wraps it in a `Request`. Peak memory during publish is ≥2× the artifact.

## Where the "ceiling" actually lives

The searched-for constants (`ceiling`, `MAX_*`, `10 GB`, `50 GB`) returned **zero matches** — and the parts of `reasons/hf.py` we *did* see in full (all 167 lines) confirm no size checks, no chunking, no Git-LFS handling, no retries. The "HF ceiling" is not a code concept; it's the HuggingFace platform's external limits (the ~10 MB Git-LFS boundary, GB-scale LFS file caps, repo-level quotas).

But before any platform limit, the pipeline hits its **own client-side ceilings** in `reasons/hf.py`:

- `upload_file`: a single `PUT` of the entire body with `timeout=60`. At a 20 Mbps uplink that's an effective ceiling of ~150 MB — a 1 GB file would need ~134 Mbps sustained.
- `download_network`: a `GET .../resolve/main/network.json` with `timeout=30`, meaning the import path (`reasons/api.py:2382–2406`) **cannot re-import anything that takes more than 30 seconds to download** (~190 MB at 50 Mbps). A network that publishes fine can still be un-importable.
- If a limit *is* hit, the failure is generic: non-401 `HTTPError`s become `RuntimeError(f"Failed to upload ...: HTTP {e.code}")` — a 413 surfaces with zero size context.

So "is the HF ceiling reachable" has two answers depending on which ceiling: the platform one (GB-scale) is almost certainly unreachable for curated belief networks; the pipeline's own timeouts (~100–400 MB effective, bandwidth-dependent) are the realistic frontier. The measurement tells you how far current networks sit from either.

## How to measure it today

The repo root contains a live `reasons.db`, and `publish_hf` defaults to `DEFAULT_DB` — so this runs with no HF account, no token, no network:

```python
import json, os
from reasons.api import export_network

payload = export_network()  # same defaults as publish_hf's backend dict (line 2445)
exact   = json.dumps(payload, indent=2, sort_keys=True).encode("utf-8")
compact = json.dumps(payload, separators=(",", ":")).encode("utf-8")

print(f"as-uploaded: {len(exact):,} B")   # byte-identical to what upload_file PUTs
print(f"compact:     {len(compact):,} B") # quantifies the indent=2 tax
print(f"db file:     {os.path.getsize('reasons.db'):,} B")
```

`len(exact)` is byte-identical to the PUT body because urllib sends the `bytes` object as-is. Repeat with `visible_to` variants, and also run `export_markdown()` since `beliefs.md` scales linearly with visible node count and shares the repo quota.

For already-published networks: the default org is `EEM-Hub` (`DEFAULT_HF_ORG` in `reasons/hf.py`), so `curl -sI https://huggingface.co/EEM-Hub/<repo>/resolve/main/network.json` returns `Content-Length` without downloading anything.

## Preliminary verdict, and what's missing

Structurally, a visibility-filtered export of a curated graph (thousands of nodes) pretty-printed should land in the KB-to-low-MB range — three or more orders of magnitude below even the 10 MB LFS boundary. The one wildcard that could change this: if `export_network` embeds heavy blobs (full evidence document text, provenance chains) per node. **We cannot verify that from these observations**, and here's the critical caveat: the `network\.json` grep returned 0 matches even though the literal string appears at `reasons/api.py:2423`, `:2460`, and throughout `reasons/hf.py`. At least one search tool is returning false negatives, so *all* the zero-match results in this batch (no ceiling constants, no export function definitions, no size tests) need hand-verification before being trusted.

Known-but-thin facts about the payload: it has a `meta.project_name` key (read at `reasons/api.py:2388–2389` on import), and the import counters (`nodes_imported`, `nogoods_imported`) imply node and nogood collections at minimum. Also missing: the actual size of `reasons.db`, the value of `DEFAULT_DB`, the contents of `reasons_lib/` (where `import_json`/`json_mod` may live), and any already-exported sample artifact — the root listing shows none.

---

## Topics to Explore

- [function] `reasons/api.py:export_network` — Builds the dict serialized into network.json; its query breadth (per-node evidence text, justification chains, nogoods) is the single biggest determinant of size and wasn't captured by any observation.
- [function] `reasons/api.py:import_json` — The consumer of network.json on the import path; its expected schema (meta, nodes, nogoods) defines what the export must contain and enables a local round-trip size test without HF.
- [file] `reasons.db` — The SQLite backend at the repo root and the presumed `DEFAULT_DB`; its byte size and table row counts bound the export from above and enable the zero-network measurement.
- [general] `hf-client-timeouts` — The 30s download and 60s upload `urlopen` timeouts in `reasons/hf.py` will fail before any HuggingFace platform limit; compute the bandwidth-dependent effective ceiling for your environment.
- [general] `huggingface-lfs-thresholds` — External HF limits (10 MB Git-LFS boundary, per-file and per-repo caps) define which "ceiling" the measurement should compare against, since no such constants exist in the codebase.

## Beliefs

- `publish-hf-pretty-prints-network-json` — `publish_hf` serializes the export with `json.dumps(..., indent=2, sort_keys=True)` at `reasons/api.py:2446–2448`, so network.json is deterministic pretty-printed JSON, strictly larger than compact JSON.
- `network-json-size-scales-with-visible-to` — The `visible_to` access-tag filter (reasons/api.py:2413) subsets which nodes `export_network` emits, so network.json size depends on visibility policy, not just database size.
- `hf-module-enforces-no-size-limits` — `reasons/hf.py` implements no file-size ceiling, no chunking, and no Git-LFS handling; its only scaling constraints are the 30s download and 60s upload timeouts.
- `publish-hf-duplicates-artifact-in-memory` — `publish_hf` holds the full JSON as a `str` and then a second UTF-8 `bytes` copy at `reasons/api.py:2464`, so peak memory during publish is at least twice the network.json size.
- `network-json-contains-meta-project-name` — The exported payload includes a `meta` object with a `project_name` key, read at `reasons/api.py:2388–2389` during import, confirming a meta section exists in network.json.
