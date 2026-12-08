---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# File: reasons/build_wiki.py

# `reasons/build_wiki.py`

## Purpose

This module owns static wiki generation for the belief network. Given caller-supplied `node_details` and topic/cluster `groups`, it writes:

- `index.md`
- one markdown page per group/topic
- an internal `.build-wiki-manifest` used to safely clean up stale pages from earlier builds

It also optionally asks an LLM to synthesize each topic page into prose. If LLM generation fails or is not requested, it falls back to deterministic per-node markdown rendering.

The module does **not** fetch beliefs from storage itself. It is a rendering/orchestration layer: callers such as `reasons/api.py` collect the node details, groups, truth map, and hidden-node set.

---

## Key Components

### Topic and link helpers

- `_TOPIC_STOP_WORDS`
  - Defined but not referenced anywhere in this file. Likely legacy or used by a related module. Do not assume `_assign_topics` uses it; it does not.

- `_assign_topics(node_ids, topics)`
  - Assigns each node to a topic by splitting the node ID on `[-._:]`.
  - Keeps words longer than 2 characters.
  - Uses the first word that exactly matches a topic label.
  - Unmatched nodes go to `"Other"`.
  - Empty groups are dropped.
  - This is case-sensitive and not frequency-based.

- `_page_name(label)`
  - Sanitizes a label into a lowercase markdown filename stem.
  - Replaces non-alphanumeric runs with `-`, strips leading/trailing `-`, and falls back to `"other"`.

- `_link(nid, node_to_page)`
  - Produces `[nid](page.md#nid)` when the node has a page.
  - Falls back to the plain node ID.

- `_links(ids, node_to_page, hidden=None)`
  - Renders visible node links.
  - Does not name hidden IDs; it emits aggregate text such as `2 hidden nodes`.

### Source formatting

- `_source_text(ref, url="", pinned_lines="")`
  - Renders a source reference as a markdown link when a URL exists.
  - Appends `(lines ...)` when `pinned_lines` is present.

- `_format_sources(node_detail)`
  - Emits `**Source:** ...` for the node’s primary source.
  - Emits `**Also sourced from:** ...` for additional `sources` rows.
  - Deduplicates an additional source only when its `source_ref` exactly equals the primary `source`.

### Dependency and OUT-reason rendering

- `_used_by(node_id, nodes, hidden=None)`
  - Computes reverse dependency roles: dependents that use `node_id` as an antecedent or as an outlist entry.
  - Expects `nodes` to map IDs to network node objects with `.dependents` and `.justifications`; this is **not** the same shape as the `node_details` dicts used by `build_wiki`.
  - Excludes hidden nodes.
  - This helper is not called inside `build_wiki`; it is likely used by the API layer to precompute `node_detail["used_by"]`.

- `_out_reason(node_detail, truth, node_to_page, hidden=None)`
  - Returns `None` unless `node_detail["truth_value"] == "OUT"`.
  - For OUT nodes:
    - no justifications → `"retracted premise"` plus optional `retract_reason`
    - `metadata["_retracted"]` → `"retracted directly"` plus optional reason
    - otherwise, explains each justification by listing antecedents that are not `IN` and outlist nodes that are `IN`
  - If no failure reason is found, emits `"holds now (run 'reasons propagate')"`.

- `_format_node(...)`
  - Renders one belief as markdown:
    - heading, status, optional `Why OUT`
    - `Duplicate of` / `Superseded by`
    - `Defeated by` lines discovered by scanning justification outlists
    - belief text
    - sources
    - active/other dependencies, per-justification details, `Used by`, or fallback `Supports`
  - Uses `supporting_justification` when valid to distinguish active antecedents from antecedents of other justifications.
  - Uses `used_by` if present; otherwise falls back to `dependents`.

### LLM synthesis

- `WIKI_PAGE_PROMPT`
  - Prompt template instructing the LLM to synthesize beliefs into encyclopedic prose, include belief IDs for traceability, and avoid adding a title.

- `_format_beliefs_for_prompt(node_ids, node_details)`
  - Produces a compact structured belief block for the prompt:
    - ID, status, text
    - active or unioned dependencies
    - dependents

- `generate_wiki_page(topic, node_ids, node_details, model, timeout)`
  - Lazily imports `.llm.invoke_model`.
  - Formats the prompt and returns the model output.
  - Exceptions propagate to `build_wiki`, which catches them per group.

### Manifest and safe file writing

- `_RESERVED_SLUGS = {"index"}`
  - Prevents topic pages from overwriting `index.md`.

- `MANIFEST_NAME = ".build-wiki-manifest"`
  - Tracks which files previous builds wrote and their SHA-256 hashes.

- `_read_manifest(output_dir)`
  - Reads `{filename: set(sha256)}`.
  - Tolerates missing, corrupt, non-dict, or malformed manifests by returning `{}`.
  - Accepts either a single hash string or a list of hashes per filename.

