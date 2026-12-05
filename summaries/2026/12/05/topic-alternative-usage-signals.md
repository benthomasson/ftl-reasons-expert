---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Sourcegraph, grep.app, Libraries.io dependents, and PyPI download stats as alternatives or complements to GitHub code search.

# Explanation

## Short answer

**The observations do not contain any actual integration with Sourcegraph, grep.app, Libraries.io, or PyPI download stats.** The search pattern matched several terms, but almost every hit is a false positive from the belief-tracking domain rather than from a code-search or package-analytics domain:

| Match term | Where it appears | What it actually means |
|---|---|---|
| `dependents` | `reasons/__init__.py:38`, `reasons/network.py:27`, `reasons/compact.py`, `reasons/mcp_server.py`, etc. | Reverse index of the **belief network** — "which beliefs are justified by this one" — not "which packages depend on this package" |
| `PyPI` | `CHANGELOG.md:110, 115` | Only that the tool itself was published as `ftl-reasons` |
| `search` | `reasons/cli.py:1351 cmd_search_sources`, `tests/test_search_sources.py` | Local SQLite **FTS5** search over document chunks, **not** remote code search |
| `source_type` | `tests/test_source_type.py`, `reasons/api.py:290-382` | Provenance tag on a belief (`code`, `document`, `self-description`, `derived`) |
| Code search | Only `search_sources` (FTS5 over `chunks.db`), no GitHub/Sourcegraph/grep.app clients |

So the direct answer is: **this repo does not consume any of those four services.** The remainder of this section (a) draws the structural analogies that do exist, and (b) explains the general landscape, clearly labeled as background rather than as code facts.

## What the codebase *does* have that rhymes with these tools

There are four design decisions in this repo that map onto the same problems the external tools solve. That's probably why someone grepped for those terms.

### 1. A local "dependents" reverse index — the analog of Libraries.io dependents

`reasons/network.py:27-42` defines `_rebuild_dependents()` as *the* single canonical implementation of the reverse index:

```python
def _rebuild_dependents(self) -> None:
    """Rebuild the dependents reverse index from justifications.
    This is the single canonical implementation. All other rebuild
    call sites should delegate here.
    """
    for node in self.nodes.values():
        node.dependents = set()
    for node in self.nodes.values():
        for j in node.justifications:
            for ant_id in j.antecedents:
                if ant_id in self.nodes:
                    self.nodes[ant_id].dependents.add(node.id)
```

Call sites in `reasons/import_agent.py:31-37` and `:84` delegate to it via `_fixup_dependents(network)`. The semantic is identical to what Libraries.io exposes for packages: *"what depends on X?"* The differences are scope and trust — this index is scoped to one belief network, and it is rebuilt from a stored justification graph rather than from registry metadata.

You can see it surface in the CLI at `reasons/compact.py:146-147`:

```python
dep_count = len(node.dependents)
dep_info = f" ({dep_count} dependents)" if dep_count else ""
```

That's the same "how load-bearing is this?" signal Libraries.io gives you, applied to beliefs instead of packages.

### 2. A local FTS5 "search sources" command — the analog of grep.app / Sourcegraph

`reasons/cli.py:1351 cmd_search_sources` is registered in `reasons/cli.py:4166` as the `search-sources` subcommand. It calls `search_source_chunks(query, db, top_k)` from `reasons/ask.py`. The storage model is defined in `tests/test_search_sources.py:12-26`:

```python
CREATE VIRTUAL TABLE chunks_fts USING fts5(text, content=chunks, content_rowid=id)
```

So `search-sources` is a **local** lexical/BM25-ish search over indexed chunks — no network calls to GitHub, Sourcegraph, or grep.app. It's the closest structural analog to a code-search tool in this repo, but it searches documents about beliefs, not code.

### 3. Provenance metadata — the integration point where external search results *would* land

`reasons/api.py:290-382` (the `add_node` function) and `reasons/api.py:1079-1096` (`add_source`) are the natural sink for any external code-search hit:

```python
def add_source(node_id: str, source_ref: str, source_type: str = "", ...):
    ...
    "INSERT INTO sources (node_id, source_type, source_ref, source_url, label, added_at) ..."
```

The valid `source_type` values are enforced at `reasons/api.py:370-372` and asserted in `tests/test_source_type.py:22-24`:

```
["code", "document", "self-description", "derived"]
```

The `"code"` value is the one that would carry a GitHub / Sourcegraph / grep.app hit. The `source_url` column is where you'd paste a file URL like `https://sourcegraph.com/github.com/.../-/blob/...` or a `github.com/.../blob/...` link. Nothing in the repo currently populates those fields from any of the external services.

### 4. Source hashing — what *enables* clippings from external search to stay trustworthy

