---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: How `source` and `source_url` flow through `verify.py`, `check_quotes.py`, and `import_agent.py`; clarifies that all current provenance is filesystem-local.

# How `source` and `source_url` flow through `verify.py`, `check_quotes.py`, and `import_agent.py`

## The two fields, up front

- **`source`** — a filesystem path, optionally carrying a line pin (`doc.md:12` or `doc.md:12-40`). This is the *operative* provenance field: every code path that actually reads evidence reads this string, from disk.
- **`source_url`** — a URL string stored on the node (`reasons/__init__.py:40`), accepted by `add_node` (`reasons/network.py:77`, passed through at `:105`). It is *declarative metadata*: stored, exported, displayed in prompts, re-parsed on import — but never fetched by anything.

The short version: **`source` is the wire that carries evidence; `source_url` is a label on the box.** All content resolution funnels through a single function — `resolve_source_path` from `reasons/check_stale.py` — imported by both `verify.py` (line 57) and `check_quotes.py` (line 41).

## `verify.py` — LLM verification, content from disk only

`read_source()` (verify.py:52) is the module's only content-fetching path:

```python
path = resolve_source_path(source, db_dir=db_dir)   # verify.py:60
if not path or not path.exists():
    return None
content = path.read_text(errors="replace")          # verify.py:65
```

There is no HTTP anywhere. If the path doesn't resolve, content is `None`, and the prompt renders `(source not available)` (verify.py:85); the `VERIFY_PROMPT` rules then force an INCONCLUSIVE verdict ("If the source is unavailable, verdict must be INCONCLUSIVE").

`format_belief_for_verify()` (verify.py:74) is where the two fields diverge visually but not functionally:

- verify.py:78–79: `**Source file:** {belief['source']}` — the path that was actually read.
- verify.py:80–81: `**Source URL:** {belief['source_url']}` — interpolated into the prompt as **text only**. The LLM sees the URL as context/traceability, but the content block below it comes exclusively from the local file. The prompt's "focus on what the source document says, not general knowledge" rule keeps the URL from becoming a hallucination vector.

`verify_beliefs()` (verify.py:~118) just pairs each belief dict with its already-read local content and calls `invoke_model`. Note one asymmetry with `check_quotes.py`: `read_source` does *not* strip a `:12-40` pin from the source string before resolving — whether the caller or `resolve_source_path` handles that is not visible in the observations.

## `check_quotes.py` — literal, model-free checking, also disk-only

The module docstring is explicit: quotations are "looked up in the file the belief names as its source," and `UNRESOLVED` means "no source of the node resolves to a file" (check_quotes.py:34). Zero occurrences of `source_url` exist in this file (confirmed by the repo-wide grep) — URL provenance is completely invisible to quote checking.

The `source` string gets richer treatment here:

- `_LINE_SUFFIX` (check_quotes.py:61) and `split_source_lines()` (check_quotes.py:173) split a trailing `:12` or `:12-40` off a source path into `(path, pin)`.
- `_FileIndex` (check_quotes.py:~249) does `path.read_text(...)` and builds collapsed-whitespace views of both the whole file and each pinned line range.
- `check_quotes()` itself (check_quotes.py:~292) takes `network`, a `sources` map (`dict[str, list[tuple[str, str]]]`, shape unconfirmed in the shown portion), `repos: dict[str, Path]`, and `db_dir` — and its body (lines ~300–417) was not returned, so exactly how those parameters drive resolution is a gap.

The `repos` parameter is the handshake with `import_agent.py` (below): it maps an agent name to a local directory so that relative refs like `alphabet.md` resolve against the right checkout.

## `import_agent.py` — where the provenance strings come from

The inputs are local files by design (`reasons import-agent aap-expert ~/git/aap-expert/beliefs.md`, per the docstring). Three things happen to provenance during import:

1. **The `source` ref is copied verbatim, and its resolution context is registered.** `_import_claims()` (import_agent.py:263) sets `network.repos[agent_name] = str(Path(source_path).resolve().parent)` (import_agent.py:271) — the imported file's parent directory becomes the agent's repo root. The import file path is *also* stamped into node metadata as `imported_from` (import_agent.py:293), and even the trust premise / kill-switch nodes get `source=source_path` (import_agent.py:53, :63). Trust itself is anchored to a local file.

2. **`source_url` survives only through the JSON path.** The two normalizers are asymmetric:
   - `_normalize_markdown()` (import_agent.py:95) builds claims with keys `{id, text, is_out, source, source_hash, date, metadata, raw_justifications}` — **no `source_url`** — even though `parse_beliefs` *does* extract `- Source URL:` lines (import_beliefs.py:103, initialized at :85). So when `_import_claims` calls `add_node(..., source_url=claim.get("source_url", ""))` (import_agent.py:301), markdown-sourced agents always get an empty string. (The comment block at import_agent.py:87–93 claims both formats produce "the same claim structure" — `_normalize_json` quietly deviates by adding it at import_agent.py:158.)
   - `_normalize_json()` (import_agent.py:131) preserves `"source_url": ndata.get("source_url", "")` (import_agent.py:158).

