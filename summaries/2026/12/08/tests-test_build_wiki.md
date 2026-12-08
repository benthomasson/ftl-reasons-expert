---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# File: tests/test_build_wiki.py

# `tests/test_build_wiki.py` — Test Suite for the `build-wiki` Command

## Purpose

This module is the acceptance test suite for the `build-wiki` feature: it turns the belief store (`reasons.storage` / `reasons.api`) into a static Markdown wiki with one page per topic plus an index. It is the single source of truth for the observable contract of `reasons.build_wiki` — the tests define what "correct" means for:

- Markdown rendering of individual beliefs (`_format_node`).
- Topic assignment and slugification (`_assign_topics`, `_page_name`).
- Whole-wiki assembly and index generation (`build_wiki`).
- Cross-page linking (`_linkify`).
- Optional LLM-generated page bodies and parallel generation.
- The **file-ownership manifest** that lets repeated builds clean up stale pages without ever deleting a user's file.
- CLI surface (`reasons build-wiki …`) and `api.build_wiki(...)` facade.

The file is not production code; its "responsibility" is to pin down invariants for a write-to-disk operation, so it is dominated by filesystem, monkeypatch, and symlink tests rather than unit tests of pure functions.

## Key Components

### Helpers and fixtures

- **`run_cli(*args, db_path=None)`** — Wraps `reasons.cli.main()` in a `patch.object(sys, "argv"/"stdout"/"stderr")` context, captures output, and normalizes `SystemExit.code` (treats `None` as `0`). Used by every CLI test.
- **`db` fixture** — Creates a temp SQLite DB with 5 beliefs: `caching-strategy-redis`, `caching-ttl-policy`, `testing-unit-coverage`, `testing-integration-api`, and `deploy-ci-pipeline` (supports `testing-unit-coverage` via `sl=`). This is the canonical test fixture for basic builds.
- **`provenance_db` fixture** — Richer DB exercising provenance: `cache-flush-rule` (with `source`, `source_url`, `pinned_lines`, and a second `add_source`), `cache-stale-risk` (no source), `parser-strict-mode` (with `sl=` + `unless=` and an extra `add_justification`), `parser-hidden-note` (with `access_tags=["restricted"]`), and `parser-lenient-mode`.
- **`_pages(output_dir)`** — Loads every file as `{filename: text}` for assertions.
- **`_details(*ids)`** — Synthesizes the "details" dict used by `build_wiki` directly (bypassing the store): `{id: {"text": id, "truth_value": "IN", "justifications": [], "dependents": []}}`.
- **`_case_insensitive(path)`** — Probes whether the current FS distinguishes case; tests that need case-insensitivity call `pytest.skip`.
- **`_manifest_with(out, entries)`** — Writes a hand-crafted `.build-wiki-manifest` with SHA-256 hashes.
- **`AB` / `A`** — Two canonical `(details, groups)` tuples used throughout the ownership/convergence tests. `AB` = `{alpha: [node-a], beta: [node-b]}`, `A` = `{alpha: [node-a]}`.

### `_assign_topics(node_ids, topics) -> dict[str, list[str]]`

- `topics` is `[{"topic": "caching", "count": N}, ...]`; each node ID is matched **by prefix** against topic names (so `caching-strategy-redis` → `caching`).
- Returns `{}` for empty `node_ids`.
- Unmatched nodes always go into `"Other"`.
- With no topics at all, **everything** goes into `"Other"` (see `test_no_topics`).

### `_page_name(topic) -> str`

Slugifies a topic string:
- `"caching"` → `"caching"`
- `"My Topic!"` → `"my-topic"`
- `"hello world"` → `"hello-world"`
- `"!!!"` → `"other"` (empty-after-slug fallback)

### `_format_node(...)` — Markdown renderer for a single belief

Signature roughly:

```python
_format_node(node_id, detail, node_to_page,
              all_details=None, truth=None, hidden=None) -> str
```

Contract enforced by tests (`TestFormatNode`, `TestProvenanceFormat`):

- **Header** — always `### {node_id}`.
- **Status line** — `**Status:** {truth_value}` (e.g., `IN`, `OUT`).
- **Body** — the belief's `text`.
- **Strength/defeat lines** — `**Supports:**` for `dependents`, or `**Used by (as antecedent):**` / `**Used by (in outlist):**` when `detail["used_by"]` distinguishes the role. The two are mutually exclusive: when `used_by` is present, `**Supports:**` is not emitted.
- **Justifications**:
  - **0** → no justification block.
  - **1** → flat `**Depends on:** …` followed by `**Unless:** …`.
  - **2+** → `**Justification N:** depends on …; unless …`, one per line; the `supporting_justification` index is annotated `(active)`.
