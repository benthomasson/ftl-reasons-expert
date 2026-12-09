---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Decide once whether `scheme`, `netloc`, trailing slash, and case are normalized for comparison, so every call site (check_stale, import_agent) shares one rule.

## Short answer

No — the code does **not** decide once. There is no shared normalization rule for `scheme`, `netloc`, trailing slash, or case across `check_stale` and `import_agent`.

Instead, the two call sites use different comparison models:

- `reasons/check_stale.py` treats `source` as a filesystem-ish path, resolves it to a `Path`, and compares file content hashes.
- `reasons/import_agent.py` preserves `source` and `source_url` mostly raw and compares them with plain `!=` during sync.

So the current de facto rule is: **`check_stale` does path resolution + hash comparison; `import_agent` does raw string comparison.** They do not share one URL-normalization policy.

## Evidence

### `check_stale` is not URL-aware

In `reasons/check_stale.py`, `resolve_source_path(...)` handles `source` like a repo-relative filesystem path:

- tries `repos[agent] / source`
- tries `db_dir / source`
- splits once on `/`
- falls back to `~/git/<repo_name>/<rel_path>`
- returns `Path.exists()` result

There is no `urlparse`, `urlsplit`, `netloc`, `.lower()`, `.casefold()`, or trailing-slash normalization in this function. It also ignores `source_url` entirely. `check_stale(...)` and `hash_sources(...)` call `resolve_source_path(...)` and then hash the resulting file.

So for `check_stale`, scheme/netloc/case are not normalized as URL concepts. Filesystem path case sensitivity depends on the OS, and trailing slashes are only incidentally handled by `Path` construction, not by a shared URL policy.

### `import_agent` normalizes claim shape, not URLs

In `reasons/import_agent.py`:

- `_normalize_markdown(...)` at line 95 converts markdown beliefs into claim dicts.
- `_normalize_json(...)` at line 131 converts JSON nodes into claim dicts.
- `_normalize_json(...)` copies `source_url` directly: `ndata.get("source_url", "")`.
- `_normalize_markdown(...)` does not even emit a `source_url` field.

Later, `_sync_claims(...)` compares fields raw:

```python
if claim["source"] and node.source != claim["source"]:
    ...
if claim.get("source_url") and node.source_url != claim["source_url"]:
    ...
if claim["source_hash"] and node.source_hash != claim["source_hash"]:
    ...
```

There is no normalization before those comparisons. A trailing slash difference, scheme difference (`http` vs `https`), host-case difference, or netloc difference would be treated as a real change and could mark the node as updated.

### Trailing-slash normalization exists elsewhere, but not here

The observed codebase has one-off trailing-slash handling:

- `reasons/mind_service.py:29`: `return url.rstrip("/"), agent_id, api_key`
- `reasons/hf.py:37`: `repo_id = repo_id.strip().rstrip("/")`

But those are local to those modules. They are not imported or reused by `check_stale` or `import_agent`. The `url_normalization_patterns` observations also show no `urlparse`/`urlsplit` hits in the matched list.

### Tests do not establish a shared normalization rule

`tests/test_check_stale.py` tests filesystem resolution behavior such as repo lookup, `db_dir` precedence, and agent repo resolution. It does not test URL equivalence.

`tests/test_import_agent.py` tests import/sync behavior, but not `source_url` normalization. So the test suite does not currently lock in a rule for scheme/netloc/trailing-slash/case equivalence.

## What is missing

To satisfy “decide once,” the codebase needs a shared helper — for example a `normalize_source_for_comparison(...)` utility — and both call sites would need to use it according to a clear decision:

- Are `source` values always filesystem paths, always URLs, or mixed?
- For URLs: lowercase scheme and host, strip default ports, normalize trailing slash?
- For paths: preserve case, or casefold on case-insensitive filesystems?
- Should `source` and `source_url` share the same rule, or have different rules?

The observed code does not contain that decision or that helper.

## Topics to Explore

- [function] `reasons/check_stale.py:resolve_source_path` — Shows that `check_stale` resolves `source` as a filesystem path, not as a URL.
- [function] `reasons/import_agent.py:_sync_claims` — Contains the raw `source`, `source_url`, and `source_hash` equality checks that would treat URL variations as changes.
- [file] `reasons/mind_service.py` — Line 29 has one-off `url.rstrip("/")` handling that is not shared with import/stale paths.
- [general] `source-url-normalization-policy` — The missing decision for scheme, host/netloc, default port, trailing slash, and path case.
- [file] `tests/test_import_agent.py` — No current tests cover equivalent `source_url` variants; add them once a normalization rule exists.

## Beliefs

- `check-stale-resolves-source-as-filesystem-path` — `resolve_source_path` uses repo directories, `db_dir`, a `/` split, and `Path.exists()` rather than URL parsing.
- `import-agent-sync-compares-source-raw` — `_sync_claims` compares `source` and `source_url` with `!=` and does not normalize scheme, netloc, trailing slash, or case.
- `import-agent-normalizers-do-not-normalize-urls` — `_normalize_markdown` and `_normalize_json` normalize claim structure only and preserve `source_url` as provided.
- `url-normalization-is-not-shared` — The observed `rstrip("/")` handling in `mind_service.py:29` and `hf.py:37` is local and is not used by `check_stale` or `import_agent`.
- `check-stale-ignores-source-url` — `check_stale` only resolves and hashes `node.source`; it does not consult `source_url`.
