---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Trace actual CLI output for these commands and compare it against persisted metadata fields.

# Tracing CLI Output vs. Persisted Metadata

## Scope

I have partial visibility into three layers:

- `reasons/cli.py` — first **500 of 4468** lines, covering `cmd_init` through `cmd_status` (mid-function).
- `reasons/metadata.py` — complete (55 lines), which defines `build_meta()`.
- `reasons/storage.py` — first **500 of 516** lines, covering schema + most of `save()`/`load()`.

Three caveats before drawing conclusions:

1. **The `find_*` search results returned `0 matches` for patterns like `argparse` and `metadata` even though those tokens obviously exist in the file views above.** The search tooling is unreliable here — treat the raw `content` fields as the source of truth.
2. The **argparse setup block** (`add_parser`, flag definitions) is not in the 500-line window, so I can't enumerate every CLI flag or its default.
3. Commands beyond `cmd_status` — e.g. `cmd_show`, `cmd_stats`, `cmd_export`, `cmd_import`, `cmd_list`, `cmd_trace`, `cmd_explain`, `cmd_defeat_justification`-adjacent show formats — are **not visible**. Tests (`tests/test_cli.py`, first 400 of 1807 lines) confirm they exist and describe their stdout shape, but I can't quote the print lines directly.

---

## 1. Actual CLI stdout (from the visible `cmd_*` handlers)

These come from `reasons/cli.py`:

| Command | Emitted lines (literal f-strings) |
|---|---|
| `init` (L16–29) | `Initialized RMS database: {result['db_path']}` *or* `Initialized PostgreSQL domain: {result['domain_id']}` |
| `add` (L46–74) | `Added {node_id} [{truth_value}] ({type})` + optional `Tip:` block when `premise_count >= 3` and no `--any` |
| `add-justification` (L77–102) | `Added justification to {node_id}` · `  Truth value: {old} → {new}` · optional `  Cascade: …` |
| `remove-justification` (L105–128) | `Removed justification {index} from {node_id}` · `  Was: {type}({ants}){label}` · `  Truth value: {old} → {new}` · `  Remaining justifications: {n}` · optional `  Cascade: …` |
| `retract` (L150–169) | `Retracted {node_id}` (or `{node_id} is already OUT`) · `  Went OUT (N): [-] {id}…` · optional restoration hints |
| `assert` (L270–283) | `Asserted {node_id}` (or `already IN`) · `  Went IN (N): [+] {id}…` |
| `mark-duplicate` (L172–189) | `Marked {src} as duplicate of {canonical}` · **`  Status: Retracted with metadata duplicate_of={canonical}`** · cascade count |
| `mark-superseded` (L192–210) | `Marked {old} as superseded by {new}` · **`  Status: Retracted with metadata superseded_by={new}`** · cascade count |
| `defeat-justification` (L213–243) | `Defeated justification {idx} of {node}` · `  Defeater: {defeater_id} ({dtype}[, {rtype}])` · optional `<node> went OUT` + cascade |
| `defeat-with-scope` (L246–294) | same as above, plus `  Scope beliefs: N` and one `    - {sid}` per scope belief |
| `migrate-defeaters` (L297–340) | `Dry run — no changes applied` · `Would migrate: N` / `Migrated: N` · `  {id} j{idx} -> {defeater_id}` · `    Reason: {retract_reason}` · `Skipped: N` · `Errors: N` |
| `classify-defeaters` (L343–377) | `Would classify: N` / `Classified: N` · `  {id}: {defeat_reason_type}` |
| `what-if` (L286–403) | `What if '{id}' were {verb}?` · per-depth `[-] {id}: {text[:80]}` / `[+] …` · `Total: … (database NOT modified)` |
| `status` (L406+, **truncated at line 500**) | `Beliefs: {in} IN / {out} OUT / {total} total` · `  Premises: {n}  Derived: {m}` · `  Challenged: {n}` · `  Superseded: {n}` · namespace table |

Notably, **only `mark-duplicate` and `mark-superseded` name a persisted metadata field explicitly** (`duplicate_of`, `superseded_by`). Everything else surfaces *derived* values (`truth_value`, cascade lists) rather than raw columns.

