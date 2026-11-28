---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Query `ftl-reasons` on PyPI / libraries.io to enumerate downstream packages that require it, which is the only way to find real external importers

# Querying PyPI / libraries.io for `ftl-reasons` downstream packages

## Short answer first

There is **no code in this repository that performs this query**. Both API searches in the observations return zero matches:

- `search_libraries_io` — `pattern: "libraries\.io|librariesio"` → `total_count: 0`
- `search_pypi` — `pattern: "pypi|PyPI"` → `total_count: 0`

So the statement in the prompt ("Query `ftl-reasons` on PyPI / libraries.io to enumerate downstream packages that require it") describes an **external, out-of-band runbook step**, not a capability implemented here. The only thing the repo contributes to that step is the **published package name** in `pyproject.toml:7`:

```toml
name = "ftl-reasons"
```

That string — not the module name `reasons`, not the repo name — is what you feed into PyPI's JSON endpoint or libraries.io's API. Given `pyproject.toml:11` sets `dependencies = []`, `ftl-reasons` has zero runtime deps, so it will never appear in anyone else's forward dependency tree unless they explicitly added it. That is precisely why you have to look up reverse dependents, not grep for it.

## Why the `dependents` symbol in this repo is a different concept

A casual grep makes it look like the repo already has a "downstream dependents" feature — 354 matches for `downstream|dependents|external importers`. It does not. Every one of those matches is the **TMS reverse index inside the belief network**, which has nothing to do with PyPI packages:

- `reasons/__init__.py:38` — `dependents: set[str] = field(default_factory=set)  # reverse index`. This is a field on `Node` in the truth-maintenance system.
- `reasons/network.py:27-42` — `_rebuild_dependents()` says it explicitly: *"Rebuild the dependents reverse index from justifications."* It resets `node.dependents = set()` (line 34) and walks every `justification.antecedents` and `justification.outlist`, adding `node.id` to the antecedent's dependents set. The dependent graph is derived **from `Justification` objects**, not from `pyproject.toml`.
- `reasons/network.py:6-7` — the module docstring ties this to Doyle's TMS retraction cascade: *"when a node goes OUT, dependents are recomputed."*
- `reasons/build_wiki.py:146-149, 211-213` — render those in-network dependents into wiki output.
- `reasons/compact.py:44, 131, 146-147` — sort nodes by `len(node.dependents)` for compaction display.
- `reasons/import_agent.py:31-37, 316, 481` — call `_fixup_dependents(network)` which delegates to `Network._rebuild_dependents()`, i.e. re-derives the TMS reverse index after imports.

Meanwhile the codebase distinguishes this from **forward** dependencies elsewhere: `reasons/import_beliefs.py:193` sorts claims so *"dependencies are added before dependents"* — again, justifications, not package metadata. And `reasons/compact.py:44` / `reasons/derive.py:485` treat `dependents` as the notion used for pruning and depth limits inside a belief graph.

**The naming collision is the trap.** When the runbook says "downstream packages that require `ftl-reasons`", it means **PyPI reverse dependencies**, which do not exist anywhere in this repo. What does exist is a `Node.dependents` field that is computed exclusively from `Justification.antecedents` and `Justification.outlist`. If you `grep dependents` expecting to find PyPI lookups, you'll get 354 false positives.

## What the query actually is

Because the repo has no such tooling, the "query" is done manually (or in a CI job / one-off script) against external APIs:

1. **PyPI JSON API** — `https://pypi.org/pypi/ftl-reasons/json`. PyPI's own metadata gives you forward `requires_dist` and `info.version`, **not** reverse dependents. So PyPI alone cannot enumerate downstream packages; it can only confirm the name resolves and print the current version (`0.58.0` per `pyproject.toml:8`).
2. **libraries.io** — the actual source for the "who requires this" list. Endpoints like `/api/pypi/ftl-reasons/dependents?api_key=…` return the packages whose manifests list `ftl-reasons`. This is the enumeration the prompt is referring to.
3. **Equivalent reverse-dep sources** — deps.dev, the PyPI "Dependents" tab, or the `bigquery-public-data.pypi.distribution_metadata` table. Any of these is what you'd wire into a script if you wanted to automate the runbook step. None of that code exists here.

So why is this "the only way to find real external importers"? Because:

