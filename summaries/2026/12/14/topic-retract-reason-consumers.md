---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Enumerate every read of `retract_reason` to confirm the "display-only" claim and to spot any remaining code path that should be migrated to defeater traversal.

> **Caveat:** the observation set is internally inconsistent. `all_python_occurrences` and `tests_occurrences` report zero matches, while `symbol_usages` lists 30 concrete usages and claims `total_count: 52`. I can enumerate every read **visible in `symbol_usages.usages`**, but the observations are not sufficient to prove codebase-wide exhaustiveness. A reliable re-search is needed.

## Read enumeration

I treat a “read” as any access that consumes the `retract_reason` value: metadata `.get(...)`, subscription `[...]`, or a read of a local variable already derived from `retract_reason`. I exclude assignments, `.pop(...)`, `set_metadata(...)`, doc/help strings, and dictionary-key-only strings such as `"retract_reason": reason`.

| File:line | Visible read | Read source | Classification |
|---|---|---|---|
| `reasons/compact.py:100` | `node.metadata.get("retract_reason")` | metadata | Display: derives local reason for compact stale marker |
| `reasons/compact.py:101` | `if retract_reason:` | local | Display guard |
| `reasons/compact.py:102` | `{retract_reason[:60]}` | local | Display text |
| `reasons/export_markdown.py:54` | `node.metadata.get("retract_reason")` inside `status == "OUT"` check | metadata | Display gate for Markdown stale marker; not defeater traversal |
| `reasons/export_markdown.py:103` | `node.metadata.get("retract_reason")` | metadata | Display: derives local reason |
| `reasons/export_markdown.py:104` | `if status in ("STALE", "OUT") and retract_reason:` | local | Display guard |
| `reasons/export_markdown.py:105` | `{retract_reason}` | local | Display line |
| `reasons/report_gated.py:67` | `rp["retract_reason"]` | dict/report object | Display: escape reason for report |
| `reasons/report_gated.py:130` | `rp['retract_reason']` | dict/report object | Display: report line |
| `reasons/api.py:1648` | `(node.metadata or {}).get("retract_reason")` | metadata | Migration utility: read legacy metadata to create defeater |
| `reasons/api.py:1649` | `if not retract_reason:` | local | Migration guard |
| `reasons/api.py:1677` | value `retract_reason` in `"retract_reason": retract_reason` | local | Migration result/defeater payload |
| `reasons/api.py:1686` | `f"{retract_reason} (defeats ...)"` | local | Migration: builds defeater description |
| `reasons/api.py:1714` | value `retract_reason` in `"retract_reason": retract_reason` | local | Migration result payload |
| `reasons/api.py:4515` | `detail.get("metadata", {}).get("retract_reason")` | metadata | API detail/serialization; appears display/API output, not traversal |
| `reasons/build_wiki.py:129` | `metadata.get("retract_reason")` | metadata | Wiki display/text; verify surrounding function, but visible use is display-like |
| `reasons/cli.py:306` | `m['retract_reason']` | dict | CLI print display |
| `reasons/cli.py:570` | `node["metadata"].get("retract_reason")` | metadata | CLI display guard |
| `reasons/cli.py:571` | `node['metadata']['retract_reason']` | metadata | CLI print display |

**Visible read count:** 19. Of those, 14 are display/API serialization or display gating, and 5 are inside the explicit `migrate-defeaters` implementation at `reasons/api.py:1648-1714`.

## What this confirms

The visible non-migration reads do **not** compute status, justification satisfaction, or defeat edges. They are display/API reads: compact output, Markdown export, gated report, wiki generation, CLI printing, and API detail serialization. That supports the “display-only” claim for reads outside the migration utility.

The only visible non-display read path is the migration utility described at `reasons/api.py:1626-1628` and implemented through `reasons/api.py:1648-1714`. It intentionally reads legacy `retract_reason` metadata to convert string-based retractions into graph-native defeaters. This is not an ongoing defeater-traversal path; it is a migration/compatibility path that should ideally be retired after backfill.

## Remaining migration candidates

The reads are mostly display-only, but there are still **writers/producers** of legacy `retract_reason` metadata:

- `reasons/network.py:173` — `node.metadata["retract_reason"] = reason`
- `reasons/api.py:1341` — `meta["retract_reason"] = reason`
- `reasons/api.py:1382` — `meta["retract_reason"] = reason`
- `reasons/cli.py:2813` — `api.set_metadata(..., "retract_reason", reason, ...)`
- `reasons/pg.py:375` — `metadata["retract_reason"] = reason`
- `reasons/api.py:1708` — `node.metadata.pop("retract_reason", None)` in migration

If `network.py`, `pg.py`, or the API/CLI retraction paths are still active, they are the clearest remaining code paths to migrate away from string metadata and toward defeater creation. Otherwise they will reintroduce `retract_reason` after migration.

Also note the migration at `reasons/api.py:1708` pops `retract_reason`. After that, display readers that still read metadata directly may stop showing reasons unless they are updated to resolve display reasons via defeater traversal or a compatibility helper. The display readers to review are `reasons/compact.py:100-102`, `reasons/export_markdown.py:54` and `103-105`, `reasons/report_gated.py:67` and `130`, `reasons/build_wiki.py:129`, `reasons/cli.py:306` and `570-571`, and `reasons/api.py:4515`.

## Topics to Explore

- [file] `reasons/api.py` — Inspect the `migrate-defeaters` implementation around lines 1626-1714 to verify exactly when metadata is popped and what defeater nodes/edges are created.
- [file] `reasons/export_markdown.py` — Determine whether the display gate at line 54 and rendering at 103-105 should source stale reasons from defeater traversal after migration.
- [general] `retract-reason-writers` — Audit `network.py:173`, `pg.py:375`, `api.py:1341`, `api.py:1382`, and `cli.py:2813` to see which active paths still create legacy metadata.
- [general] `defeater-traversal` — Locate the graph-native helper/API for traversing defeaters; it is not visible in the provided observations.
- [general] `retract-reason-tests` — The provided test search reports zero `retract_reason` occurrences, so display and migration coverage is currently unverified.

## Beliefs

- `visible-retract-reason-reads-are-display-or-migration` — Among the 19 visible reads, 14 are display/API serialization reads and 5 are inside the migration utility at `reasons/api.py:1648-1714`.
- `migrate-defeaters-removes-retract-reason` — The migration path deletes `retract_reason` from metadata with `node.metadata.pop("retract_reason", None)` at `reasons/api.py:1708`.
- `legacy-retract-reason-still-written` — Visible write/delete sites still mutate `retract_reason` at `reasons/network.py:173`, `reasons/api.py:1341`, `reasons/api.py:1382`, `reasons/api.py:1708`, `reasons/cli.py:2813`, and `reasons/pg.py:375`.
- `display-reads-depend-on-metadata` — Display code reads `retract_reason` directly from metadata or report dictionaries at `reasons/compact.py:100`, `reasons/export_markdown.py:54`, `reasons/report_gated.py:67`, `reasons/build_wiki.py:129`, `reasons/cli.py:570`, and `reasons/api.py:4515`.
- `migration-reader-is-only-visible-non-display-read` — The only visible non-display read path is the migration utility at `reasons/api.py:1648-1714`, which reads legacy metadata to create defeater nodes.
