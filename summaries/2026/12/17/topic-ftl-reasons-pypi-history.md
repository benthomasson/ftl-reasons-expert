---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Release timeline from the PyPI JSON API, to bound blast radius by "versions predating `import reasons`" rather than by an unanswerable scan

## Release timeline from the PyPI JSON API, to bound blast radius

### What the request is really asking

The feature is a **blast-radius analysis** for the `ftl-reasons` package. Instead of trying to enumerate every downstream consumer and every version to figure out who is exposed to a change, you fetch the release timeline from PyPI's JSON API (`https://pypi.org/pypi/ftl-reasons/json`) and use it to **clamp** the affected version set to releases that predate `import reasons` — i.e., releases where the modern import path did not yet exist. The claim is that this bounded range is answerable and defensible, whereas a full "scan the world" audit is not.

### What the observations actually show

Important caveat first: **none of the feature's primitives are present in the supplied snapshot**. The regex sweeps returned:

- `pypi_api_references.pattern = "PyPI|pypi"` → **0 matches** (total_count = 0)
- `blast_radius_and_predating_phrases.pattern = "blast radius|predat|unanswerable|scan"` → **0 matches**
- `import_reasons_phrase.pattern = "import reasons"` → **0 matches**

So there is no PyPI JSON client, no release-timeline fetch, no "predates `import reasons`" predicate, and no code that already computes a blast radius. The observations are sufficient to describe the **inputs** to such a feature and the **conventions it would have to respect**, but not the implementation itself.

### The concrete pieces the feature would draw on

**1. Package identity — the URL the API would hit.**
`pyproject.toml` (declared name/version block) sets:
- `name = "ftl-reasons"`
- `version = "0.59.0"`

PyPI exposes per-project history at `https://pypi.org/pypi/<name>/json`, whose `releases` mapping is `{version: [file_metadata, …]}` and whose `urls[].upload_time` gives the publish date. So the endpoint would be `https://pypi.org/pypi/ftl-reasons/json`.

**2. Version-history evidence already in the repo.**
`CHANGELOG.md` is the only release timeline currently in the tree. Two entries matter for the "predating `import reasons`" cutoff:

- `0.3.0` — *"Renamed from `rms` to `reasons` (CLI, library, package) … Published to PyPI as `ftl-reasons`"*. This is the release where the `reasons` import namespace and the `ftl-reasons` PyPI name first exist.
- `0.2.0` — *"PyPI packaging with readme and license"* — still under the old name.

So "versions predating `import reasons`" is very likely `≤ 0.2.0`, and "versions with `import reasons`" is `≥ 0.3.0`. The exact predicate can't be confirmed from the snapshot because there is no `import reasons` test fixture, so it would need to be derived from the 0.3.0 rename in `CHANGELOG.md`.

**3. The compatibility shims that make the boundary meaningful.**
`reasons_lib/network.py` and `reasons_lib/metadata.py` are both 3-line shims:

```python
"""Backwards-compatibility shim — use ``from reasons.network`` instead."""
from reasons.network import *  # noqa: F401,F403
```

Those exist so old code that did `import reasons_lib.*` keeps working. That is exactly the kind of surface a blast-radius question cares about: *"which published versions shipped a `reasons_lib` namespace, and were there consumers of it?"* Bounding to releases predating `import reasons` naturally excludes the modern namespace and keeps the audit set small.

**4. Precedent for a version boundary in the codebase.**
`reasons/storage.py:174` contains the migration comment:

> `# Migrate: an index built with another tokenizer (releases up to 0.59.0`

and `tests/test_api.py:353` mirrors it:

> `# recreate the index the way releases up to 0.59.0 defined it`

Those show the project already treats a specific release number (`0.59.0`) as a **behavioral boundary** for migration purposes. A PyPI-API-driven "predates `import reasons`" boundary is the same pattern applied to dependency/impact analysis — it uses published version metadata instead of an in-tree constant.

### How the bounding would work (mechanism)

A faithful implementation would look like this; none of it exists yet in the snippet:

