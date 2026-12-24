---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Search for any alias, migration, or canonicalization logic specifically for nogoods; the observations show none.

# Finding: No Alias, Migration, or Canonicalization Logic Exists for Nogoods

The search confirms the premise. All three mechanisms — aliasing, canonicalization, and migration — exist in this codebase, but **every instance applies to other entities**: CLI commands/flags, nodes, or defeaters. Nothing anywhere targets nogoods. What nogoods have instead is content-based *ID generation*, which is a naming scheme, not a canonicalization mechanism — and the import paths deliberately preserve legacy IDs rather than migrating them.

## Where each concept actually lives

### Aliases — CLI-level only

All five "alias" matches are command-line conveniences:

- `reasons/cli.py:3402` — a deprecated flag alias for `--domain-id`
- `reasons/cli.py:3801` — `pull` as an alias for `import-hf`
- `reasons/cli.py:4299` — `research` as a backward-compatible alias for `repair`
- `tests/test_research.py:656, 659` — tests covering the research alias

There is no legacy nogood field alias, no deprecated nogood command, nothing.

### Canonicalization — node deduplication, full stop

The 48 "canonical" matches describe exactly one feature: `mark_duplicate` (`reasons/api.py:1314`–1348), which marks a **node** as a duplicate of a canonical node — setting `metadata["duplicate_of"] = canonical_id` (`api.py:1339`) and retracting the source with reason `"Duplicate of {canonical_id}"` (`api.py:1340`). It's exposed via the `mark-duplicate` CLI subcommand (`reasons/cli.py:3454`–3456), consumed by the wiki builder (`reasons/build_wiki.py:172`–177), and tested in `tests/test_deduplication.py`.

Two other matches use "canonical" in an unrelated sense: `reasons/network.py:30` calls a rebuild routine "the single canonical implementation," and `reasons/storage.py:466` calls an index rebuild the "canonical method." Neither involves nogoods. There is no `mark_duplicate` equivalent for nogoods — you cannot declare one nogood the canonical version of another.

### Migration — defeaters and schema only

The 55 "migrat" matches fall into two buckets:

1. **Defeater migration** — `api.migrate_retract_to_defeaters` (`reasons/api.py:1621`–1721), wired to the CLI as `migrate-defeaters` (`reasons/cli.py:3493`, dispatched at `cli.py:4380`). Per `tests/test_migrate_defeaters.py`, it converts string-based `retract_reason` metadata into graph-native defeater nodes named `migrated-retraction-{node}-j{index}` (`api.py:1684`), supports dry runs, skips unsatisfied justifications, clears old metadata, and is reversible.
2. **Schema migration** — `reasons/storage.py:159`, a table-existence check before `SCHEMA` runs.

This is the most instructive contrast in the whole search: the project clearly knows how to build entity-level migration tooling when it wants one. Nogoods never got one.

## What nogoods actually have: ID generation, not canonicalization

`tests/test_nogood_id.py` pins down nogood identity semantics:

- IDs are content-derived: `add_nogood(["b", "a"])` → `"nogood-a-b"` — member node IDs sorted and joined (`test_id_from_sorted_nodes`, `test_three_node_nogood`).
- Re-adding the same contradiction does **not** deduplicate; a numeric suffix is appended: `nogood-a-b-2` (`test_duplicate_gets_suffix`). So `add_nogood` is append-only.

The closest things to "normalization" are `_normalize_nogoods_markdown` and `_normalize_nogoods_json` (`reasons/import_agent.py:167, 178`), but those normalize *structure* (markdown/JSON → dicts), not *identity* — IDs pass through untouched.

## The decisive evidence: imports preserve legacy IDs

Two tests make the design intent explicit — their names literally say it:

- `test_import_preserves_old_format_ids` — imports a JSON nogood `{"id": "nogood-005", "nodes": ["a", "b"], ...}` via `api.import_json`, then `api.add_nogood(["a", "b"])` returns `"nogood-a-b"`.
- `test_import_nogoods_preserves_old_format_ids` — imports markdown headed `### nogood-010: a, b` via `import_into_network`, then `api.add_nogood(["a", "b"])` again returns `"nogood-a-b"`.