- The source tree in this repo can only be searched for **what it imports**, not **who imports it**. `pyproject.toml:11` says `dependencies = []`, so its own footprint is empty; there is no transitive manifest that leaks the identity of consumers.
- `reasons/metadata.py:13-22` (`_get_generator()`) writes `ftl-reasons/<version>` into every export's `generator` field — that is the only identifying string `ftl-reasons` stamps onto the world. That is not a mechanism for discovering importers, it's just a tracer for **artifacts you already have**. It's a hint that *something* might be discoverable, but it doesn't search.
- GitHub code search / grep will miss anyone installing it as a wheel without vendoring it, and will also match the TMS `dependents` symbols above — i.e. it produces both false negatives and false positives.
- Because `ftl-reasons` publishes console scripts `reasons` and `reasons-mcp` (`pyproject.toml:28-29`), downstream importers can consume it as a library **or** shell out to the CLI. Grepping for `import reasons` won't find CLI-based consumers at all. The reverse-dependency index is the only artifact that captures both.

## What is missing / caveats

- **No evidence `ftl-reasons` is actually published.** `pyproject.toml:7` gives a name, but there is no `twine`/`publish` config, no `.github/workflows`, no `[tool.setuptools.package-data]` visible, and no `classifiers` block. Confirm publication before trusting either endpoint.
- **No caching, no schema, no auth handling** for any PyPI/libraries.io call — because no such call exists. If you want the runbook automated, you'll have to add a new module; `reasons/metadata.py:13-22` is the closest existing example of calling a registry-like API (it uses `importlib.metadata.version`, which reads local install metadata, not the network).
- **`pyproject.toml:11` `dependencies = []`** means there is *no* forward dependency graph to walk. Any transitive search is impossible; you must go straight to libraries.io's reverse index.
- **Package name vs import name mismatch.** PyPI name is `ftl-reasons`; import root is `reasons` (per `pyproject.toml:31`, `packages = ["reasons", "reasons_lib"]`). A downstream manifest will list `ftl-reasons`, but their code will say `import reasons`. Grep filters must be aware of both forms.

## Topics to Explore

- [general] `pypi-reverse-dependents-runbook` — Concrete spec for what to hit (`pypi.org/pypi/ftl-reasons/json` for the identity check, `libraries.io/api/pypi/ftl-reasons/dependents` for the list) and where to commit the output so the "external importers" claim is auditable
- [file] `pyproject.toml` — Sole source of the published name (`ftl-reasons`), version (`0.58.0`), console scripts (`reasons`, `reasons-mcp`), and the empty `dependencies = []` that makes reverse lookup mandatory
- [function] `reasons/network.py:_rebuild_dependents` — The *in-network* `dependents` computation that the grep results collide with; read alongside `verify_dependents` to see the only `dependents` invariant this repo actually maintains
- [file] `reasons/metadata.py` — Closest existing example of registry-source string handling (`_get_generator` at line 13 returns `ftl-reasons/<version>`); useful as the shape for any new tool that authenticates + queries an external registry
- [general] `package-vs-import-name-collision` — How to write any future search tool so it checks both the PyPI distribution name `ftl-reasons` and the import name `reasons` without double-counting the TMS `dependents` symbols

## Beliefs

- `no-pypi-or-libraries-io-client-exists` — The codebase contains zero references to `PyPI`, `pypi`, `libraries.io`, or `librariesio`, so the downstream-enumeration step is entirely external to this repo.
- `dependents-field-is-tms-reverse-index` — `Node.dependents` (declared at `reasons/__init__.py:38`) is populated exclusively from `Justification.antecedents` and `Justification.outlist` in `reasons/network.py:_rebuild_dependents`, and represents belief-graph reverse edges, not Python package reverse dependencies.
- `ftl-reasons-has-no-forward-deps` — `pyproject.toml:11` sets `dependencies = []`, so `ftl-reasons` cannot appear in another package's transitive dependency tree via its own manifest; only an explicit direct dependency will surface it.
- `ftl-reasons-name-differs-from-import-name` — The PyPI distribution name is `ftl-reasons` (`pyproject.toml:7`) while the import root is `reasons` (`pyproject.toml:31`), so any reverse-dependent search must key on the former but downstream code will reference the latter.
- `generator-string-is-only-identifying-tracer` — `_get_generator()` in `reasons/metadata.py:13-22` is the only mechanism by which an artifact produced by this code identifies itself as `ftl-reasons`; it tags outputs but does not discover importers.