3. **Sync reconciles `source_url` conservatively.** In the unshown sync path, node URLs are updated only when the incoming claim *has* one: `if claim.get("source_url") and node.source_url != claim["source_url"]: node.source_url = claim["source_url"]` (import_agent.py:377–378), and new nodes created during sync also receive `source_url=claim.get(...)` (import_agent.py:454). A URL removed upstream never clears the local node's URL.

## Summary table

| Stage | `source` | `source_url` |
|---|---|---|
| `import_agent.py` | Copied verbatim onto namespaced nodes; parent dir → `network.repos` (:271) | JSON claims only (:158, :301); markdown drops it (:95) |
| `verify.py` | Resolved via `resolve_source_path`, read from disk (:60, :65) | Rendered as prompt text (:80–81), never fetched |
| `check_quotes.py` | Line-pin split (:173), resolved, read from disk (:~253) | Never referenced at all |

## The headline: all current provenance is filesystem-local

Every byte of evidence content in this stack comes from `Path.read_text` behind `check_stale.resolve_source_path`. `source_url` has a full lifecycle — node field (`__init__.py:40`) → `add_node` passthrough (`network.py:77`) → MCP/API parameters (`mcp_server.py:381`, `api.py:285`) → markdown export/import round-trip (`export_markdown.py:67–68`, `import_beliefs.py:103`) → evidence text in `propose_update.py:107–109` — but nothing ever dereferences it. A belief whose only provenance is a URL verifies as INCONCLUSIVE and its quotes come back UNRESOLVED. Notably, a richer per-node sources table exists (`source_type`, `source_ref`, `source_url`, `source_hash` — `storage.py:90`, populated by `api.py:add_source` at :1079–1096, validated against a `SOURCE_TYPES` whitelist at `api.py:370`), but the checking machinery shown here still treats provenance as files.

## What the observations don't show

- `check_stale.py:resolve_source_path` itself — the actual resolution rules (db_dir-relative? repos-relative? absolute?).
- The body of `check_quotes()` (lines ~300–417) — how `sources`, `repos`, and `db_dir` are used, and the shape of the result dict.
- Who calls `verify_beliefs` — i.e., where `belief['source']` and `belief['source_url']` are populated (the `SELECT source_type, source_ref, source_url, source_hash` query at api.py:998 hints at a per-node sources fetch, but the function isn't shown).
- `import_agent.py` lines 300–600 — the sync function containing grep hits 377–378 and 454.
- The values of `SOURCE_TYPES` — whether a URL-ish source type is even representable.

## Topics to Explore

- [function] `reasons/check_stale.py:resolve_source_path` — The single choke point both verify.py and check_quotes.py use to turn a `source` string into a local Path; its search order (db_dir, repos, absolute paths) defines exactly what "filesystem-local provenance" means in practice.
- [function] `reasons/check_quotes.py:check_quotes` — The unshown body (lines ~292–417) that consumes the `sources`, `repos`, and `db_dir` parameters; confirms whether node.source, the sources table, or both drive resolution.
- [file] `reasons/import_agent.py` — Lines 300–600 hold the sync logic (grep hits at :377–378 and :454): how `source`/`source_url` drift between an agent snapshot and the network is reconciled on re-sync.
- [function] `reasons/api.py:add_source` — The per-node sources table (`source_type`/`source_ref`/`source_url`/`source_hash`, schema at storage.py:90) and the `SOURCE_TYPES` whitelist validated at api.py:370 — the richer provenance model the checkers may eventually draw from.
- [general] `verify-entry-point` — Find who builds the `(belief, source_content)` pairs fed to `verify_beliefs` (likely a verify command in api.py or cli.py) — i.e., where `belief['source']` and `belief['source_url']` are actually populated.

## Beliefs

- `verify-requires-local-source-file` — verify.py obtains source content exclusively by resolving `belief['source']` through `check_stale.resolve_source_path` and calling `Path.read_text`; a belief whose source doesn't resolve renders "(source not available)" and the prompt rules force an INCONCLUSIVE verdict.
- `check-quotes-ignores-source-url` — check_quotes.py contains no reference to `source_url`, so a node whose provenance is only a URL yields the UNRESOLVED status ("no source of the node resolves to a file").
- `markdown-import-drops-source-url` — `_normalize_markdown` (import_agent.py:95) omits `source_url` from normalized claims even though `parse_beliefs` extracts `- Source URL:` lines (import_beliefs.py:103), so nodes imported from markdown always end up with `source_url == ""` while JSON imports preserve it (import_agent.py:158).
- `agent-import-registers-repo-dir` — `_import_claims` records the imported file's resolved parent directory in `network.repos[agent_name]` (import_agent.py:271), which is what `check_quotes` consumes as its `repos` parameter to resolve relative source refs like `alphabet.md`.
- `sync-never-clears-source-url` — The agent sync path overwrites `node.source_url` only when the incoming claim carries a non-empty `source_url` (import_agent.py:377–378), so a URL removed upstream never clears the value on the local node.
