---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: The authoritative reverse-dependency lookup for `ftl-reasons`; without this data you cannot claim "no PyPI dependents."

# The Authoritative Reverse-Dependency Lookup for `ftl-reasons`

## What the observations actually show

The premise behind this claim is a **reverse-dependency lookup**: a query of the kind *"who lists `ftl-reasons` as a dependency?"* against an authoritative index (PyPI JSON, libraries.io, deps.dev, GitHub's dependents graph, Sourcegraph, a pip index mirror, etc.). The observations gathered here **do not contain any such lookup**. They contain three separate searches that only accidentally intersect with the phrase "dependents," and none of them touch PyPI.

### 1. Search for the package name (`find_ftl_reasons_mentions`)

There are 146 matches for `ftl-reasons`, and every one of them is in `.git/` metadata:

- `.git/config:7` — the repo's own remote: `url = git@github.com:benthomasson/ftl-reasons.git`
- `.git/FETCH_HEAD`, `.git/packed-refs`, `.git/logs/**` — branch names from the same repository

Not a single match references an external `requirements.txt`, `pyproject.toml`, `setup.py`, or lockfile that names `ftl-reasons` as a dependency. This search confirms only **self-reference**, which is exactly what you'd expect from any package and tells you nothing about downstream consumers.

### 2. Search for the claim itself (`find_pypi_dependents_claim`)

```
pattern: "no PyPI dependents|PyPI dependents|reverse[- ]dependency|reverse dependents"
total_count: 0
```

There is **no claim in the repository** that `ftl-reasons` has no PyPI dependents. If that claim exists, it originates outside the code (a chat message, an issue, a PR description) and is unsupported by anything in this codebase.

### 3. Search for "dependents" (`find_dependents_mentions`)

381 matches, but they are a **lexical false positive**. They refer to the belief-network concept of a "dependent node" — the inverse edge of a justification — not to a PyPI relationship. Concretely:

- `reasons/__init__.py:38` — `dependents: set[str] = field(default_factory=set)  # reverse index` — this is the reverse-justification index on the `Node` dataclass, i.e., *nodes whose justifications cite this node*.
- `.claude/skills/reasons/SKILL.md:146` — `--has-dependents` filter selects "load-bearing" belief nodes.
- `README.md:11`, `README.md:116`, `README.md:171` — describe the retraction cascade: when a node goes OUT, its *justification* dependents go OUT.
- `reasons/build_wiki.py:146` — `node_detail.get("dependents", [])` reads the same node field.
- `.git/packed-refs:41` — an unrelated branch name about a *denormalized dependents index* inside the belief network.

None of these mentions has anything to do with a Python packaging index.

### 4. The manifest itself (`read_pyproject`)

`pyproject.toml` is the only file in the observations that carries real packaging identity, and it establishes what a reverse lookup would need to key on:

- Line 6: `name = "ftl-reasons"`
- Line 7: `version = "0.58.0"`
- Line 10: `dependencies = []` — **`ftl-reasons` itself has no runtime dependencies**
- Lines 12–22: optional extras (`test`, `pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`)

Line 10 tells you what `ftl-reasons` *requires*. It says nothing about what requires `ftl-reasons`. A reverse-dependency lookup goes the other direction and is not attempted anywhere in the corpus.

### 5. Forge artifacts (`read_forge_report`, `read_forge_proposed_entries`)

`.forge/report.json` is a `diary-update` pipeline run that proposed 260 beliefs from 17 code entries; `.forge/proposed-entries.json` lists those 17 entries by hash (including `scan-ftl-reasons.md`). Neither file contains a snapshot of PyPI dependents; neither invokes a network dependency API. So no cached, authoritative result was captured on disk either.

## Why the claim is unsupported

To assert **"no PyPI dependents"** you need one of:

1. A successful query of a reverse-dependency index (`https://pypi.org/pypi/ftl-reasons/json` will not tell you this — PyPI's JSON API does not expose reverse dependencies; the realistic sources are `libraries.io/api/.../dependencies`, `api.deps.dev/v3alpha/systems/pypi/packages/ftl-reasons`, or `https://github.com/benthomasson/ftl-reasons/network/dependents`).
2. A recorded result of that query with a timestamp and HTTP status.
3. A local mirror/scan that enumerates every package on PyPI and greps for the name (e.g., a `pip` index snapshot, or `bandersnatch` corpus scan).

**None of these is present in the observations.** The term "dependents" in this repo is exclusively an **internal, epistemic** relationship inside the belief network (justification edges), not a **package-graph** relationship. Conflating the two is the error that makes "no PyPI dependents" look supported when it is not.

If this data is genuinely missing, the fix is to add one of the queries above to a CI step and commit the JSON result next to `pyproject.toml` — for example a `dependents.json` produced by `deps.dev` — so the claim becomes falsifiable and re-runnable.

## Topics to Explore

- [file] `pyproject.toml` — Declares the package identity (`name`, `version`) and, critically, `dependencies = []` on line 10; this is the only packaging source of truth in the repo and the key a reverse lookup would need.
- [function] `reasons/__init__.py:Node` — The `dependents: set[str]` field on line 38 is the *epistemic* reverse index (justification dependents), the source of the 381 lexical false positives; understanding it is how you disambiguate "dependents" in this repo.
- [file] `.forge/report.json` — The diary-update pipeline that produced the corpus; confirms that no external network dependency query is run by any Forge step.
- [general] `deps-dev-reverse-dependency-query` — The missing authoritative lookup: `api.deps.dev/v3alpha/systems/pypi/packages/ftl-reasons` (or libraries.io equivalent) is what would actually justify or refute "no PyPI dependents."
- [general] `git-metadata-self-reference` — All 146 `ftl-reasons` string matches live under `.git/`; a pattern you should expect whenever a search hits only VCS metadata and no manifest or lockfile.

## Beliefs

- `ftl-reasons-has-no-runtime-dependencies` — `pyproject.toml` line 10 declares `dependencies = []`, so `ftl-reasons` consumes no PyPI packages directly; this is the opposite direction of a reverse-dependency lookup.
- `dependents-field-is-epistemic-reverse-index` — `reasons/__init__.py:38` defines `dependents: set[str]` as a reverse-justification index on the `Node` dataclass, not a PyPI dependent list.
- `no-pypi-dependents-claim-in-repo` — A regex search for `no PyPI dependents|PyPI dependents|reverse[- ]dependency|reverse dependents` across the repository returns 0 matches.
- `ftl-reasons-mentions-confined-to-git-metadata` — All 146 matches of the string `ftl-reasons` occur under `.git/` and reference only the project's own remote URL and branch names.
- `package-name-and-version-declared-in-pyproject` — `pyproject.toml` lines 6–7 set `name = "ftl-reasons"` and `version = "0.58.0"`; these are the identifiers a reverse-dependency API would need to query.