- `_write_manifest(output_dir, files)`
  - Atomically writes the manifest.
  - Uses `tempfile.mkstemp(..., suffix=".tmp")` and `os.replace`.
  - Cleans up the temporary file on any exception.
  - Serializes single-hash entries as strings and multi-hash entries as sorted lists.

- `_sha256`, `_file_hash`, `_is_plain_file`, `_write_file`
  - Small file/hash helpers.
  - `_is_plain_file` rejects symlinks and non-files.

- `_removable_path(output_dir, name, entries)`
  - Returns a path only when:
    - name ends with `.md`
    - name is not the manifest
    - name appears exactly in `os.listdir(output_dir)`
    - path is a plain non-symlink file
  - Otherwise returns `None`.

- `write_pages(output_dir, pages, remove_stale=True)`
  - Writes all page files and manages stale cleanup.
  - Key ownership rule: a file is recorded in the manifest as tool-owned only if:
    - it did not exist before this write, or
    - its existing bytes equal the bytes this build writes, or
    - its existing hash was already recorded in the previous manifest
  - Any other existing file at a page name is overwritten but not recorded, and is reported under `overwritten`.
  - Writes an interim manifest before writing pages, so an interrupted build does not leave written pages unrecorded.
  - Removes stale files only when:
    - the previous manifest named them
    - this build does not write them
    - they are exact plain `.md` entries in `output_dir`
    - their current hash is still one of the recorded hashes
    - `remove_stale=True`
  - Hand-edited stale pages are kept and reported under `kept`, and are no longer recorded.
  - With `remove_stale=False`, matching stale pages are left in place, reported under `left`, and remain recorded.
  - Returns `{"removed", "kept", "overwritten", "left"}`.

### Orchestrator

`build_wiki(node_details, groups, output_dir, model="", timeout=300, parallel=0, truth=None, hidden=None)`

Responsibilities:

1. Create `output_dir`.
2. Allocate unique markdown filenames for each group label.
3. Build `node_to_page` mapping for cross-references.
4. Generate `index.md` with topic counts and IN/OUT counts.
5. Optionally generate topic content with an LLM, sequentially or concurrently.
6. Render each topic page either from generated content or `_format_node`.
7. Apply `_linkify` to replace cross-page belief IDs with markdown links.
8. Call `write_pages`, with stale removal enabled only when `groups` is non-empty.
9. Return a summary with `output_dir`, `pages`, `total_nodes`, and cleanup lists.

---

## Patterns

- **Separation of concerns**: formatting helpers are small and deterministic; `build_wiki` orchestrates; `write_pages` isolates filesystem ownership and cleanup semantics.
- **Lazy import for optional LLM dependency**: `generate_wiki_page` imports `.llm.invoke_model` only when LLM generation is requested.
- **Content-hash manifest ownership**: the build tracks its own files by SHA-256 so it does not delete hand-edited files or files it merely overwrote.
- **Two-phase write with atomic manifest replacement**: manifest is written before page files and rewritten after cleanup.
- **Safe adoption**: an existing file with identical content to the new page is adopted as tool-owned, allowing a build without a manifest to take over a directory in one pass.
- **Concurrency only around LLM calls**: `ThreadPoolExecutor` bounds parallel LLM work; final page assembly remains deterministic.
- **Longest-ID-first linkification**: `_linkify` sorts IDs by length descending to reduce accidental linking inside longer IDs.
- **Defensive manifest parsing**: `_read_manifest` treats missing or corrupt manifests as empty rather than aborting the build.

---

## Dependencies

Top-level imports are all standard library:

- `hashlib`, `json`, `os`, `re`, `sys`, `tempfile`

Lazy/runtime dependencies:

- `.llm.invoke_model` inside `generate_wiki_page`
- `concurrent.futures.ThreadPoolExecutor` and `as_completed` only when LLM parallelism is requested

Imported by:

- `reasons/api.py`
- `reasons_lib/build_wiki.py` (parallel/legacy package mirror)
- `tests/test_build_wiki.py`

Expected input shape:

`node_details[node_id]` is a `show_node`-style dict containing fields such as:

- `truth_value`
- `text`
- `source`, `source_url`, `metadata.pinned_lines`
- `sources`
- `justifications` with `antecedents` and `outlist`
- `supporting_justification`
- `metadata.duplicate_of`, `metadata.superseded_by`, `metadata._retracted`, `metadata.retract_reason`
- optional `used_by`
- optional `dependents`

`_used_by` is the exception: it expects network node objects, not `show_node` dicts.

---

## Flow

1. Caller passes `node_details`, `groups`, `truth`, and `hidden` into `build_wiki`.
2. `build_wiki` sanitizes each group label into a slug:
   - `index` becomes `index-topic`
   - collisions get `-2`, `-2-2`, etc. appended