Because `add_nogood` is append-only (proven by the suffix test), the inescapable consequence is that the database now holds **two records for the same contradiction**: legacy `nogood-005` and content-based `nogood-a-b`. The only guard in the import path is `_import_nogoods`'s `existing_ids = {n.id for n in network.nogoods}` (`import_agent.py:242`) — a *literal* ID-collision check that can never fire across formats, since `nogood-005` ≠ `nogood-a-b`.

Legacy IDs are not migrated, not canonicalized, and can silently coexist with new-format IDs for semantically identical contradictions.

## Practical consequences

- Counts reported by `reasons/compact.py:50` and `reasons/export_card.py:58` (both `len(network.nogoods)`) can double-count the same contradiction across formats.
- Consumers that parse nogood IDs from text — e.g. `reasons/contradictions.py:82`, `nogood_id = match.group(1)` — may behave differently on legacy vs. content-based IDs depending on the regex (not shown in the observations).
- Export/import round-trips (`reasons/export_markdown.py:116`–119) preserve whatever mixed formats exist, indefinitely.

## Caveats and what's missing

The canonical/migration match lists are truncated (48 and 55 totals vs. ~30 and ~28 shown), but the unshown matches are almost certainly continuations of files already represented (`test_deduplication.py`, `test_migrate_defeaters.py`, `test_classify_defeaters.py`). More importantly, the behavioral tests above would *fail* if import-time canonicalization existed, so the conclusion doesn't rest on grep alone. Still, we haven't seen:

- `reasons/network.py:add_nogood` — the ID generator implementation itself
- The full body of `_import_nogoods` (`import_agent.py:239+`) — what happens on a literal ID collision
- `reasons/import_beliefs.py:parse_nogoods` — whether markdown header IDs are retained (the test strongly implies yes)
- The regex feeding `contradictions.py:82`

None of these are likely to overturn the finding, but they'd confirm the mechanics.

## Topics to Explore

- [function] `reasons/network.py:add_nogood` — Implements the content-based ID generator; verify the sorted-join scheme and duplicate-suffix logic, and confirm there's no hidden semantic dedup.
- [function] `reasons/import_agent.py:_import_nogoods` — Full import implementation; see exactly what the `existing_ids` collision check at line 242 does (skip, suffix, or overwrite) when IDs literally match.
- [function] `reasons/import_beliefs.py:parse_nogoods` — The markdown parser feeding `import_into_network`; confirm it retains header IDs like `### nogood-010: a, b` verbatim.
- [file] `reasons/contradictions.py` — Contains the regex behind `nogood_id = match.group(1)` (line 82); check whether it matches legacy `nogood-NNN` IDs or only content-based ones.
- [general] `nogood-semantic-deduplication` — Whether any code detects two nogoods covering the same node set under different IDs, and whether the import paths should collapse them.

## Beliefs

- `nogood-id-derives-from-sorted-node-ids` — `add_nogood` generates IDs as `nogood-` plus the member node IDs sorted and `-`-joined, so `["b", "a"]` yields `nogood-a-b`.
- `add-nogood-never-deduplicates` — Re-adding an identical contradiction always appends a new record with a numeric suffix (`nogood-a-b-2`) rather than returning an existing nogood's ID.
- `nogood-import-preserves-legacy-ids` — Both `api.import_json` and `import_beliefs.import_into_network` keep legacy IDs like `nogood-005` verbatim; neither regenerates content-based IDs nor deduplicates semantically against existing nogoods.
- `mark-duplicate-targets-nodes-only` — The canonicalization feature `api.mark_duplicate` (`reasons/api.py:1314`) operates exclusively on nodes; nogoods have no equivalent.
- `migrate-retract-to-defeaters-excludes-nogoods` — The codebase's only entity-level migration, `api.migrate_retract_to_defeaters` (`reasons/api.py:1621`), converts retraction metadata into defeater nodes; nogoods have no migration path.
