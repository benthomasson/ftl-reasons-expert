---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Confirm `file.project`, `file.version`, `details.installer.name`, and `timestamp` column names for the public dataset version you're querying.

## Short answer

**I can't confirm those column names from the observations — and the evidence actually suggests they don't exist in this codebase.**

The grep pattern explicitly included `file\.project`, `file\.version`, and `details\.installer\.name`, yet **every one of the 43 matches is the word `timestamp`**. Zero hits for any of the three dotted names. The only "public dataset" surface in the repo is HuggingFace network JSON, whose schema is `meta`/`nodes`/`nogoods`/`repos` — not a tabular dataset with those columns.

## What the observations actually show

### `timestamp` exists, but not as a dataset column
- **Local SQL schema:** `reasons/pg.py:64` (`timestamp TEXT NOT NULL,`) and `reasons/storage.py:67` define a `timestamp` column on the propagation-log table.
- **Log queries/inserts:** `reasons/pg.py:1810`, `1820` (`SELECT timestamp, action, target, value FROM rms_propagation_log`) and `reasons/pg.py:3281` (INSERT).
- **Application-level audit fields:** `reasons/api.py:4989`, `5159`, `5349` set `"timestamp": now` on proposal/review payloads; `reasons/mcp_server.py:299` echoes `result["timestamp"]`; `reasons/network.py:997` generates one; `reasons/cli.py:1846`, `2709`, `2937`, `3054`, `3136`, `3180`, `3190` emit `"timestamp": ts` in reports.

None of these are dataset column projections. They're audit/log fields and a SQLite/Postgres log table.

### The only "public dataset" path is HuggingFace `network.json`
- `reasons/hf.py:10-11` defines `HF_BASE` and `DEFAULT_HF_ORG = "EEM-Hub"`.
- `reasons/hf.py:68` fetches `{HF_BASE}/{parsed_id}/resolve/main/network.json`; `reasons/hf.py:145` uploads to `/api/models/{parsed_id}/upload/main/{path_in_repo}`.
- `reasons/api.py:2470` returns `https://huggingface.co/{parsed_id}` from `publish_hf`.
- The JSON contract is visible in `tests/test_import_hf.py:17-25` and `tests/test_hf_default_org.py:19-25`: top-level `meta`, `nodes`, `nogoods`, `repos`. **No `file.*` or `details.installer.*` fields anywhere.**
- `grep_public_dataset_references` finds **no** `datasets` library import, no `load_dataset`, no BigQuery / Parquet / warehouse table, despite the pattern including `datasets|load_dataset|dataset`.

### Conclusion on the specific names

| Requested name | Status in observations |
|---|---|
| `timestamp` | Present, but as a **log/audit column** (`reasons/pg.py:64`, `reasons/storage.py:67`) — not shown as a public-dataset column. |
| `file.project` | **Not found.** Zero grep matches. |
| `file.version` | **Not found.** Zero grep matches. |
| `details.installer.name` | **Not found.** Zero grep matches. |

The dotted names look like PyPI/warehouse-style nested fields (e.g., an npm/PyPI metadata dataset), which is **not** what this repo ingests. This repo's public interchange format is the EEM-Hub `network.json`.

### What's missing to actually answer the question
1. The **identifier and version** of the "public dataset you're querying" — no HF dataset repo id, BigQuery table, or Parquet URL appears in the observations.
2. Any **SQL/column projection or `load_dataset(...)` call** that references `file.project`, `file.version`, or `details.installer.name`.
3. A **schema file** (dataclass, `.proto`, `schema.json`, or `SELECT ...` string) for that dataset.
4. Confirmation of which module performs the query — the grep only surfaces the local SQLite/Postgres log and the HF JSON client.

## Topics to Explore

- [file] `reasons/hf.py` — Defines the only public-data client (`HF_BASE`, `resolve/main/network.json`), showing the exchange format is JSON, not tabular.
- [function] `reasons/hf.py:download_network` — The actual fetch path for EEM-Hub repos; confirms what "public dataset" means in this repo.
- [file] `tests/test_import_hf.py` — Pins the `network.json` schema (`meta`, `nodes`, `nogoods`, `repos`) that the dotted column names are absent from.
- [general] `dataset-provenance` — Where the query target/version is configured; nothing in the observations pins it down, so this must be located next.
- [function] `reasons/pg.py:record_propagation` — If the question actually means the local log table, this is where `timestamp` is written.

## Beliefs

- `dotted-column-names-absent` — `file.project`, `file.version`, and `details.installer.name` produce zero matches in the observed grep, despite being in the pattern.
- `timestamp-is-a-local-log-column` — The `timestamp` column defined at `reasons/pg.py:64` and `reasons/storage.py:67` belongs to the local propagation-log (SQLite/Postgres) schema, not a public dataset.
- `public-dataset-is-hf-network-json` — The repo's public data exchange is a `network.json` uploaded/downloaded via `reasons/hf.py`, with top-level `meta`, `nodes`, `nogoods`, `repos`.
- `hf-default-org-is-eem-hub` — `DEFAULT_HF_ORG = "EEM-Hub"` (`reasons/hf.py:11`), overridable via the `REASONS_HF_ORG` env var (`reasons/hf.py:45`).
- `timestamp-matches-are-audit-fields` — Most `timestamp` occurrences (`reasons/api.py:4989`, `5159`, `5349`, `reasons/cli.py:1846`, etc.) are audit/proposal payloads, not column projections.