---

## 2. Persisted metadata fields

### From `reasons/metadata.py` (complete file)

`build_meta()` returns exactly:

```python
{
  "schema_version": SCHEMA_VERSION,   # "1.0"
  "project_name":   project_name,
  "created_at":     created_at or now,
  "updated_at":     now,
  "node_count":     node_count,
  "generator":      _get_generator(),  # "ftl-reasons/<ver>"
}
```

### From `reasons/storage.py` (schema in L30–155)

- `nodes`: `id, text, truth_value, supporting_justification, source, source_url, source_hash, text_hash, date, metadata_json, created_at, updated_at, reviewed_at, verified_at, retracted_at`
- `justifications`: `rowid (PK), node_id, type, antecedents_json, outlist_json, label, content_hash`
- `nogoods`, `repos`, `propagation_log`, `network_meta (key,value)`, `node_tags`, `node_sources`, `node_embeddings`, `proposals`
- **`network_meta`** is populated in `_init_schema` (L213–221) with `schema_version`, `project_name`, `created_at`, `updated_at` on first creation.

### From `Storage.save()` (L226+)

- Persists `node.metadata` (arbitrary dict) as **`json.dumps(...)` into `nodes.metadata_json`** (L250–268).
- Merges `network.meta` into `network_meta` using `INSERT OR REPLACE`, then **`meta["updated_at"] = now`** (L340–352). `created_at` is preserved via `setdefault`.
- **Critically: `save()` does not compute or persist `node_count` or `generator`.** Those keys only exist when `build_meta()` is invoked at export time.

---

## 3. Divergences: CLI output vs. persisted state

| CLI signal | Persisted equivalent | Gap |
|---|---|---|
| `cmd_add` prints `[IN] (premise/derived)` | `nodes.truth_value`, plus justification `type` | Doesn't show `source`, `source_url`, `source_hash`, `date`, `metadata_json`, or any timestamp |
| `cmd_init` prints only `db_path` | `network_meta` gets `schema_version`, `project_name`, `created_at`, `updated_at` | None of these are echoed; `project_name` and schema version are invisible to the user |
| `cmd_retract --reason "X"` | Reason must be stored (the `test_show_retract_reason` test asserts `show` prints `Retract reason: X`) — likely in `metadata_json` since no `retract_reason` column exists | CLI **does not echo the reason**; user must run `show` to confirm |
| `cmd_mark_duplicate` → `duplicate_of=<id>` | Written to `nodes.metadata_json` (no dedicated column) | Only command that names its metadata key |
| `cmd_mark_superseded` → `superseded_by=<id>` | Same — `metadata_json` | Same |
| `cmd_defeat_justification` → `Defeater: <id> (<dtype>, <rtype>)` | Justification `content_hash` exists as a column, but `defeater_id`/`defeat_reason_type` are **not** columns in the visible schema (L86–93) — so they must live in `nodes.metadata_json` or in an unseen migration | Persistence location is **not verifiable** from observations |
| `cmd_migrate_defeaters` → `Reason: {retract_reason}` | Returned by `api.migrate_retract_to_defeaters`; storage of `retract_reason` is not in the visible column set | Where it's read from is not shown |
| `cmd_add`'s `Tip` block | Nothing persisted | Purely advisory |
| `cmd_status` counts (`IN`, `OUT`, `Premises`, `Derived`, `Challenged`, `Superseded`) | Computed live from `nodes.truth_value`, `justifications`, and `metadata_json.superseded_by` | `build_meta.node_count` is a separate code path; there is no single source of truth for "node_count" |
| `remove-justification` prints `Removed justification {index}` and `Remaining: {n}` | `justifications` table uses `rowid` auto-increment as PK — **the `index` passed on the CLI is positional** (order of `SELECT ... ORDER BY rowid` at L416 in `load`), not a stable identifier | Indexes are fragile across save/rewrite, since `save()` deletes and re-inserts justifications (L241) |

### The `metadata_json` blind spot