1. **Fetch** `https://pypi.org/pypi/ftl-reasons/json` using the same network layer the rest of the library uses. The shim `reasons_lib/network.py` re-exports `reasons.network`, so an HTTP helper would belong there, not in the shim.
2. **Extract** `info.version` (currently `0.59.0`) and `releases` with each release's `upload_time_iso_8601`.
3. **Identify the cutoff** by finding the earliest release that supports `import reasons` (from `CHANGELOG.md`, the 0.3.0 rename).
4. **Filter** `releases` to `version <= cutoff` for the "predating" set and `version > cutoff` for the "affected" set.
5. **Report** counts/bounds instead of a full scan. The output is a closed interval like `[0.1.0, 0.2.0]` of possibly-exposed releases, with timestamps pulled from PyPI — not a claim about every downstream consumer.

### Why this replaces "an unanswerable scan"

A raw scan ("who in the ecosystem imports `reasons_lib`?") has no closed form: PyPI does not publish reverse-dependency graphs, GitHub search is heuristic, and consumers may vend the package. If instead you pull the **release timeline** from PyPI's JSON API, you can bound the question to releases that shipped *before* `import reasons` existed — a finite, timestamped set the maintainers actually published. That range is what "blast radius" collapses to: not a list of victims, but a **version interval**.

### What's missing from the observations

To actually explain the implementation, the following would need to be in the snapshot:

- A file containing the PyPI fetch (nothing matched `PyPI|pypi`).
- The predicate for "predates `import reasons`" (nothing matched `import reasons`).
- The blast-radius report/CLI surface (nothing matched `blast radius|predat|unanswerable|scan`).
- A test fixture that pins the cutoff version (only `tests/test_api.py:353` exists and it is about the **tokenizer** boundary, not the import boundary).
- A CHANGELOG entry past `0.18.0` explaining the shift from 0.18.0 → 0.59.0, which currently is silent despite `pyproject.toml` claiming `0.59.0`.

## Topics to Explore

- [file] `CHANGELOG.md` — Confirm the 0.3.0 `rms` → `reasons` rename is the correct "predating `import reasons`" cutoff, and check whether any entry between 0.18.0 and 0.59.0 redefines it.
- [file] `reasons/storage.py` — Read around line 174 to see how a hardcoded release boundary ("up to 0.59.0") is already handled in the tokenizer migration, and whether that pattern can be reused.
- [file] `reasons_lib/network.py` — The shim re-exports `reasons.network`; any PyPI HTTP client should live in `reasons.network`, and the shim tells you what the old import path looked like.
- [general] `pypi-json-api-endpoint` — The `https://pypi.org/pypi/ftl-reasons/json` response shape (`releases`, `urls[].upload_time`) is what the timeline would be built from.
- [general] `import-reasons-version-boundary` — What exactly counts as "predating `import reasons`": the 0.3.0 rename, or a later shim-introducing release? This is the single decision the whole bound depends on.

## Beliefs

- `pypi-package-name-is-ftl-reasons` — `pyproject.toml` declares `name = "ftl-reasons"`, so the release-timeline endpoint is `https://pypi.org/pypi/ftl-reasons/json`.
- `reasons-lib-is-a-compat-shim` — `reasons_lib/network.py` and `reasons_lib/metadata.py` are 3-line shims that wildcard-import from `reasons.*`, matching the `# use from reasons.network instead` docstring.
- `changelog-version-lags-pyproject-version` — `CHANGELOG.md` ends at `0.18.0` while `pyproject.toml` declares `0.59.0`, so the published timeline and the in-tree changelog are out of sync.
- `tokenizer-migration-uses-0-59-0-boundary` — `reasons/storage.py:174` and `tests/test_api.py:353` both treat `0.59.0` as the release boundary for a tokenizer-based index migration, showing a precedent for release-version bounds.
- `pypi-json-api-is-not-implemented` — The regex sweep found zero matches for `PyPI|pypi`, `blast radius|predat|unanswerable|scan`, and `import reasons`, so the proposed feature has no implementation in the supplied snapshot.
