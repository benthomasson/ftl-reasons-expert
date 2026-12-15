---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Fetch deps.dev dependents for `ftl-reasons` to build the candidate package set.

# Fetch deps.dev dependents for `ftl-reasons`

## Short answer

**The code for this feature is not present in the observations.** The search results show no code that talks to deps.dev, no HTTP client used to fetch dependents from a package registry, and no concept of a "candidate package set" in the sense of downstream consumers of `ftl-reasons` on PyPI.

What the observations *do* contain is a large set of matches for three superficially similar-looking words — `dependents`, `candidate`, and `ftl-reasons` — but every one of them belongs to a **different** subsystem:

| Word | What it actually refers to in this codebase |
|---|---|
| `dependents` | The TMS reverse index (dependency network internals) |
| `candidate` | Candidate nodes/premises inside the reasoning graph, not packages |
| `ftl-reasons` | The package name itself (in error messages, metadata generator strings, tests) |

Here's the breakdown.

## 1. `deps.dev` — zero references

The `find_deps_dev_usage` search for `deps\.dev` returned **0 matches** across the codebase. There is no client, no API URL, no response parser, and no import that would suggest the codebase talks to `deps.dev` at all.

## 2. `dependents` — a TMS concept, not a package-ecosystem concept

All 369 matches for `dependents` refer to the **Truth Maintenance System (TMS)** reverse index, defined in `reasons/network.py`:

- `reasons/network.py:27-42` — `Network._rebuild_dependents()` walks every `Justification` of every node and, for each `antecedent` / `outlist` entry, adds the current node's ID to the antecedent's `.dependents` set. This is the single canonical writer of the reverse index.
- `reasons/network.py:44-71` — `Network.verify_dependents()` recomputes what the index *should* contain from `justifications` and returns a list of discrepancies (`extra dependents`, `missing dependents`). This is a consistency check, not an external API.
- `reasons/__init__.py:38` — the `Node.dependents: set[str]` field is documented in-place as `# reverse index`.
- `reasons/compact.py:44, 131, 146-147` — `dependents` is used only to sort and annotate nodes for display.
- `reasons/import_agent.py:31-37, 84, 316, 481` — `_fixup_dependents(network)` just calls `network._rebuild_dependents()` after importing claims/agents. There is no network I/O here.

In short: "dependents" in this codebase always means *"which internal belief nodes reference this node in a justification"*. It has nothing to do with packages that `import ftl-reasons`.

## 3. `candidate` — candidate *beliefs*, not candidate *packages*

All 184 `candidate` matches are local variables in one of three places:

- `reasons/network.py:361-378` — `find_culprits` builds a list of candidate *premises* to retract, sorted by `entrenchment`.
- `reasons/network.py:423-425` — `add_nogood` picks the retraction victim by "fewest dependents".
- `reasons/repair.py:181-200, 322-332` — `find_matching_premises` builds a list of candidate *premise nodes* to match against a smuggled claim via an LLM.
- `reasons/mcp_server.py:36-38` — a filesystem `candidate` path for `reasons.db` (first hit wins).

There is no `candidate_package_set`, no `candidate_packages`, and no collection of package names anywhere in the observed data.

## 4. `ftl-reasons` — only the package name itself

The 23 `ftl-reasons` matches are all about the distribution name:

- `reasons/metadata.py:15-21` — `generator()` returns `"ftl-reasons/<version>"`.
- `reasons/cluster.py:6, 30`, `reasons/llm.py:210, 217, 254`, `reasons/mcp_server.py:20` — pip install hints in error messages.
- `reasons/cli.py:3395` — `--version` string.
- Various tests asserting the generator prefix or install hints.

None of these read the package index or query an external service.

## 5. What is missing

To actually implement *"Fetch deps.dev dependents for `ftl-reasons` to build the candidate package set"*, the codebase would need — and the observations contain **none** of the following:

1. **An HTTP client call** (e.g. `requests`, `httpx`, `aiohttp`) around something like `https://api.deps.dev/v3alpha/systems/pypi/packages/ftl-reasons`.
2. **A parser** for the deps.dev response shape (its `dependents` array of `{system, name}` entries).
3. **A builder** that turns those entries into a `candidate_package_set` — the set of downstream packages whose test suites would exercise `ftl-reasons`.
4. **A caller / entry point** — no CLI subcommand, no MCP tool, no script wiring this fetch into the rest of the pipeline.

If this feature exists, it lives outside the slice of the repo that was searched. If it doesn't exist yet, this section describes the gap you'd need to fill.

## Proposed shape (for when you find or write it)

The natural integration point, based on observed conventions, would be a sibling of `reasons/repair.py` or a new `reasons/depsdev.py` module that:

- Reuses the `"ftl-reasons"` name from `reasons/metadata.py:18` (rather than hard-coding it).
- Uses the same install-hint pattern as `reasons/cluster.py:30` / `reasons/llm.py:210` for any "you need `pip install 'ftl-reasons[cluster]'`" style errors.
- Returns a `set[str]` of package names, matching the `set` idioms used for `dependents` in `reasons/__init__.py:38`.

But this is speculative — none of it is present today.

## Topics to Explore

- [file] `reasons/import_agent.py` — Shows how the codebase already ingests external material into a network; the deps.dev fetch would likely follow a similar "fetch → parse → `network._rebuild_dependents()`" pattern.
- [function] `reasons/network.py:_rebuild_dependents` — The canonical "dependents" implementation; useful contrast to show the reader that `dependents` in this repo means TMS antecedents, not package consumers.
- [function] `reasons/metadata.py:generator` — The single source of truth for the literal string `"ftl-reasons"` plus version; any deps.dev URL builder should pull the name from here.
- [general] `depsdev-integration` — Search the wider repo (outside this observation slice) for `deps.dev`, `api.deps.dev`, or PyPI-dependent-set logic to confirm whether the feature exists or must be written.
- [file] `reasons/repair.py` — The clearest example of "candidate set" semantics in the codebase (candidate *premises*); useful to disambiguate the term "candidate package set" the reader is asking about.

## Beliefs

- `deps-dev-not-referenced-in-observed-files` — A case-sensitive search for `deps.dev` across the observed files returns 0 matches; no HTTP client, URL, or response parser for deps.dev is present.
- `dependents-is-a-tms-reverse-index` — In `reasons/network.py:27-42`, `Node.dependents` is populated exclusively from `Justification.antecedents` and `Justification.outlist`; it has no relationship to PyPI packages.
- `rebuild-dependents-is-canonical` — `Network._rebuild_dependents()` is documented at `reasons/network.py:27-33` as "the single canonical implementation" that all other rebuild call sites delegate to (e.g. `reasons/import_agent.py:37, 84`).
- `ftl-reasons-name-has-single-source-of-truth` — The literal string `"ftl-reasons"` used for the package identity is produced by `reasons/metadata.py:18-21` (`generator()`), and every other occurrence observed is either an error-message install hint or a test assertion.
- `candidate-set-means-belief-candidates` — Every `candidate` identifier in `reasons/network.py:361-378`, `reasons/network.py:423-425`, and `reasons/repair.py:181-332` refers to candidate belief nodes/premises, not candidate packages.
- `verify-dependents-checks-index-consistency` — `Network.verify_dependents()` at `reasons/network.py:44-71` returns a list of `"<id>: extra dependents …"` / `"missing dependents …"` strings by recomputing the expected reverse index from justifications; an empty list means the live index is consistent.
