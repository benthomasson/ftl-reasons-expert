---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Search all 83 `source_path` usages for the one involved in GitHub blob URL rewriting, not just local import/verification paths.

## The Short Answer

There isn't one — and that's the finding. **None of the visible `source_path` usages performs the GitHub blob URL rewrite.** The rewriter is a separate function in `reasons/check_stale.py` (docstring at line 572, regex at line 577) that operates on a `url` argument, not on anything named `source_path`. `source_path` in this codebase is consistently a *local filesystem* concept; blob URL rewriting is string surgery on the node's `source_url` field. That's exactly why a `source_path` grep won't land you on the rewriter — the two concerns live in the same file but never share an identifier.

## What the Visible `source_path` Hits Actually Are

A caveat first: the observation reports `total_count: 83` but the matches array lists only **30 entries**, so the listing is truncated — roughly 53 usages (likely CLI plumbing, the pin command, or tests) are unaccounted for. Everything below covers the visible 30, and an independent `github.com` search corroborates the conclusion.

**1. Import plumbing — `reasons/import_agent.py` (22 hits).** `source_path` is the local path of the claims file being imported. It threads from four public wrappers (signatures at lines 528, 552, 570, 590; dispatched at 544, 561, 582, 599) into `_import_claims` (263) / `_sync_claims` (336) and `_ensure_agent_nodes` (40). It does three things:
- becomes the node's `source` (lines 53, 63),
- registers the repo root: `network.repos[agent_name] = str(Path(source_path).resolve().parent)` (lines 271, 344),
- stamps `"imported_from": source_path` into metadata (lines 293, 390, 446).

`Path(...).resolve()` is the tell: local path, full stop.

**2. Verification plumbing — `resolve_source_path`.** Defined at `check_stale.py:145`, consumed by `verify.py:60` and `check_quotes.py:358, 361` (note: the grep pattern `source_path` matches inside the *function name* `resolve_source_path`, which is why these hits appear at all). In `check_quotes`, a ref is first split by `split_source_lines` (the `path/to/file.md:12-40` convention); the path part is then resolved against the `repos` registry, `db_dir`, and the node's `agent`. Note the chain: `source_path` at *import* time populates `network.repos` (import_agent.py:271/344), and `resolve_source_path` at *verification* time consumes it. Local in, local out.

**3. Docstrings.** `repair_premises.py:136` and `review_premises.py:136` describe a `source_path -> file content` mapping. Local again.

## Where the Blob URL Rewriting Actually Lives

In `reasons/check_stale.py`:

- **line 572** — docstring: `"""Rewrite GitHub blob URL from branch ref to commit SHA.`
- **line 577** — `m = re.match(r'(https://github\.com/[^/]+/[^/]+/blob/).+', url)` — note the argument name: `url`.