`reasons/check_stale.py` (referenced in `CLAUDE.md`) implements `hash_sources` / `check-stale`, and `reasons/merkle.py` defines per-justification hashes. `network.py` computes `source_hash` at node creation (see `add_node` and `_entrenchment` which rewards nodes with `source_hash`). This is the mechanism that would let you cite a snippet returned by Sourcegraph or grep.app and later detect that the upstream file changed — the same reason `Libraries.io` requires re-fetching a package's manifest when its version changes.

## The general landscape (not from these observations)

Because the reader asked conceptually, here is how the four tools relate to GitHub's built-in code search, flagged explicitly as outside the repo:

- **Sourcegraph** — cross-repo, cross-host code search with structural/regex queries, language-aware symbols, and a "definition + references" model akin to a distributed IDE. It complements GitHub code search by covering repositories you don't host on GitHub and by indexing at the symbol level rather than the file level.
- **grep.app** — extremely fast literal/regex search across a large crawl of public GitHub repos. It's a complement because it is indexed *differently* (third-party mirror, not GitHub's own index) and is often faster at broad regex queries, but it has no private-repo coverage and weaker structural filtering.
- **Libraries.io dependents** — inverts the dependency graph: given a package, which packages and repositories list it as a dependency? GitHub code search can't answer that; it finds strings, not resolved dependency edges. This is the only one of the four that maps to the `dependents` reverse index in `network.py`, just at package-registry scale.
- **PyPI download stats** — the popularity signal that Libraries.io / GitHub stars / Sourcegraph don't directly expose. It tells you whether a *candidate library* you're considering is actually used, which code search cannot infer from a single repo.

In practice you'd combine them: use Sourcegraph or grep.app to find *where a pattern occurs*, GitHub code search for repos you already know, Libraries.io dependents to see *who is downstream of a package*, and PyPI downloads as a prior on *whether it's worth looking at all*.

## What's missing from the observations to answer this properly

If the goal was to document how *this repo* uses those tools, the following are absent and would need to be inspected:

- Any module under `reasons/` that makes HTTP requests to `sourcegraph.com`, `grep.app`, `libraries.io`, or `pypistats.org` — none appear in `search_terms_in_python`.
- Any dependency in `pyproject.toml` / `requirements*.txt` on an HTTP client used specifically for those services (only `requests` or `httpx` presence would hint at this).
- Any CLI subcommand such as `search-remote`, `dependents`, or `downloads` — only `search-sources` exists (`reasons/cli.py:4166`).
- Any test fixture or docs example that references a real Sourcegraph/grep.app/Libraries.io URL — `tests/test_search_sources.py` and `tests/test_source_type.py` only exercise local FTS5 and local metadata.

Without those, the honest conclusion is the one at the top: **the grep hit is coincidental.**

## Topics to Explore

- [file] `reasons/network.py` — `_rebuild_dependents` (lines 27-42) and `_entrenchment` (lines ~310-360) are the canonical reverse-index and load-bearing-score logic; the direct local analog of Libraries.io dependents.
- [function] `reasons/cli.py:cmd_search_sources` — Entry point for `search-sources`; the local FTS5 analog of grep.app / Sourcegraph, and the place a remote-search backend would be wired in.
- [file] `reasons/api.py` — `add_node` (290-382) and `add_source` (1079-1096) define the provenance schema (`source_type`, `source_ref`, `source_url`) that external search results would populate.
- [file] `reasons/check_stale.py` — Source-hash staleness detection; the mechanism that keeps external citations (from Sourcegraph / grep.app / GitHub) verifiable over time.
- [general] `pyproject-dependencies` — No HTTP client for Sourcegraph / grep.app / Libraries.io / pypistats is visible in the observations; check `pyproject.toml` to confirm there is no hidden integration.

## Beliefs

- `_rebuild_dependents-is-single-source-of-truth` — `network._rebuild_dependents()` is the one canonical implementation of the reverse index, and callers in `reasons/import_agent.py:37` and `:84` delegate to it via `_fixup_dependents`.
- `source-types-are-enforced` — Only `code`, `document`, `self-description`, and `derived` are valid `source_type` values; any other value raises `ValueError` (see `reasons/api.py:370-372` and `tests/test_source_type.py:22-24`).
- `search-sources-is-local-fts5` — `cmd_search_sources` queries a local SQLite `chunks_fts` FTS5 table; it never calls GitHub, Sourcegraph, or grep.app (see `reasons/cli.py:1351` and `tests/test_search_sources.py:12-26`).
- `build-meta-generator-is-ftl-reasons` — `reasons.metadata.build_meta` always emits `generator = "ftl-reasons/<version>"` via `importlib.metadata.version` (`reasons/metadata.py:12-24`).
- `add-source-persists-provenance-columns` — `api.add_source` writes `node_id, source_type, source_ref, source_url, label, added_at` into the `sources` table (`reasons/api.py:1079-1096`), which is where external search hits would be recorded.