- **Cross-links** — any node in `justifications[*].antecedents`, `dependents`, `used_by.*`, or `outlist` is rendered as `[id](page.md#id)` **only if** id is in `node_to_page`; otherwise rendered bare (`unknown-node`).
- **Metadata lines** — `metadata.duplicate_of` → `**Duplicate of:** …`; `metadata.superseded_by` → `**Superseded by:** …`; both are linked when the target has a page, otherwise bare. `metadata=None` is tolerated.
- **Defeated-by** — For every node in `justifications[*].outlist`, look up `all_details` and check `metadata.defeats_node == node_id`. Emit `**Defeated by:** [x](page.md#x) (type[, reason_type])` (or `**Defeated by:** x (type)` if no page). Emitting this requires `all_details`; without it, the "Defeated by" line is silently absent (`test_no_defeaters_without_all_details`).
- **Provenance** — `**Source:** [ref](url) (lines X-Y)` when `source`/`source_url` are set (URL optional); `**Also sourced from:** …` for `sources` entries beyond the primary. Only emitted when a source exists.
- **Why OUT** — Only for `truth_value == "OUT"` and only when `truth` (a `{id: truth}` map) is provided:
  - Retracted premise → `**Why OUT:** retracted premise ({retract_reason})` if `metadata._retracted`.
  - Otherwise per-justification explanation listing which antecedents are OUT and which outlist nodes are IN.
  - `**Why OUT:**` is never emitted for an IN node.
- **Hidden awareness** — When `hidden` (a set of restricted IDs) contains a referenced node, the reference is replaced by `N hidden node(s)` (count only, no name). The word "secret" never appears in a formatted page (`test_hidden_ids_counted_not_named`).

The weak signature (`all_details=None, truth=None, hidden=None`) encodes a layering rule: **every optional context parameter only adds information; omitting it degrades gracefully to a bare, unlinked rendering.**

### `_linkify(content, current_page, node_to_page, all_ids)`

Textual rewriter that turns snake/kebab node IDs into cross-page Markdown links. Documented rules:

- Skip IDs whose page **is** `current_page` (no self-links).
- Skip IDs already inside a `[id](…)` markdown link.
- Match **longest ID first** (so `node-alpha-extended` becomes a link, not `node-alpha` + trailing `-extended`).
- Composes with `_format_node`: page bodies are post-processed by `_linkify`, which is why escaping/ordering matters.

### `_format_beliefs_for_prompt(node_ids, details) -> str`

Plain-text (non-Markdown) rendering for the LLM prompt. Format:

```
### node-a
Status: IN
Text: A is true
Depends on: node-b
Supports: node-c
```

Missing IDs are silently dropped (`test_skips_missing_nodes` returns `""`).

### `generate_wiki_page(topic, node_ids, details, model, max_tokens) -> str`

Shim over `reasons.llm.invoke_model(prompt, …)`. Prompt must include both the topic name and every node id (so the model is grounded). Returns the model's text verbatim.

### `build_wiki(details, groups, output_dir, model=None, parallel=1) -> dict`

The public library entry point. Returns a dict with (at least) these keys, all asserted across tests:

| Key | Meaning |
|---|---|
| `pages` | number of topic pages written (excludes `index.md`) |
| `total_nodes` | number of nodes rendered |
| `removed` | owned files deleted because they're no longer produced |
| `kept` | owned-looking files retained because the user edited them |
| `overwritten` | files at a page name that existed before this build |
| `left` | owned pages retained because this build produced no pages |

Behavioral contract:

- Writes `index.md` plus one `{slug}.md` per topic group.
- Index lists topics with `[name](slug.md)` link and a table `| Topic | Beliefs | IN | OUT |`.
- Empty DB → `index.md` contains `No beliefs found`; `total_nodes == 0`, `pages == 0`.
- Slug collision between `index` (reserved) and a topic named `index` resolves the topic's page to `index-topic.md`.
- Duplicate slugs across different topics produce two distinct files (suffix resolution).
- `model=` opts into LLM-generated bodies; `parallel=N` spreads generation across N workers (all pages still written).
- When `generate_wiki_page` raises, the build **falls back** to the default `_format_node` template rather than failing.

### `api.build_wiki(output_dir, status=None, model=None, visible_to=None, db_path=None)`

Facade in `reasons.api` that reads from the store and delegates. Notable contracts:

- `status="IN"` filters to IN nodes: `total_nodes < full`.
- `visible_to=[]` hides beliefs with `access_tags=["restricted"]` — the dependent that references them is not named (see `test_visible_to_does_not_name_hidden_dependent`).
- The `db` fixture produces `total_nodes == 5`.
- `overwritten`/`removed`/`kept`/`left` propagate from `build_wiki`.

### CLI surface (`reasons build-wiki`)

