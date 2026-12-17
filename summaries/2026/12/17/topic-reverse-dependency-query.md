---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Query deps.dev's dependents endpoint and Libraries.io's dependent-packages API for `ftl-reasons` to see what they return today.

## Summary

The observations do **not** contain any code that queries deps.dev or Libraries.io, and they do not contain any information about what those services would return for `ftl-reasons` today. The word "dependents" appears 479 times in the codebase, but every occurrence refers to an **in-process reverse index in the logical argumentation network** — not to package-registry dependents.

To directly answer the question "what do they return today," the observations are insufficient. Below is what the observations *do* establish, and what would be needed to answer the question.

---

## What the observations actually show

### 1. No integration with deps.dev or Libraries.io exists
- The regex `deps\.dev` produced **0 matches** across the repo.
- The regex `libraries\.io|librariesio|libraries_io` produced **0 matches** across the repo.

So there is no client code, no test fixture, no config, and no fixture data for either API. Whatever these services return for `ftl-reasons` today is **outside the codebase** and must be discovered by actually calling their HTTP endpoints.

### 2. `ftl-reasons` appears only as a repo identifier
The 149 matches for `ftl-reasons` all live under `.git/` — e.g. `.git/config:7` (`url = git@github.com:benthomasson/ftl-reasons.git`) and `.git/FETCH_HEAD`. Nothing in the observed tree treats `ftl-reasons` as a *published package name*. There is no `pyproject.toml`, `setup.py`, `package.json`, or other manifest in the observations to confirm what ecosystem (PyPI? npm?) — or whether it is published at all. This matters because:

- **deps.dev** only indexes public package registries (PyPI, npm, cargo, maven, go, nuget). If `ftl-reasons` is not published, its dependents endpoint will 404 or return an empty list.
- **Libraries.io** indexes *public repositories and their dependency manifests*. A private GitHub repo (as suggested by the `git@github.com:...` SSH remote in `.git/config:7`) would not be indexed.

### 3. In this codebase, "dependents" means a logical reverse index, not a registry
The relevant definitions:

- `reasons/__init__.py:38` — `dependents: set[str] = field(default_factory=set)  # reverse index`
  Each `Node` carries a set of **other node IDs** that refer to it.
- `reasons/network.py:27–39` — `_rebuild_dependents()` clears every node's `dependents` set and repopulates it from each justification's `antecedents` and `outlist` (line 39: `self.nodes[ant_id].dependents.add(node.id)`).
- `reasons/network.py` also defines `verify_dependents()` (read-only consistency check).
- Consumers of this index: `reasons/compact.py:44` sorts by `len(n.dependents)` to show most-depended-on nodes first; `reasons/mcp_server.py:76,147` uses it for detail views and cascade retraction.
- Tests: `tests/test_dependents_integrity.py` and `tests/test_dangling_dependents.py` exercise this local index (e.g. `test_does_not_modify_state`, `test_dangling_not_in_changed_list`).

This concept is orthogonal to "package dependents" — it is "which beliefs justify / defeat which other beliefs."

---

## What's missing to answer the question

To actually report what deps.dev and Libraries.io return for `ftl-reasons` today, we would need:

1. **The published package identity** — ecosystem + name + version (e.g. `pypi/ftl-reasons@0.4.2`). Not present in the observations; only a git SSH URL appears.
2. **A live HTTP call** — e.g. `GET https://api.deps.dev/v3alpha/systems/{system}/packages/{name}/versions/{version}:dependents` (deps.dev), or `GET https://libraries.io/api/{platform}/{name}/dependents?api_key=...` (Libraries.io; requires an API key). Neither endpoint is exercised anywhere in the observed code.
3. **Publication status confirmation** — whether the package is public on the target registry, which determines whether the API returns `200` with `dependents: []` or `404`.

Known target behavior (external knowledge, not from these observations) that the code could be augmented to hit:
- **deps.dev dependents** returns `{ "dependents": [ { "package": {...}, "version": "...", ... } ... ] }` — an array, possibly empty.
- **Libraries.io `/dependents`** returns an array of `{ platform, name, repository_url, ... }` per dependent project. Requires an API key (`?api_key=`).

If `ftl-reasons` is unpublished or private, the practical answer is that **both APIs likely return an empty dependents list (or a 404)** today — but that is a prediction, not something the observations prove.

---

## Topics to Explore

- [file] `reasons/network.py` — Source of truth for `_rebuild_dependents()` and `verify_dependents()`; shows how the local reverse index is derived from justifications.
- [function] `reasons/network.py:_rebuild_dependents` — Canonical rebuild logic; consolidates antecedents + outlists into the `dependents` set.
- [file] `tests/test_dangling_dependents.py` — Documents the current error semantics: dangling dependents produce `warn` log entries rather than `KeyError`.
- [general] `ftl-reasons-publication-status` — Confirm whether `benthomasson/ftl-reasons` is published to PyPI/npm and under what name; this determines whether deps.dev/Libraries.io will even index it.
- [general] `depsdev-and-librariesio-response-shape` — Capture a real example response from both APIs (with auth) so a future integration can be tested against a fixture.

## Beliefs

- `dependents-is-a-reverse-index-of-node-ids` — `Node.dependents` is a `set[str]` of node IDs that reference the node via a justification's antecedents or outlist (`reasons/__init__.py:38`).
- `rebuild-dependents-recomputes-from-justifications` — `_rebuild_dependents()` clears all sets and repopulates them by iterating justifications (`reasons/network.py:27–39`).
- `verify-dependents-is-read-only` — `verify_dependents()` returns a list of error strings without mutating state, as asserted by `test_does_not_modify_state` in `tests/test_dependents_integrity.py`.
- `dangling-dependents-produce-warning-logs` — Propagation emits a `warn` log entry (with `target` = the ghost ID) instead of raising `KeyError`, per `tests/test_dangling_dependents.py`.
- `no-external-registry-integration` — Neither `deps.dev` nor `libraries.io` is referenced anywhere in the observed codebase (0 regex matches for both).
