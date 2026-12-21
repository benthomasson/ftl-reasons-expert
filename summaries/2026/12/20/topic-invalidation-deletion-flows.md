---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Trace retraction, invalidation, and node removal to check for generic metadata pruning that would not match `summarized_by` literally.

## Short answer

Across the retraction, invalidation, and removal paths visible in the observations, **no generic metadata pruning exists**. Every code path that touches node metadata in these flows either *adds* keys or *reads* them for display. `summarized_by` specifically is **append-only**: the only production writes are the read-modify-write pairs inside `Network.summarize` (`reasons/network.py:806-809`) and its Postgres twin (`reasons/pg.py:1788-1791`) — and, notably, **nothing in production reads it back**. The repo-wide grep found exactly 8 references: those two write pairs plus four test assertions (`tests/test_summarize.py:66-67, 157`, `tests/test_pg.py:1180`).

## Path 1: Retraction is additive, not destructive

Retraction here is Doyle-style truth maintenance (IN → OUT), not deletion:

- The system's own prompt language confirms the model — "OUT = retracted" (`reasons/ask.py:23, 58, 82`) — and compact renders an explicit `## OUT (retracted)` section (`reasons/compact.py:95-96`), meaning OUT nodes persist and are displayed rather than removed.
- Retraction-adjacent code only *writes* metadata, never prunes it: `import_agent.py` stamps `metadata["_retracted"] = True` before calling `network.retract(node_id)` (`reasons/import_agent.py:311, 319-320`); retraction reasons are recorded in metadata (`retract_reason`, per the comment at `reasons/export_markdown.py:102`: "from retract --reason or imported stale_reason") and read back for display (`reasons/compact.py:100-102`, `reasons/export_markdown.py:54, 103-105`). `retracted_at` is a typed dataclass field defaulting to `""` (`reasons/__init__.py:49`).
- `reasons/derive.py:641` skips propositions similar to retracted beliefs — a truth-status check, not metadata surgery. `reasons/export_card.py:63, 120` computes retraction-rate stats — read-only.
- The tests confirm non-destructiveness: `net.retract("a")` drives the summary OUT via its SL justification, and `net.assert_node("a")` brings it back IN (`test_summary_out_when_covered_node_out`, `test_summary_restored_when_covered_restored` in `tests/test_summarize.py`). A destructive retract couldn't round-trip like that.

**Caveat:** the `retract` grep returned 1211 matches, but the sample never includes the body of `Network.retract` itself. Everything above is inferred from callers and tests, not read from the implementation.

## Path 2: Invalidation is cache-scoped

The only "invalidat" hits are a cache test (`tests/test_network_cache.py:82`, `test_external_modification_invalidates_cache`) plus doc/test prose. Cache invalidation affects derived *views* of the network, not stored node metadata. Nothing in this path iterates a metadata dict.

## Path 3: Node removal doesn't exist

The def-scan for `remove|delete|prune|purge|drop|strip` found six definitions, and **none deletes nodes**:

| Function | What it actually touches |
|---|---|
| `remove_justification` (`reasons/network.py:704`, `reasons/pg.py:1440`, `reasons/api.py:1201`) | justification list, by index |
| `remove_tags` (`reasons/api.py:1034`) | the `tags` metadata key only — the *only* metadata-removal operation in the codebase, and it's key-scoped, so it can never touch `summarized_by` |
| `prune_vectors` (`reasons/embeddings.py:383`) | the embedding store, by node ID against a `keep` set — a separate store, not node metadata |
| `strip_frontmatter` (`reasons/import_beliefs.py:21`) | markdown text, not metadata |