- `--help` includes `build-wiki` / `wiki` / `manifest` / `same bytes` keywords.
- `-o/--output` required; `--status IN` supported.
- Successfully prints `Wiki written to …`; on no-pages prints `No pages written` + `left in place`; on rebuilt wiki prints `Removed …` and `Overwrote N file(s)`.

## Patterns

1. **Manifest-based ownership tracking.** A `.build-wiki-manifest` file in the output dir records SHA-256 of every file the tool wrote. Removal requires (a) match in the manifest, and (b) current bytes match the recorded hash. This gives the property "a build never removes a file whose current bytes it did not write."

2. **Deterministic inputs, deterministic outputs.** `_details(*ids)` builds maximal synthetics so tests can call `build_wiki` without a DB. This separates "rendering" from "store access".

3. **Monkeypatch-based fault injection.** `_interrupt_after` and `test_interruption_at_the_final_manifest_leaves_pages_recorded` patch `reasons.build_wiki._write_file` / `_write_manifest` to raise `KeyboardInterrupt` mid-build, then assert the cleanup invariant on the **next** build. Crash safety is a first-class contract here.

4. **Case-insensitivity awareness.** Tests use `_case_insensitive(tmp_path)` to `pytest.skip` on non-FS tests. On macOS-style filesystems, `README.md` and `readme.md` are the same file; the tool must not treat a case-variant user file as its own.

5. **Executable security policy.** `TestManifestContainment` is essentially a security regression suite for a manifest that could smuggle in `../outside.md`, absolute paths, subdirectories, symlinks, case-collapsed names, or a symlinked temp manifest. Each test isolates one vector.

6. **Two-phase manifest write.** `_write_manifest` is called at least twice per build (preliminary + final). The preliminary records all intended pages, so an interrupt during page-writing still leaves them owned for a future cleanup.

7. **Ownership as a state machine over a directory.** Tests partition directory contents into disjoint classes:
   - **Our file, unchanged** → removable when no longer produced (`removed`).
   - **Our file, user-edited** → retained (`kept`).
   - **User file at a page name** → overwritten next build (`overwritten`), then owned from then on.
   - **User file with our exact page bytes** → legitimately treated as ours after one build ("same bytes" rule in `--help`).
   - **User file we've never seen** → untouched.

## Dependencies

**Imports from the test side:**

- `reasons.api` — `build_wiki`, `add_node`, `add_justification`, `add_source`, `set_metadata`, `retract_node`.
- `reasons.build_wiki` — `_assign_topics`, `_format_beliefs_for_prompt`, `_format_node`, `_linkify`, `_page_name`, `build_wiki`, `generate_wiki_page`, plus internals `_write_file`, `_write_manifest` (patched, so these names are part of the test contract).
- `reasons.cli.main` — the CLI dispatcher.
- `reasons.llm.invoke_model` — patched only in `TestGenerateWikiPage`.
- Standard: `os`, `sys`, `io.StringIO`, `unittest.mock.patch`, `pytest`, `re`, `hashlib`, `json`.

**Imported by:** nothing (test file, terminal module).

**Indirect coupling:** every test that patches `reasons.build_wiki._write_file`, `reasons.build_wiki._write_manifest`, `reasons.build_wiki.generate_wiki_page`, or `reasons.llm.invoke_model` implicitly asserts that those symbols live at those paths with those signatures. Renaming an internal helper breaks these tests — deliberate, since crash-safety rests on them.

## Flow

`build_wiki(details, groups, output_dir, model, parallel)`:

1. Resolve slugs via `_page_name` over group names; reserve `index` for the index (collisions become `index-topic.md`); disambiguate remaining duplicate slugs.
2. Build `node_to_page: {node_id → "{slug}.md"}` for cross-linking.
3. **Compute all page content in memory.** For each group:
   - LLM mode → `generate_wiki_page(topic, node_ids, details, model, max_tokens)` (parallelised when `parallel > 1`); on exception → fall back to the default per-node template.
   - Non-LLM mode → concatenate `_format_node(...)` for each node, then `_linkify(...)` for cross-page links.
4. Write **preliminary manifest** covering the union of pages this build intends to own and previously-owned pages that still exist with matching hashes. This is what makes `KeyboardInterrupt` inside step 5 or step 6 still recoverable.
5. Ensure `output_dir` exists; write each page via `_write_file`.
6. Write `index.md` (with `Beliefs across Pages` header and `| Topic | Beliefs | IN | OUT |` table).
7. Write **final manifest** listing exactly the files written.
8. Perform cleanup against the **previous** manifest:
   - For each previously-owned file **not** re-written in this build:
     - Exists, hash matches manifest, path is contained, not a symlink, not a subdirectory → delete, add to `removed`.
     - Exists, hash mismatched → add to `kept`, retain.
     - Missing → ignore.
   - If this build wrote no pages (empty DB) → leave prior pages untouched and report them in `left`.
