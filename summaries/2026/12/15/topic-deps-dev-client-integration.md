---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Define how `deps.dev` API access should be represented and configured.

# Representing and Configuring `deps.dev` API Access

## Current State: Not Implemented

The observations are unambiguous — **there is no `deps.dev` integration in the codebase today.** All four probe queries returned zero matches:

| Search | Pattern | Matches |
|---|---|---|
| Code references | `deps\.dev` | 0 |
| Env/config | `DEPS_DEV\|deps_dev\|depsdev` | 0 |
| Docs | `deps\.dev` | 0 |
| Tests | `deps\.dev\|DEPS_DEV\|deps_dev\|depsdev` | 0 |

So there is no `deps.dev` client module, no environment variable, no config key, and no test fixture to reference. The question is therefore a **design proposal**, not a description of existing behavior. Below is how it *should* be represented and configured, anchored to the conventions this codebase already uses.

## Anchoring to Existing Patterns

The repo has three concrete conventions that a `deps.dev` integration should mirror:

### 1. Provenance lives on `Node` (not in a side table)

`reasons/network.py`, `add_node()` signature (lines ~87–99) already accepts:

```python
source: str = "",
source_url: str = "",
source_hash: str = "",
date: str = "",
metadata: dict | None = None,
```

This is the natural home for the result of a `deps.dev` lookup. A node asserting "package `foo@1.2.3` depends on `bar@4.5.6`" or "package `foo@1.2.3` is deprecated" would set:

- `source = "deps.dev"`
- `source_url = "https://api.deps.dev/v3/systems/npm/packages/foo/versions/1.2.3"`
- `source_hash` = hash of the raw API payload (fits the Merkle-after-insert behavior around `compute_content_hash` in `add_node`)
- `metadata["deps_dev"] = {"system": "npm", "version": "1.2.3", "fetched_at": "..."}`

`access_tags` inheritance (`_inherit_access_tags`, around line 190) already flows forward from antecedents — so a premise tagged `access_tags: ["public"]` for a `deps.dev` lookup will propagate to derived nodes automatically. That's a strong signal the codebase *intends* external-source premises to carry provenance in `metadata`, and `deps.dev` should follow that contract rather than inventing a parallel store.

### 2. Generator/build info belongs in `build_meta`

`reasons/metadata.py`, `build_meta()` (lines 36–51) returns a dict with `generator` built from `_get_generator()` (lines 14–19, `ftl-reasons/<version>`). If `deps.dev` access becomes part of a run, the same meta dict should record which `deps.dev` **API base URL** and **API version** were used, e.g. add a field:

```python
"external_sources": {
    "deps_dev": {"base_url": "...", "api_version": "v3", "enabled": True}
}
```

This keeps the "single source of truth for field names" contract that `metadata.py` advertises in its module docstring.

### 3. Optional dependency, not a hard requirement

`pyproject.toml` uses optional-dependency extras heavily (`pg`, `mcp`, `llm`, etc., lines 10–21). `deps.dev` reads should be added the same way:

```toml
[project.optional-dependencies]
deps-dev = ["httpx>=0.27"]   # or urllib in stdlib = zero deps
```

or, since `deps.dev` is a **public, unauthenticated REST API**, simply use `urllib.request` from the stdlib and add **zero** new dependencies — matching the current line `dependencies = []` (line 9).

## Recommended Representation

Concretely, a new module `reasons/deps_dev.py` (not present today) should expose:

| Concern | Recommendation | Rationale |
|---|---|---|
| **Client** | `class DepsDevClient` with `get_package(system, name)`, `get_version(system, name, version)`, `get_dependencies(...)` | Mirrors one class → one external service, like `Network` in `network.py` |
| **Base URL** | Default `"https://api.deps.dev/v3"`, overridable | `deps.dev` version is in the path — pin it so schema changes are explicit |
| **Auth** | None — public API | Do **not** add `DEPS_DEV_TOKEN` config; there is nothing to authenticate |
| **Config surface** | Env vars: `DEPS_DEV_BASE_URL`, `DEPS_DEV_TIMEOUT`, `DEPS_DEV_ENABLED` | Short prefix, matches the `pg`/`llm` naming convention |
| **Env loader** | Function like `_deps_dev_config()` returning a frozen dataclass | No such loader exists yet — this is a genuine gap to fill |
| **Caching** | Optional on-disk cache keyed by `source_hash` | `Node.source_hash` already exists to store a per-fetch digest; reuse it |
| **Error semantics** | Raise `DepsDevError` on HTTP/parse failure; never return a fake `IN` node | Preserves the TMS invariant that truth values are computed, not guessed |

## What's Missing (and worth explicitly calling out)

Because zero references exist, the proposal above is **unverifiable against the repo**. Specific things a reviewer should demand before this is merged:

1. **No config precedent** — the repo has no `os.environ` reads visible in the inspected files. There is no `Settings` object or `config.py` to extend, so the env-var naming debt is real.
2. **No HTTP client precedent** — `dependencies = []` (pyproject.toml line 9) means the project currently ships zero runtime deps. Adding `httpx` is a policy decision, not a mechanical one.
3. **No fixture format** — `find_deps_dev_tests` returned zero matches, so any new client needs a `tests/fixtures/deps_dev_*.json` corpus and a mock-transport wrapper; otherwise the JSON-schema coupling won't be testable.
4. **No rate-limit handling** — `deps.dev` has per-IP practical limits; the design must specify a token bucket or at least a retry-after honoring policy.

## Topics to Explore

- [file] `reasons/network.py` — Shows how `source`, `source_url`, `source_hash`, and `metadata` are threaded through `add_node` (lines ~87–99) and inherited via `_inherit_access_tags` (line ~190) — the provenance contract any `deps_dev` client must satisfy
- [file] `reasons/metadata.py` — Defines `build_meta` (lines 36–51) and `_get_generator` (lines 14–19); the natural place to record the `deps.dev` base URL and API version in every export
- [file] `pyproject.toml` — `[project.optional-dependencies]` (lines 10–21) is where a hypothetical `deps-dev` extra would be declared; confirms the project currently has zero runtime deps
- [general] `deps-dev-client-design` — No `reasons/deps_dev.py` exists; the design of `DepsDevClient`, `DepsDevError`, and `_deps_dev_config()` is a greenfield decision that should follow the `Network` class shape
- [general] `configuration-strategy` — There is no existing env-var loader in the inspected files; the choice of `DEPS_DEV_*` prefix, typed config object, and default values is unconstrained by precedent and needs an ADR

## Beliefs

- `deps-dev-is-not-integrated` — Zero references to `deps.dev`, `DEPS_DEV`, `deps_dev`, or `depsdev` exist in code, docs, config, or tests today.
- `node-has-source-provenance-fields` — `Network.add_node` accepts `source`, `source_url`, `source_hash`, and `metadata` parameters suitable for recording a `deps.dev` lookup.
- `access-tags-inherit-from-antecedents` — `Network._inherit_access_tags` merges `access_tags` from every antecedent's `metadata` into the dependent node, so a `deps.dev`-sourced premise will tag its descendants automatically.
- `build-meta-contains-generator` — `reasons/metadata.py:build_meta` always returns a `generator` key derived from `ftl-reasons/<version>`, which is the extension point for recording external-source provenance.
- `project-has-zero-runtime-dependencies` — `pyproject.toml` line 9 declares `dependencies = []`; any `deps.dev` HTTP client must either use stdlib `urllib` or be gated behind a new optional extra.