3. It builds `node_to_page` by walking each group and mapping every node ID to that group’s page file. If a node appears in multiple groups, the last group wins.
4. It creates `index.md` with a topic table sorted by belief count descending, then label ascending.
5. If `model` is set:
   - `parallel > 0` → concurrent LLM calls via `ThreadPoolExecutor`
   - otherwise → sequential LLM calls
   - per-group exceptions are logged to stderr and do not abort the build
6. For each group:
   - if LLM content exists, use it
   - otherwise render every sorted node with `_format_node`
   - join page text and run `_linkify`
7. `write_pages`:
   - plans each file and determines ownership
   - writes interim manifest
   - writes page files
   - removes or preserves stale files according to the previous manifest and `remove_stale`
   - writes final manifest
8. `build_wiki` returns the output directory, number of topic pages, total node count, and cleanup summary.

---

## Invariants

- **Every group gets a unique page filename.**
  - Slug sanitization and collision loops enforce uniqueness in this module.
  - `index` is reserved, so an `index` topic becomes `index-topic.md`.

- **`index.md` is always written by `build_wiki`.**
  - Even when `groups` is empty, `pages["index.md"]` is created and passed to `write_pages`.

- **Manifest ownership is hash-based.**
  - A file is removed only if its current hash is one of the hashes recorded for that exact filename in the previous manifest.
  - A hand-edited file with an unknown hash is kept and reported under `kept`.

- **Stale removal is exact-name and plain-file only.**
  - `_removable_path` rejects names not present exactly in `os.listdir`, symlinks, non-files, and names outside `.md`.

- **Manifest writes are atomic.**
  - `_write_manifest` uses a temp file and `os.replace`.
  - The interim manifest is written before page files so an interrupted build does not leave a written page unrecorded.

- **LLM failures are non-fatal.**
  - `build_wiki` catches per-group exceptions from `generate_wiki_page` and falls back to static rendering for that group.

- **Hidden-node masking is partially enforced.**
  - `_links` and `_out_reason` deliberately avoid naming hidden IDs.
  - However, `_format_node`’s `duplicate_of`, `superseded_by`, `used_by`, and fallback `dependents` paths do not pass `hidden` into link rendering. The caller/API must prefilter these fields if hidden IDs must never appear.
  - The index table also counts all group members, including hidden ones if present in `groups`.

- **`_linkify` avoids obvious double-linking but is not a full markdown parser.**
  - It skips an ID if `[id](` already exists anywhere in the content.
  - It matches only boundaries around lowercase alphanumerics and hyphens, not all possible ID separators.
  - It does not understand code blocks or URLs.

---

## Error Handling

- `_read_manifest` swallows `OSError`, `ValueError`, and `AttributeError`, returning `{}` for missing or corrupt manifests.
- `_removable_path` silently returns `None` for unsafe or non-removable entries.
- `_write_manifest` cleans up its temp file on `BaseException` and re-raises the original failure.
- `generate_wiki_page` does not catch LLM/import errors; `build_wiki` catches them per group and logs `WARN` to stderr.
- Page rendering errors not related to LLM generation generally propagate; e.g. malformed `node_detail` objects can raise during `_format_node`.
- Filesystem errors in `write_pages`, `_write_file`, `os.remove`, or `os.replace` propagate to the caller.

---

## Topics to Explore

- [file] `reasons/api.py` — Shows how `node_details`, `groups`, `truth`, `hidden`, and possibly `used_by` are assembled before calling `build_wiki`.
- [function] `reasons/build_wiki.py:write_pages` — The manifest ownership and stale-removal rules are the most subtle behavior in this module.
- [file] `tests/test_build_wiki.py` — Covers page generation, manifest behavior, stale cleanup, and edge cases around hidden IDs and LLM fallback.
- [file] `reasons/llm.py` — Defines `invoke_model`, including timeout and error behavior that `generate_wiki_page` relies on.
- [general] `hidden-node-masking` — Audit whether index counts, duplicate/superseded links, `used_by`, `dependents`, and `_linkify` can leak hidden IDs.

## Beliefs

- `build-wiki-produces-index-md` — Calling `build_wiki` always adds `index.md` to the pages passed to `write_pages`.
- `write-pages-requires-recorded-hash-for-removal` — A stale page is removed only if its current SHA-256 is one of the hashes recorded for that exact filename in `.build-wiki-manifest`.
- `build-wiki-swallows-per-group-llm-errors` — Exceptions from `generate_wiki_page` are caught per group, logged to stderr, and do not abort the build.
- `hidden-ids-map-to-counts-in-link-helpers` — `_links` and `_out_reason` render hidden node IDs as an aggregate count rather than naming them.
- `manifest-is-written-before-pages` — `write_pages` writes an interim manifest before writing page files and rewrites it after stale cleanup.