9. Return `{pages, total_nodes, removed, kept, overwritten, left}`.

**Directory invariants that cleanup must respect** (from `TestManifestContainment`):

- Reject `../outside.md`, absolute paths.
- Reject any path with a `/` (subdirectory).
- Reject symlinks.
- Reject case-variant spellings of an existing user file.
- Reject through a symlinked `.build-wiki-manifest.tmp`.
- A malformed JSON manifest → **remove nothing** (fail safe, not fail open).

## Invariants

- **Every emitted link resolves.** `test_multi_justification_node_and_cross_page_links` walks all `[target](anchor)` links in every page and asserts both the page exists and `### {anchor}\n` is present on it. This is the strongest structural invariant in the file.
- **`index.md` is always written**, even for an empty store.
- **Manifest paths are strictly relative and "flat"**: no leading `/`, no `..`, no `/`.
- **Symlinks are never deleted or followed during cleanup**, only reported (`test_symlink_at_a_page_name_is_reported_and_not_recorded`).
- **User bytes are sacred**: any file whose content differs from the manifest hash is `kept`, not deleted, even if it lives at a page name we write.
- **Equal bytes = ownership**: after one build, a file with content identical to a page we would write is treated as ours (this is why old-version directories converge — see `TestConvergenceWithoutManifest`).
- **Hidden nodes are counted, never named** anywhere in the output.
- **Interruption safety**: a build interrupted during page-writing or during the final manifest write still leaves its newly-written pages recorded so a subsequent build can clean them.
- **`removed`, `kept`, `overwritten`, `left` are disjoint** and each names only relative filenames (as seen in `_manifest_lists_the_files_written` and CLI output tests).

## Error Handling

- **LLM failures are swallowed at the page level** — `generate_wiki_page` raising falls back to `_format_node` output (`test_llm_failure_falls_back`); a single bad LLM call never aborts the wiki.
- **Malformed manifest is swallowed** — parsing fails, the manifest is treated as empty, and **no files are removed** (`test_malformed_manifest_removes_nothing`). Fail-safe, not fail-open.
- **Unwritable / interrupted writes propagate** — `KeyboardInterrupt` from `_write_file` or `_write_manifest` is not caught; it's the caller's job to retry. The invariant is only that the *next* build cleans up correctly.
- **Missing `all_details`, missing `truth`, missing `hidden`, missing optional metadata** — all optional parameters of `_format_node`. Absence produces a *degrades-gracefully* rendering; no exceptions.
- **Missing nodes in `details`** — silently skipped by `_format_beliefs_for_prompt` and by `_format_node` (unlinked references), never throwing.
- **CLI errors** — `run_cli` catches `SystemExit` and normalizes `.code` (`None` → `0`), letting tests assert success/failure via `code`.

## Topics to Explore

- [file] `reasons/build_wiki.py` — The implementation these tests pin down: page assembly, `_write_manifest` two-phase protocol, and cleanup/containment checks.
- [function] `reasons/build_wiki.py:_format_node` — The most complex renderer; the largest share of assertions in this file target its branches.
- [function] `reasons/build_wiki.py:_write_manifest` — The crash-safety boundary; interruption tests here explain the two-phase manifest write.
- [file] `reasons/api.py` — The `build_wiki` facade and how `status`, `visible_to`, and DB reads are wired to the pure `build_wiki`.
- [file] `reasons/cli.py` — The `build-wiki` subcommand and its user-facing output ("Removed", "Overwrote", "No pages written").

## Beliefs

- `build-wiki-manifest-tracks-sha256-per-file` — The output directory's `.build-wiki-manifest` stores `{"files": {relative_path: sha256_hex_digest}}`; only entries whose on-disk hash still matches are eligible for removal.
- `stale-page-removal-requires-unchanged-hash` — A previously-written page is deleted only when its current bytes still match the manifest hash; edited files are retained and reported in `kept`.
- `manifest-paths-outside-output-dir-are-ignored` — Manifest entries containing `..`, absolute paths, nested subpaths, symlinks, or case-collapsed spellings are never removed and never written through.
- `link-resolution-is-an-invariant` — Every emitted `[id](page.md#id)` cross-reference resolves to a real page in the output directory and a matching `### id` heading on that page.
- `empty-db-writes-index-with-no-beliefs` — When `details` is empty, `build_wiki` still writes `index.md` (containing `"No beliefs found"`), returns `pages == 0`, `total_nodes == 0`, and `removed == []`.
- `llm-failure-falls-back-to-template` — When `generate_wiki_page` raises in LLM mode, `build_wiki` writes the default `_format_node` template page instead of propagating the error.
- `preliminary-manifest-enables-interrupt-recovery` — A build interrupted while writing pages or during the final `_write_manifest` still leaves its new pages recorded, so the next build removes them.
