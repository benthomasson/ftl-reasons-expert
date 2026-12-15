---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Whether PyPI's `/pypi/<name>/json` even exposes reverse-dependency data, which determines whether libraries.io is required at all.

## Summary

Based on the observations, **the codebase neither calls PyPI's `/pypi/<name>/json` endpoint nor references libraries.io**. Both pattern searches returned zero matches:

- `libraries.io|librariesio|LibrariesIO|libraries_io` → **0 matches**
- `pypi.org/pypi|/pypi/.*json|pypi_json|pypi.*json` → **0 matches**

So, from the code itself, we cannot confirm what PyPI's JSON API exposes, and we cannot say libraries.io is required — because **no external package registry integration exists in the observed code at all**.

## Why the “reverse dependency” matches are misleading

The 479 matches for `reverse[-_ ]?depend|reverse_deps|dependents|dependent` are **not** about PyPI packages. They all belong to the project's internal truth-maintenance system (TMS):

- `reasons/__init__.py:38` defines `dependents: set[str] = field(default_factory=set)  # reverse index` on the `Node` dataclass.
- `reasons/network.py:27-39` implements `_rebuild_dependents()`, which clears every node's `dependents` set and repopulates it from `Justification.antecedents` and `Justification.outlist`:
  ```python
  for j in node.justifications:
      for ant_id in j.antecedents:
          if ant_id in self.nodes:
              self.nodes[ant_id].dependents.add(node.id)
      for out_id in j.outlist:
          if out_id in self.nodes:
              self.nodes[out_id].dependents.add(node.id)
  ```
- `reasons/compact.py:44` and `:131` sort nodes by `len(n.dependents)` for display.
- `tests/test_dangling_dependents.py` and `tests/test_dependents_integrity.py` validate that this internal reverse index stays consistent across mutations (`add_node`, `retract`, `assert_node`, `supersede`, `challenge`, etc.).

In other words, **“dependents” here means “beliefs that depend on this belief”**, not “packages that depend on this PyPI package.”

## The dependency metadata matches are also internal

The 51 matches for `requires_dist|requires-dist|dependencies|dependency` do not include any PyPI metadata field parsing. They refer to:

- Justification antecedents and topological sorting (`reasons/import_agent.py:192`, `reasons/import_beliefs.py:193-209`)
- Dependency-directed backtracking (`reasons/network.py:381`, `add_nogood`)
- Internal graph traversal (`reasons/api.py:3250`, `reasons/api.py:3350`)

No code reads or writes `requires_dist`, `requires_python`, or any package registry payload.

## What's missing

To answer whether **PyPI's `/pypi/<name>/json` exposes reverse-dependency data**, the observations are insufficient. We would need one of:

- An HTTP client call to PyPI in the codebase (none found)
- API response fixtures or tests hitting PyPI (none found)
- Documentation or comments describing the PyPI JSON schema (none found)
- A live probe or external API docs

The observed code only tells us that **this codebase does not consume either source**, so libraries.io is not “required” by any existing code path — but it also means no reverse-dependency data is currently being fetched from anywhere.

## Topics to Explore

- [function] `reasons/network.py:_rebuild_dependents` — Canonical implementation of the internal reverse index; confirms dependents are derived from justifications, not package registries.
- [file] `reasons/network.py` — Contains `verify_dependents`, propagation, and retraction logic that define what “dependents” means in this codebase.
- [file] `reasons/compact.py` — Shows how `len(node.dependents)` is used for ranking/display; reinforces that dependents are an internal belief-graph concept.
- [general] `pypi-json-api-schema` — Requires external API docs or a live `curl https://pypi.org/pypi/<name>/json` probe to determine whether reverse dependencies are exposed.
- [general] `external-registry-integrations` — Search for HTTP clients, `requests`/`httpx` usage, or config to confirm no package-registry client exists anywhere in the repo.

## Beliefs

- `no-libraries-io-references` — The codebase contains zero matches for libraries.io, LibrariesIO, or libraries_io.
- `no-pypi-json-api-references` — The codebase contains zero matches for pypi.org/pypi, `/pypi/<name>/json`, or pypi_json.
- `dependents-field-is-internal-reverse-index` — `Node.dependents` in `reasons/__init__.py:38` is an internal reverse index over justifications, not package reverse dependencies.
- `rebuild-dependents-uses-justifications` — `Network._rebuild_dependents` (`reasons/network.py:27`) populates `dependents` from `Justification.antecedents` and `Justification.outlist`, not from any package registry.
- `dependency-matches-are-belief-network-concepts` — All 51 matches for `requires_dist|dependencies|dependency` refer to internal belief-graph concepts; no PyPI package metadata field is parsed.