So the hazard you're probing — dangling `summarized_by` entries after a node is deleted — cannot arise through any of these APIs. OUT is this system's deletion analog. (Two residual unknowns: the scan covered only those six verbs at `def` sites, and `prune_vectors`'s `keep` set implies *something* can orphan vectors — worth understanding what.)

## What this means for `summarized_by`

Two deductions fall out of the grep:

1. **It's write-only bookkeeping.** Since `summarized_by` appears in exactly 8 places repo-wide and 4 are tests, no production code reads it — not even `compact`. Compact's hiding must be driven from the summary side (the `summarizes` key, asserted in `test_create_summary`, or the summary's SL antecedents, asserted in `test_summary_depends_on_covered_nodes`). Even if `summarized_by` went stale, nothing in the scanned surface would misbehave.
2. **Staleness is expected and defended at read time.** Retracting a summary leaves `"s"` in the covered nodes' `summarized_by` forever — nothing prunes it. The system compensates by gating behavior on the summary's *truth value*: `test_out_summary_does_not_hide` proves compact refuses to hide covered nodes when the summary is OUT.

Persistence preserves the key in both backends (`tests/test_summarize.py:157`, `tests/test_pg.py:1180`).

## What the observations could not rule out

- **`Network.retract`'s body** was never captured (see caveat above) — it could in principle rebuild or reset metadata, though nothing observed suggests it does.
- **`reasons/metadata.py` exists but was never read.** `reasons_lib/metadata.py` is a 3-line re-export shim pointing at it (as is `reasons_lib/compact.py` → `reasons/compact.py`). If generic metadata normalization or key-allowlist filtering exists anywhere, it lives there — and that's precisely the silent-pruner pattern a literal `summarized_by` grep would never surface.
- **The storage-layer probe is anomalous.** Searching for "metadata" in the storage layer returned 0 hits, yet `Storage.save/load` demonstrably round-trips it (`test_round_trip`). Either the probe ran against the `reasons_lib/` shims, or storage serializes nodes wholesale (e.g., `asdict`/JSON of the whole node) without ever naming the word "metadata." Wholesale reconstruction from a fixed field list is the classic silent pruner.
- **Variable-name aliasing provably defeats literal search.** `reasons/pg.py:1788` manipulates node metadata through a variable named `meta` — a grep for "metadata" misses that line. Your instinct is correct: literal searches are insufficient here. The shapes to grep instead: `meta.pop(`, `del meta`, `.clear()`, wholesale `meta = {` / `metadata = {}` rebuilds, serializer allowlists, and SQL `DELETE FROM`.
- **The markdown export/import round-trip is the realistic loss vector.** The `export_markdown.py` samples show only `stale_reason`/`retract_reason` emission (`reasons/export_markdown.py:54, 102-105`), and `tests/test_import_beliefs.py:123, 174` only proves `stale_reason` survives that round-trip. If the exporter never emits `summarizes`/`summarized_by`, they're dropped *by omission* — no pruning code required.
- **No test asserts `summarized_by` survives a retract/assert cycle** — only save/load. The "inert by construction" argument above is inference, not coverage.

## Verdict

No generic metadata pruning exists in the scanned retraction/invalidation/removal paths. `summarized_by` is append-only with zero production readers, so the worst outcome there is benign staleness. The residual risks are loss-by-omission (markdown round-trip, possibly storage reconstruction) and the unread `reasons/metadata.py` — none of which a literal `summarized_by` grep would ever surface.

## Topics to Explore

- [function] `reasons/network.py:retract` — The 1211-hit "retract" grep never sampled the method body itself; read it to confirm retraction only recomputes truth values and writes `retract_reason`, never prunes or rebuilds `node.metadata`.
- [file] `reasons/metadata.py` — The `reasons_lib/metadata.py` shim proves this module exists, but its contents were never read; generic metadata validation, normalization, or key allowlisting — the silent-pruning pattern — would live here.
- [function] `reasons/network.py:remove_justification` — The only structural removal operation (twins at `reasons/pg.py:1440` and `reasons/api.py:1201`); verify it's pure justification-list surgery that leaves metadata untouched.
- [file] `reasons/export_markdown.py` — Determine whether the markdown export/import round-trip serializes `summarizes`/`summarized_by` or drops them by omission (only `stale_reason` is proven to survive, per `tests/test_import_beliefs.py:123`).
- [general] `metadata-prune-search-patterns` — Grep for shapes a literal `summarized_by` search can't catch: `meta.pop(`, `del meta`, `.clear()`, wholesale `meta = {` / `metadata = {}` rebuilds, serializer key allowlists, and SQL `DELETE FROM` in storage/pg layers (`pg.py` already proves the `meta` alias exists).

## Beliefs

- `summarized-by-is-append-only` — The only production writes to `summarized_by` are the read-modify-write appends inside `Network.summarize` (reasons/network.py:806-809) and its Postgres twin (reasons/pg.py:1788-1791); no code path removes entries from the list.
- `retraction-is-non-destructive` — Retracting a node flips its truth value to OUT and cascades through SL justifications without deleting nodes, justifications, or metadata; `assert_node` restores IN status (tests/test_summarize.py, `test_summary_restored_when_covered_restored`).
- `no-node-deletion-api` — No function matching remove/delete/prune/purge/drop/strip deletes nodes; the removal operations are justification-list removal (network.py:704, pg.py:1440, api.py:1201), tag-key removal (api.py:1034), and vector-store pruning (embeddings.py:383).
- `out-summary-prevents-hiding` — When a summary node is OUT, compact does not hide its covered nodes (tests/test_summarize.py, `test_out_summary_does_not_hide`), so stale `summarized_by` entries cannot cause covered nodes to be wrongly hidden.
- `pg-layer-aliases-metadata-as-meta` — reasons/pg.py manipulates node metadata through a variable named `meta` (pg.py:1788-1791), so a literal search for "metadata" misses metadata manipulation in that layer (the storage-layer probe returned zero "metadata" hits).
