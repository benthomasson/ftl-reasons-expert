---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: The missing authoritative lookup: `api.deps.dev/v3alpha/systems/pypi/packages/ftl-reasons` (or libraries.io equivalent) is what would actually justify or refute "no PyPI dependents."

## Why this lookup is missing — and why it matters

The claim "no PyPI dependents" is an **empirical statement about the public PyPI ecosystem**: it asserts that no package on PyPI declares a dependency on `ftl-reasons`. Nothing in this codebase can produce or test that claim, and the search evidence confirms it explicitly.

### 1. The `dependents` field is a false friend — it's an internal TMS reverse index

The only "dependents" concept in this repo lives inside the belief network:

- `reasons/__init__.py:38` declares `dependents: set[str] = field(default_factory=set)  # reverse index` on the `Node` dataclass.
- `reasons/network.py:27-46` — `_rebuild_dependents()` clears every node's set and rebuilds it by walking each node's **justifications**:

```python
for node in self.nodes.values():
    for j in node.justifications:
        for ant_id in j.antecedents:
            if ant_id in self.nodes:
                self.nodes[ant_id].dependents.add(node.id)
        for out_id in j.outlist:
            if out_id in self.nodes:
                self.nodes[out_id].dependents.add(node.id)
```

- `reasons/network.py:48-72` — `verify_dependents()` compares the live index against what justifications imply.

So a node's `dependents` are **other nodes in the same belief network that list it as an antecedent or outlist member**. That is a Doyle-style TMS structure (see the module docstring at `reasons/network.py:1-8`), completely orthogonal to "which packages on PyPI depend on `ftl-reasons`."

### 2. Every downstream "dependents" consumer is consuming the internal index

- `reasons/build_wiki.py:146-149` and `:211-213` read `node_detail.get("dependents", [])` and render a `Supports:` line — again, in-network support, not PyPI.
- `reasons/compact.py:44, 131, 146-147` sorts and counts `node.dependents` for display.
- `reasons/derive.py:440, 480-499` uses `has_dependents` to control traversal.
- `reasons/import_agent.py:31-37` and `:316, 481` call `_fixup_dependents` → `_rebuild_dependents()` after import.

Every one of these is graph-internal. None of them touch the network.

### 3. There is **zero** external-dependency code

The search for `deps\.dev|libraries\.io|pypi|PyPI` returned **0 matches across 0 files**. There is no HTTP client, no registry client, no snapshot of PyPI metadata — nothing that could query:

- `https://api.deps.dev/v3alpha/systems/pypi/packages/ftl-reasons`
- `https://libraries.io/api/pypi/ftl-reasons/dependents`

The `reasons/metadata.py:15-21` module only asks `importlib.metadata.version("ftl-reasons")` — a *local* installed-distribution query, which says nothing about who else depends on the package.

### 4. The `ftl-reasons` mentions don't help either

All 23 matches for `ftl-reasons` are of three kinds, none of which touch upstream dependents:

| Category | Examples |
|---|---|
| Install hints | `reasons/cluster.py:6`, `reasons/llm.py:210, 217, 254`, `reasons/mcp_server.py:20` |
| Version / generator string | `reasons/metadata.py:18, 21`, `reasons/cli.py:3256` |
| Test fixtures | `tests/test_roundtrip.py:262-265`, `tests/test_metadata*.py` |

None of these is a dependency lookup.

### So what *would* justify or refute the claim?

To actually justify or refute "no PyPI dependents" for `ftl-reasons`, the codebase would need to add something the repo currently lacks:

1. An HTTP client that fetches `https://api.deps.dev/v3alpha/systems/pypi/packages/ftl-reasons` and inspects the `dependents` / `versionKeys` counts (deps.dev exposes reverse-dependency information via its package graph).
2. Or a `libraries.io` `GET /api/pypi/ftl-reasons` call and reading the `dependents` list.
3. Or a local mirror of the PyPI simple index / BigQuery PyPI dataset queried for `Requires-Dist` entries that resolve to `ftl-reasons`.

Since none of that exists, and the only `dependents` field is the TMS reverse index populated solely from in-network `Justification.antecedents`/`.outlist` (see `reasons/__init__.py:38` and `reasons/network.py:27-46`), the repo cannot support, refute, or even *formulate* the claim. Answering it requires an out-of-band registry query, not the code in this repository.

## Topics to Explore

- [function] `reasons/network.py:_rebuild_dependents` — The canonical, justification-only rebuild; the semantic definition of "dependents" in this codebase.
- [file] `reasons/__init__.py` — Where `Node.dependents` is declared, to confirm it is a `set[str]` of in-network node IDs.
- [file] `tests/test_dependents_integrity.py` — Invariant tests that pin down the TMS semantics (rebuild, verify, mutation paths) — proof that "dependents" here means graph-internal.
- [function] `reasons/network.py:verify_dependents` — Shows the only consistency check the repo performs, and that it is purely justification-derived.
- [general] `pypi-reverse-dependency-sources` — How to actually answer "who depends on ftl-reasons" via deps.dev, libraries.io, or the BigQuery PyPI dataset.

## Beliefs

- `dependents-is-tms-reverse-index` — `Node.dependents` is the in-network TMS reverse index rebuilt from `Justification.antecedents`/`.outlist`, not a list of PyPI packages.
- `no-external-dependency-lookup-exists` — The repository contains zero references to `deps.dev`, `libraries.io`, or any PyPI dependency API.
- `rebuild-dependents-ignores-external-registries` — `_rebuild_dependents()` only reads `self.nodes` and their justifications; it never performs I/O.
- `ftl-reasons-mentions-are-metadata-not-analysis` — Every occurrence of `ftl-reasons` is an install hint, generator/version string, or test fixture — never a dependency lookup subject.
- `verify-dependents-checks-internal-consistency-only` — `verify_dependents()` compares the live index against justification-derived expectations and cannot access PyPI data.
