---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: How other commands record provenance (`log` command referenced in `README.md:179`, `reasons/network.py:24` propagation log); informs how much metadata should ride on `matches`.

# How provenance is recorded elsewhere — and what it implies for `matches`

## 1. The propagation log is a flat, append-only audit list on the `Network`

`reasons/network.py:24` initializes it:

```python
self.log: list[dict] = []  # propagation audit trail
```

It lives on the `Network` object, not on individual `Node`s. The observable call sites show the intended record shape — an `(action, node_id, detail)` triple:

- `add_node` → `self._log("add", id, node.truth_value)` (after computing the initial truth value)
- `retract` → `self._log("retract", node_id, reason or "OUT")`

So the audit trail tells you *that* a transition happened, *to which node*, and *a short detail* (the resulting truth value, or the retraction reason). It is deliberately minimal — no diffs of justifications, no per-call metadata payload.

Note the separation of concerns: the retraction **reason** is also written onto the node itself as `node.metadata["retract_reason"]`, alongside `node.metadata["_retracted"]`, `node.retracted_at`, and `node.updated_at`. The log gets a one-liner; the node keeps the durable "why am I OUT" state.

## 2. The `log` command (README.md:179)

The command table documents `reasons log` as "Show propagation audit trail". That is the user-facing surface over `Network.log`, so provenance is retrievable on demand rather than being baked into every command's output.

**Caveat / observation gap:** the grep for a `log` command handler (`def .*log`, `log_command`, `@.*command.*log`) returned **zero matches** in `reasons/cli.py`. Either the handler is named differently (e.g. `cmd_log`) or it lives outside the searched pattern. The actual CLI wiring is **not** in the observations and should be inspected before relying on any format guarantee.

## 3. Network-level provenance lives in `meta`, built by `metadata.build_meta`

`reasons/network.py:25` declares `self.meta: dict[str, str]` with the comment `# schema_version, project_name, etc.`. `reasons/metadata.py` is the documented single source of truth for those fields:

- `SCHEMA_VERSION = "1.0"`
- `build_meta(project_name, node_count, created_at)` returns `schema_version`, `project_name`, `created_at`, `updated_at`, `node_count`, `generator` (`ftl-reasons/<version>`)

The docstring at `reasons/metadata.py` (lines 1–5) states this dict is shared by JSON export, markdown export, and SQLite/PostgreSQL storage. So export-level provenance is a **single dict per store**, not repeated per node or per row.

## 4. Node-level provenance is a fixed schema of fields, not free-form

`Network.add_node` (`reasons/network.py:80–101`) declares the full set of provenance-carrying parameters:

`source`, `source_url`, `source_hash`, `date`, `metadata`, `created_at`, `updated_at`, `reviewed_at`, `verified_at`, `retracted_at`

Plus computed `text_hash` and per-justification `content_hash` (via `reasons/merkle.py`). These fields are attached to nodes once and reused by every command that renders a node.

## 5. A separate "provenance" concept: access tags

Worth distinguishing: `reasons/api.py:307` documents `access_tags` as "Data source provenance tags for access control", surfaced by `--access-tags` (`reasons/cli.py:3422`) and filtered by `--origin` (`reasons/cli.py:3941`, `4355`). This is provenance-for-visibility, orthogonal to the propagation log. Don't conflate the two when deciding what `matches` should carry.

## 6. What `matches` currently carries

Two implementations exist:

- **Semantic path** — `reasons/derive.py:611–619`: `matches = []`, `matches.append((nid, sim))`, sort by descending similarity, return. That is **id + score only** — no source, no status, no log entries.
- **Keyword path** — `reasons/api.py:3184–3217`: `_match`/`_find` return `Node` objects, so callers get the full node schema for free. The docstring at `reasons/api.py:3124–3136` describes ordering and inclusion rules (OUT matches appended when `include_out=True`, 20-row cut), which is metadata about the *result set*, not per-match payload. `reasons/api.py:3203` returns `named_nodes + [node for node in matches if node.id not in named_ids]`.

## 7. Implication for how much metadata should ride on `matches`

The codebase follows a clear layered rule:

1. **Transitions → `Network.log`** (one small `{action, id, detail}` entry per change).
2. **Export identity → `Network.meta` / `build_meta`** (one dict per store).
3. **Durable per-node facts → node fields** (`source`, `source_hash`, `created_at`, `access_tags`, `retract_reason`, …).
4. **Result rows → the smallest thing that lets the caller act**: `(id, score)` in `derive.py`, or the `Node` itself in `api.py`.

Applying that rule to `matches`:

- Do **not** inline propagation-log entries into each match; that duplicates an O(nodes) list per row and breaks the append-only-only-on-the-Network invariant.
- Do **not** inline `build_meta` either; it is a store-level invariant, identical for every row.
- Safe to carry: `id`, similarity/score, and status/access fields that *vary per row* and are already on the node (so `derive.py` could return `Node` references or a small projection instead of bare tuples if callers need them without a second lookup).
- If a caller needs "why is this match IN/OUT", route them to `explain`/`trace` over the node's justifications — the code already keeps that data on the node rather than in the log.
- Keep the `include_out` / 20-row-cut behaviour documented at `reasons/api.py:3124–3136` as result-set metadata (counts, ordering), which is cheaper than enriching every row.

## What's missing from the observations

- The body of `_log` (dict schema, timestamps, ordering guarantees).
- The `reasons log` CLI handler — it did not match the grep pattern, so its formatting/filters are unknown.
- Whether any `matches`-producing command currently attaches node metadata (the grep only shows `_match`/`_find`, not their return construction in full).
- The SQLite/Postgres storage layer that consumes `build_meta` — how `log` entries are persisted (if at all) across restarts.

## Topics to Explore

- [function] `reasons/network.py:_log` — The exact dict shape and whether it timestamps or truncates; this is the contract `reasons log` renders.
- [file] `reasons/cli.py` — Find the actual `log` subcommand handler (the grep pattern missed it) to see filters and output format.
- [function] `reasons/api.py:_find` — The keyword path's node-returning match builder; compare with `derive.py`'s tuple-returning version.
- [file] `reasons/metadata.py` — Confirm how `build_meta` output is consumed by exporters and the SQLite/Postgres backends.
- [general] `matches-metadata-contract` — Decide and document which per-row fields (status, access_tags, source) `matches` may expose without breaking the layered provenance rule.

## Beliefs

- `propagation-log-is-network-level-append-only-list` — `Network.log` is initialized empty at `reasons/network.py:24` and written only through `_log` calls in `add_node` and `retract`.
- `retract-records-reason-on-node-not-only-log` — `retract` stores the reason in `node.metadata["retract_reason"]` and sets `_retracted`/`retracted_at`/`updated_at`, while the log receives only a short detail string.
- `build-meta-is-single-source-of-truth-for-export-provenance` — `reasons/metadata.py:build_meta` is documented as the shared source for `schema_version`, `generator`, timestamps, and `node_count` across JSON, markdown, and DB storage.
- `similar-matches-contain-id-and-score-only` — `reasons/derive.py:611–619` returns a sorted list of `(nid, similarity)` tuples with no node fields attached.
- `keyword-matches-return-node-objects` — `reasons/api.py:_match`/`_find` yield `Node` instances, so callers get the node's provenance fields without a separate lookup.
- `access-tags-implement-source-provenance` — `api.py:307` defines `access_tags` as "Data source provenance tags for access control", a visibility concern distinct from the propagation audit trail.