`metadata.py` is the "single source of truth for field names," but **`metadata_json` is a free-form blob whose keys are written by callers in `api.py`**. The visible code writes/reads at least `access_tags`, `tags`, `source_type`, `pinned_sha`, `pinned_lines` (from schema-migration in `_init_schema`, L180–210 and `save()`, L282–316). Other keys (`retract_reason`, `duplicate_of`, `superseded_by`, defeater fields) are inferred from CLI output but not visible as column definitions or write sites. This is exactly the gap between "what a CLI asserts happened" and "what row/dict actually holds the value."

### Timestamps with no CLI surface

`reviewed_at`, `verified_at`, `retracted_at` are columns (L17–21 of storage.py) but **no visible command prints them**. `created_at`/`updated_at` are written on every save but never shown by any of `cmd_init`, `cmd_add`, `cmd_retract`, `cmd_status`, or the defeat/migrate family. To verify them you'd need `export` or `show` — neither of which is in the visible window.

---

## 4. What's missing to complete the trace

- **`reasons/api.py`** — to see how `add_node`, `retract_node`, `mark_duplicate`, `defeat_justification`, `migrate_retract_to_defeaters`, and `classify_defeat_reason_types` populate `node.metadata` before `Storage.save` writes it to `metadata_json`.
- **`reasons/network.py`** — `Node.metadata` lifecycle; how `network.meta` diverges from `build_meta()`.
- **`reasons/cli.py` lines 500–4468** — the argparse builder and `cmd_show`, `cmd_stats`, `cmd_trace`, `cmd_export`, `cmd_import`, `cmd_list`, `cmd_search`, `cmd_explain`. `cmd_show` in particular is the only command tests confirm reveals `Retract reason:`.
- **Rest of `storage.py`** (L501–516) — the tail of `load()` and whether it recomputes/drops any metadata keys.
- **Rest of `tests/test_cli.py`** — 1407 more lines of expected-output assertions that would falsify or confirm the mapping above.

---

## Topics to Explore

- [function] `reasons/api.py:defeat_justification` — Determine where `defeater_id` and `defeat_reason_type` actually land, since neither appears as a column in the visible `justifications`/`nodes` schema.
- [function] `reasons/api.py:retract_node` — Trace how `--reason` becomes a persisted field (`metadata_json` key name? dedicated column added by a migration beyond line 500?).
- [file] `reasons/cli.py` — Read from line 406 onward (the rest of `cmd_status`) plus `cmd_show`, `cmd_stats`, and the argparse block to enumerate every stdout line and every flag.
- [file] `reasons/network.py` — `Node.metadata` semantics: what keys are canonical vs. ad-hoc, and how `Network.meta` relates to `build_meta()`.
- [general] `metadata_json-keyspace` — Since `metadata_json` is a free-form blob, audit every write site (`save()`, `_init_schema` migrations, `api.py`) to build the actual key set that CLI output names.

---

## Beliefs

- `build-meta-produces-export-only-fields` — `build_meta()` produces `node_count` and `generator`, but `Storage.save()` never persists those keys to `network_meta`; they only exist in export payloads.
- `cli-retract-does-not-echo-reason` — `cmd_retract` accepts `--reason` but its stdout is only `Retracted <node_id>` plus cascade lines; the reason must be verified via `show`, per `test_show_retract_reason`.
- `cli-init-prints-only-path` — `cmd_init` prints `Initialized RMS database: <db_path>` and never surfaces `project_name`, `schema_version`, `created_at`, or `updated_at` that `_init_schema` writes to `network_meta`.
- `mark-duplicate-confirms-metadata-key` — `cmd_mark_duplicate` and `cmd_mark_superseded` are the only visible commands whose output explicitly names a persisted metadata key (`duplicate_of=`, `superseded_by=`).
- `justifications-index-is-positional` — `remove-justification`'s `--index` is a positional offset from `SELECT … ORDER BY rowid`, not a stable identifier, because `save()` deletes and re-inserts all justification rows.
- `node-metadata-stored-as-json-blob` — All non-column node attributes (`access_tags`, `tags`, `source_type`, `pinned_sha`, `pinned_lines`, `duplicate_of`, `superseded_by`, likely `retract_reason`) are serialized into `nodes.metadata_json` by `Storage.save()` rather than given dedicated columns.
