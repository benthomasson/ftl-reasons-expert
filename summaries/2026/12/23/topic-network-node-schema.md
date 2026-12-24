---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Determine whether `export_network` or disk JSON can include node keys beyond `text`, `truth_value`, and `metadata`.

# Can `export_network` / disk JSON carry node keys beyond `text`, `truth_value`, and `metadata`?

**Verdict: almost certainly yes, but these observations cannot prove it definitively — and two of the searches returned results that contradict the very file contents included here, so they count as no evidence at all.**

## 1. Neither implementation body was captured

There are two `export_network` implementations, and we've only seen signatures:

- `reasons/api.py:1886` — `def export_network(visible_to: list[str] | None = None, db_path: str = DEFAULT_DB, ...)`
- `reasons/api.py:1893` — it immediately dispatches via `_pg_dispatch(pg_conninfo, domain_id, "export_network", ...)` when Postgres is configured
- `reasons/pg.py:1342` — `def export_network(self, visible_to=None):` — the Postgres twin

The lines that literally construct each node dict — the answer to "which keys?" — live in the unseen bodies of these functions. The two backends could even diverge in key sets.

## 2. What the shape is known to be

- **Top level:** the result contains a `"nodes"` key mapping `node_id -> node data` — `reasons/cli.py:2811` does `api.export_network(db_path=args.db)["nodes"].get(r["id"], {})`.
- **Consumers call it "full":** seven modules document their input as "Dict of node_id -> node data from export_network()" (`reasons/contradictions.py:128`, `:192`, `reasons/derive.py:447`, `reasons/repair_premises.py:134`, `reasons/review.py:221`, `reasons/review_justifications.py:117`, `reasons/review_premises.py:134`), and `reasons/repair.py:503` says "**full** nodes dict from export_network()" — language that argues against a three-key projection.

## 3. The candidate key universe is much larger than three

The `Node` model (`reasons/network.py`, `Network.add_node`) and the `nodes` table in `reasons/storage.py`'s `SCHEMA` carry, per node: `id`, `text`, `truth_value`, `supporting_justification`, `source`, `source_url`, `source_hash`, `text_hash`, `date`, `metadata` (stored as `metadata_json`), `created_at`, `updated_at`, `reviewed_at`, `verified_at`, `retracted_at` — plus in-memory `justifications` and `dependents`. A "full" export built from this table would naturally surface most of these. `tests/test_roundtrip.py` further treats `source_hash`, `date`, and `source_url` as first-class exportable fields (for the markdown path at least), which reinforces that these aren't vestigial.

## 4. One key is *confirmed* excluded: `dependents`

`reasons/api.py:5328`: `# Enrich nodes with dependents (export_network doesn't include them)` — inside a function that starts from `result = export_network(db_path=db_path)` (`reasons/api.py:5295`). Two consequences:

1. `dependents` is **not** a node key in the export.
2. The export is a **curated** serialization of `Node`, not a blind `vars(node)` dump — the key set is a deliberate choice made in the code we haven't read.

## 5. Disk JSON is a direct serialization — so the question collapses to one function

`reasons/api.py:2448` shows `export_network(visible_to=visible_to, **backend)` passed with `indent=2, sort_keys=True` — unmistakably `json.dumps(...)` keyword arguments. So the on-disk JSON is `export_network`'s return value serialized verbatim: no per-node enrichment on this path (unlike the 5295→5328 call site, which post-processes). **Disk JSON can include extra node keys if and only if `export_network` emits them** — modulo any top-level envelope the writer adds, which we also haven't seen.

## 6. The zero-match searches are provably broken — discount them entirely

- The `truth_value` search returned **0 matches**, yet `truth_value` appears verbatim in content included in these same observations: `reasons/storage.py`'s SCHEMA (`truth_value TEXT NOT NULL DEFAULT 'IN'`) and `reasons/network.py` (`node.truth_value = "IN"`).
- The `json.dump|json.dumps` search returned **0 matches**, yet `reasons/api.py:2448` is plainly a `json.dumps` call site, and `storage.py` uses `json.loads` throughout its migrations.

Both "negative" results are contradicted by the data sitting next to them — a scoping or escaping failure in the search tooling. Do **not** use them to conclude "export_network has no `truth_value` key" or "no JSON is written to disk."

## 7. The `metadata` loophole

Even under the strictest three-key reading, `metadata` is a free-form dict the codebase writes arbitrary keys into: `Network.retract()` sets `metadata["_retracted"]` and `metadata["retract_reason"]` (`reasons/network.py`); `tests/test_roundtrip.py` shows `accepted_pr` and `source_type` landing in metadata; the storage migration in `reasons/storage.py` reads `access_tags`, `pinned_sha`, and `pinned_lines` out of it. So unbounded keys can always appear *nested* under `metadata`, independent of the top-level policy.

## 8. What's missing to close this out

1. The SQLite-path body of `reasons/api.py:export_network` (after the dispatch at `:1893`).
2. The body of `reasons/pg.py:export_network` (`:1342`), to confirm backend key parity.
3. The function containing `reasons/api.py:2448` — its name, and whether it wraps the payload in an envelope (`schema_version`, `exported_at`).
4. The ~94 `export_network` matches not shown (128 total vs. ~34 listed) — tests among them likely pin the exact node format.

## Topics to Explore

- [function] `reasons/api.py:export_network` — The definitive answer lives in its body (line 1886 onward, SQLite branch after the `:1893` pg dispatch); enumerate exactly which keys it places in each node dict.
- [function] `reasons/pg.py:export_network` — Postgres twin of the exporter; verify it emits the same node keys as the SQLite path, since `api.py:1893` dispatches to it transparently.
- [file] `tests/test_roundtrip.py` — Existing round-trip tests pin which fields survive export/import for markdown; analogous JSON-export tests (likely among the 94 unshown matches) would pin the node key set.
- [general] `disk-json-envelope` — Locate the writer at `reasons/api.py:2448` and determine whether on-disk JSON wraps `export_network` output in a top-level envelope (`schema_version`, `exported_at`) and whether any test asserts exact node keys.
- [general] `metadata-catch-all-keys` — Map every key the codebase writes into node `metadata` (`_retracted`, `retract_reason`, `accepted_pr`, `source_type`, `access_tags`, `pinned_sha`, `pinned_lines`); these appear regardless of the top-level key policy.

## Beliefs

- `export-network-produces-nodes-mapping` — `export_network`'s return value contains a top-level `"nodes"` dict keyed by node_id, accessed as `["nodes"]` at `reasons/cli.py:2811`.
- `export-network-omits-dependents` — Node dicts from `export_network` do not include a `dependents` key; `reasons/api.py:5328` documents this, and its caller enriches nodes afterward.
- `disk-json-mirrors-export-network` — The on-disk JSON is a direct `json.dumps` of `export_network`'s output (`indent=2, sort_keys=True` at `reasons/api.py:2448`), so its node keys are identical to what `export_network` emits.
- `export-network-dispatches-to-postgres` — `api.export_network` routes to `pg.export_network` via `_pg_dispatch` when `pg_conninfo` is set (`reasons/api.py:1893`), so node-key parity must hold across both backends.
- `nodes-table-contains-extended-fields` — `reasons/storage.py`'s `nodes` table persists twelve-plus per-node columns beyond `text`/`truth_value`/`metadata_json` (`source`, `source_url`, `source_hash`, `text_hash`, `date`, `created_at`, `updated_at`, `reviewed_at`, `verified_at`, `retracted_at`, `supporting_justification`), all of which are candidate export keys.