Per `find_github_url_references`, that regex is the only `github.com` pattern in production code. (That search evidently didn't cover `tests/` — `test_roundtrip.py:29` and `test_pin_sources.py:95` contain `github.com` literals — so read "only" as "only under `reasons/`.")

Its behavior is pinned by `tests/test_pin_sources.py:95-98`:

```python
url = "https://github.com/owner/repo/blob/main/path/to/file.py"
...
assert result == f"https://github.com/owner/repo/blob/{sha}/path/to/file.py"
```

The regex captures `https://github.com/<owner>/<repo>/blob/` and `.+` swallows `<ref>/<path>`; the rewrite replaces the first segment after `blob/` — the branch ref (`main`) — with a commit SHA, leaving the file path intact. That's the "pin sources" feature: a branch ref drifts, a SHA doesn't.

## Two Halves of Provenance

Nodes carry two distinct source fields, each with its own machinery:

| | Local half | Remote half |
|---|---|---|
| Field | `node.source` (+ extra source refs) | `node.source_url` |
| Machinery | `resolve_source_path` (`check_stale.py:145`) | The rewriter at `check_stale.py:572-577` |
| Fed by | `source_path` at import → `network.repos` (`import_agent.py:271/344`) | Blob URLs persisted via export (`test_roundtrip.py:29-36`) |
| Rendered by | `export_markdown.py`: `- Source: {node.source}` | `export_markdown.py`: `- Source URL: {node.source_url}`; `build_wiki.py:_format_sources` builds `[ref](url)` links |

One more corroboration: `find_raw_content_url_conversion` found **zero** matches for `raw.githubusercontent`, `urlparse`, or `quote(`. The codebase never parses or dereferences GitHub URLs — the single regex at line 577 is the entirety of GitHub URL handling. Quote and staleness checks read *local files* via `resolve_source_path`; the URL is an identifier whose ref segment gets pinned.

## What the Observations Can't Settle

- **The rewriter's name, signature, and source of `sha`.** We have lines 572 and 577 but not the surrounding body (573–576, 578+). Is `sha` an argument, or computed from a local clone via `git rev-parse`?
- **The body of `resolve_source_path`** (`check_stale.py:145+`). Does it ever receive URL-shaped refs, or only local/repo-relative paths? The absence of `urlparse` anywhere suggests the latter, but it's unconfirmed.
- **The 53 unlisted `source_path` hits.** If a `pin` command exists (the test file is named `test_pin_sources.py`, and the call at lines 96–97 is unshown), its CLI plumbing may accept a `--source-path`-style flag — that would be the closest thing to "a `source_path` usage involved in pinning," but it would be an *input to* the flow, not the rewriting itself.
- **Who calls the rewriter** — `check_stale` during a staleness pass, or a standalone command. `reasons/cli.py` was neither searched nor read.

## Topics to Explore

- [file] `reasons/check_stale.py` — Read the full file: the body of `resolve_source_path` (line 145) and the rewriter (~lines 565–600) answer where the commit SHA comes from, its exact signature, and who invokes the rewrite.
- [file] `tests/test_pin_sources.py` — Shows the pin-sources feature end to end: which function the test calls, how `sha` is derived, and whether anything besides `source_url` gets pinned.
- [general] `source-data-model` — How `node.source`, `node.source_url`, `node.source_hash`, `metadata.imported_from`, and `pinned_lines` partition provenance; `export_markdown.py` and `build_wiki.py:_format_sources` show how each is persisted and rendered.
- [file] `reasons/import_agent.py` — How `source_path` at import time registers `network.repos` (lines 271, 344) — the registry `resolve_source_path` later consults, connecting import to verification.
- [function] `reasons/check_quotes.py:split_source_lines` — The `path:12-40` suffix convention and how pinned line ranges interact with source resolution and the FOUND/FOUND ELSEWHERE/MISSING statuses.

## Beliefs

- `check-stale-contains-blob-url-rewriter` — `reasons/check_stale.py` holds the codebase's only production `github.com` pattern (line 577), inside the function documented at line 572 as "Rewrite GitHub blob URL from branch ref to commit SHA."
- `source-path-maps-to-local-filesystem` — Every visible `source_path` usage denotes a local filesystem path: `import_agent.py` resolves it via `Path(source_path).resolve().parent` (lines 271, 344), and `resolve_source_path` (check_stale.py:145) exists to turn source refs into local files for `verify.py` and `check_quotes.py`.
- `blob-url-rewrite-replaces-ref-with-sha` — Pinning changes only the ref segment of a blob URL: `test_pin_sources.py:95-98` asserts `/blob/main/path/to/file.py` becomes `/blob/<sha>/path/to/file.py`.
- `github-urls-are-never-fetched` — No code matches `raw.githubusercontent`, `urlparse`, or `quote(`; GitHub URLs are treated as identifiers rewritten by regex, never parsed or downloaded — content checks always read local files.
- `source-url-is-distinct-from-source` — Nodes carry `source` (local ref) and `source_url` (GitHub blob URL) as separate fields; the rewriter targets the latter while `resolve_source_path` and the import-time `source_path` parameter operate on the former (`export_markdown.py` emits separate `- Source:` and `- Source URL:` lines for the two).
