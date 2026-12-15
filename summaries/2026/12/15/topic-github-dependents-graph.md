---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Needs the `owner/repo` slug to reach `github.com/<owner>/<repo>/network/dependents`, the highest-fidelity dependent list

# Needs the `owner/repo` slug to reach `github.com/<owner>/<repo>/network/dependents`

## The short answer

**This codebase does not construct that URL, has no `owner/repo` slug extraction, and its "dependents" concept is entirely unrelated to GitHub's Dependents graph.**

The observations confirm this three ways:

- `find_network_dependents_url_references` searched for the literal string `network/dependents` and found **0 matches**.
- `find_slug_and_owner_repo_handling` found **0** production references that extract an `owner/repo` pair — the only "slug" matches are `reasons/network.py:394-395` (a nogood ID built from `"-".join(sorted(node_ids))`) and `reasons/build_wiki.py:551-560` (wiki page-name collisions). Neither touches GitHub.
- Every one of the 369 `dependents` matches lives inside the RMS truth-maintenance layer, not a GitHub API.

## What "dependents" actually mean here

This repo is a **Reason Maintenance System** implementing Doyle's TMS (`reasons/network.py:1-8`). In that vocabulary, a node's "dependents" is the **reverse index** of justifications: any node that lists this node in its `SL`/`CP` antecedents or outlist. See:

- `reasons/network.py:27-42` — `_rebuild_dependents()`: clears each `node.dependents` set, then walks every justification and adds `node.id` to `self.nodes[ant_id].dependents` and `self.nodes[out_id].dependents`.
- `reasons/network.py:44-67` — `verify_dependents()`: recomputes the expected reverse index from justifications and diffs it against the live index, returning `"extra dependents"` / `"missing dependents"` errors.
- `reasons/import_agent.py:31-37` — `_fixup_dependents(network)` simply calls `network._rebuild_dependents()`.
- `reasons/network.py:100-120` — the `add_node` path registers `id` onto `ant_id.dependents` and `out_id.dependents`.
- `tests/test_dependents_integrity.py` — asserts this reverse index stays consistent across `add`, `retract`, `assert`, `supersede`, `challenge`, `convert_to_premise`, etc.
- `tests/test_dangling_dependents.py` — asserts `_propagate` tolerates stale IDs in `dependents` (issue #22) with `action == "warn"` log entries.

None of those touch the network — they are an in-memory `set[str]` of node IDs. `reasons/network.py:38` — `dependents: set[str] = field(default_factory=set)`.

## Where a GitHub URL *does* live

The only place a GitHub URL is stored is `Node.source_url` (and `Node.metadata["accepted_pr"]`). These are forwarded verbatim or pinned to a commit SHA:

- `tests/test_pin_sources.py:95-115` — shows the only GitHub-URL *rewrite* behavior in the suite: `https://github.com/owner/repo/blob/main/path/to/file.py` → `https://github.com/owner/repo/blob/{sha}/path/to/file.py`.
- `tests/test_roundtrip.py:29,68,141,179,186,243` — shows `source_url` and `accepted_pr` are round-tripped through markdown, not parsed.

The `pin_sources` test implies **some** implementation strips the `owner/repo` prefix off a `github.com/.../blob/branch/...` URL to rewrite the branch, but the observations **do not include `reasons/pin_sources.py`** (or wherever that logic lives). That is the one file where an existing `owner/repo` parser might already be hiding, and it's not visible in this snapshot.

## What you would need to build this feature

To go from a `Node` to `https://github.com/<owner>/<repo>/network/dependents` you would need three pieces that do not exist today:

1. **An `owner/repo` extractor** that accepts the URL shapes stored in this codebase. The two shapes actually present are:
   - `https://github.com/owner/repo/blob/<ref>/<path>` (from `source_url`, seen in `tests/test_pin_sources.py:95` and `tests/test_roundtrip.py:29`)
   - `https://github.com/org/repo/pull/<n>` (from `metadata["accepted_pr"]`, seen in `tests/test_roundtrip.py:68`)

   No such helper appears in `find_slug_and_owner_repo_handling`.

2. **A URL constructor** `f"https://github.com/{owner}/{repo}/network/dependents"` — literally zero references to the `network/dependents` suffix anywhere (`find_network_dependents_url_references` → `total_count: 0`).

3. **A caller that surfaces it** — e.g., in `reasons/compact.py`, `reasons/mcp_server.py`, or `reasons/derive.py`. None of the `dependents`-tagged lines in those modules emit URLs (e.g., `reasons/compact.py:146-147` renders `f" ({dep_count} dependents)"` as a text label).

Note also: the GitHub Dependents endpoint **requires an authenticated scrape or API call** — there is no public JSON API for it. This codebase has no HTTP client for `github.com` (the `github.com` grep returns only test fixtures), so the URL would be a *link to hand to a human*, not something the RMS fetches.

## What's missing from these observations

- The implementation of the `pin_sources` rewrite (only the tests are shown) — it may already contain a `github.com/<owner>/<repo>/<...>` regex you could lift.
- Any `reasons/sources.py`, `reasons/github.py`, or similar that would be the natural home for both the extractor and the constructor.
- The rest of `reasons/network.py` (1002 lines; only lines 0-200 returned) — `_compute_truth`, `_propagate`, and `_inherit_access_tags` are not visible, though none of the visible code suggests URL handling.

## Topics to Explore

- [file] `reasons/pin_sources.py` — The only place GitHub URL parsing is implied (`tests/test_pin_sources.py:95-115`); likely holds an existing `owner/repo` extractor you could reuse for the dependents URL.
- [file] `reasons/network.py` — Read the untruncated remainder (`_compute_truth`, `_propagate`, `_inherit_access_tags`) to confirm where `Node.source_url` would flow if you attach a dependents URL.
- [function] `reasons/import_agent.py:_fixup_dependents` — Shows the established pattern for post-import bulk mutations of `dependents`; a good hook if you want to *enrich* nodes with a dependents URL after import.
- [file] `tests/test_roundtrip.py` — Documents the two URL shapes (blob and pull) the extractor must handle, plus how `source_url` / `accepted_pr` round-trip through markdown.
- [general] `github-dependents-endpoint` — GitHub's `network/dependents` page is HTML-only and requires authentication; confirming this shapes whether the output should be a link or a scraped list.

## Beliefs

- `dependents-means-tms-reverse-index` — The `dependents` attribute on `Node` is a `set[str]` of justification-derived node IDs (`reasons/network.py:27-42`), not GitHub dependents.
- `no-network-dependents-url-exists` — A grep for the literal `network/dependents` across the repo returns zero matches.
- `no-owner-repo-slug-extractor` — No production helper parses an `owner/repo` pair from a GitHub URL; the only slug logic is nogood IDs (`reasons/network.py:394`) and wiki page names (`reasons/build_wiki.py:551-560`).
- `source-url-holds-github-links` — GitHub URLs enter the system only as `Node.source_url` or `Node.metadata["accepted_pr"]` (`tests/test_roundtrip.py`), and are round-tripped unchanged.
- `pin-sources-rewrites-blob-branch-to-sha` — The only observed GitHub-URL mutation replaces the blob branch with a commit SHA (`tests/test_pin_sources.py:95-115`), suggesting the extractor work is already partially done there.
