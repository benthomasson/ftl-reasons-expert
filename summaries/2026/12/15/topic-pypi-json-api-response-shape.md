---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: The `info` / `releases` / `urls` keys and how deleted-release empty-list entries affect existence checks

# The `info` / `releases` / `urls` Keys and Deleted-Release Existence Checks

## Short answer

**The observations do not contain any evidence of `info`, `releases`, or `urls` keys in this codebase's metadata, and they contain no code path that handles "deleted-release empty-list entries" affecting existence checks.** The premise of the question appears to be imported from a different problem domain (e.g. a PyPI/GitHub-release-style metadata blob) and is not reflected in this repo, which is `ftl-reasons/` (`reasons` package).

I'll walk through exactly what the observations *do* show, why the pattern-search evidence is misleading, and what a colleague would need to look at to answer the original question.

## What the pattern search actually found

### 1. No direct `info` / `releases` / `urls` key usages

The first probe is decisive:

```
find_release_url_info_keys:
  pattern: "\"releases\"|'releases'|\"urls\"|'urls'|\"info\"|'info'"
  matches: []
  total_count: 0
```

Zero quoting-of-key hits. There is no `metadata["releases"]`, no `metadata.get("urls")`, no `"info" in metadata` anywhere that the grep could see. Any explanation of how those keys behave would be speculation.

### 2. `releases` appears only in a comment about tokenizer migration

`find_release_key_usages` for the symbol `releases` returns two hits:

- `reasons/storage.py:174` — *"Migrate: an index built with another tokenizer (releases up to 0.59.0 ...)"*
- `tests/test_api.py:353` — *"recreate the index the way releases up to 0.59.0 defined it"*

Both are prose describing old **package releases** of this project. They are not a data key and have nothing to do with deleted releases.

### 3. `urls` matches are all `pin_urls`, a boolean flag

`find_urls_key_usages` returns eight hits, every one of which is the parameter/flag `pin_urls`:

- `reasons/api.py:2953` — `pin_urls: bool = False`
- `reasons/check_stale.py:595` — `pin_urls: bool = False`
- `reasons/check_stale.py:634` — `if pin_urls and node.source_url:`
- `reasons/cli.py:3902` — `--pin-urls` argument
- `tests/test_pin_sources.py:177` — `test_pin_urls_rewrites_source_url`

Again, no `metadata["urls"]`.

### 4. `source_deleted` is *source files*, not releases

`find_deleted_release_empty_list_handling` is the source of the confusion. It matched twenty-six rows, but almost all of them are `source_deleted` — a reason emitted when a **node's `source` file is missing from disk**:

- `reasons/check_stale.py:245` — `"reason": "source_deleted",`
- `reasons/cli.py:1162` — `if item.get("reason") == "source_deleted":`
- `tests/test_check_stale_issue25.py:21` — *"Core behavior: missing source files produce source_deleted results."*
- `tests/test_check_stale_issue25.py:80` — `net.add_node("deleted", "Deleted belief", source="r/gone.md", ...)`

`source_deleted` is a *node-level* stale-check outcome, not a "release entry was emptied in a metadata blob" scenario. Nothing in those files does something like `releases[version] = []` or `del releases[version]`.

### 5. Existence checks found are unrelated to releases

`find_existence_checks` returns ten hits, all unrelated to `info`/`releases`/`urls`:

- `reasons/pubsub.py:61` — `def has_subscribers(...)`
- `reasons/build_wiki.py:171` — `if "duplicate_of" in metadata:`
- `reasons/build_wiki.py:181` — `if "superseded_by" in metadata:`
- `reasons/cli.py:768` — `if args.key not in metadata:`
- …and various `test_*_already_exists` tests.

None keys off `releases`, `urls`, or `info`.

## What `metadata` really looks like here

The only concrete metadata constructor in the observations is `reasons/metadata.py` (`read_metadata_impl` in `reasons_lib/metadata.py` is just a shim that re-exports it). Per the file content:

```python
def build_meta(project_name="", node_count=0, created_at="") -> dict:
    return {
        "schema_version": SCHEMA_VERSION,   # "1.0"
        "project_name": project_name,
        "created_at": created_at or now,
        "updated_at": now,
        "node_count": node_count,
        "generator": _get_generator(),      # "ftl-reasons/<version>"
    }
```

That is the **single source of truth for field names** according to the module docstring. There is no `info`, `releases`, or `urls` key at all — not even an empty default. So the classic gotcha ("an empty list is still truthy-as-present, so `"releases" in meta` passes even after deletion") cannot occur in this schema.

## Why the premise is probably about a different system

The `info` / `releases` / `urls` triad is the canonical shape of **PyPI-style JSON release metadata**, where:

- `info` = the current release header,
- `releases` = a map of version → list of files, and
- `urls` = the file list for the *current* version.

In that schema there is a well-known hazard: when a release is "yanked" or its files are removed, `releases[version]` becomes `[]`, and code like `if "releases" in meta and meta["releases"][v]:` can walk off an empty list; conversely `if meta["releases"].get(v)` returns falsy while `v in meta["releases"]` returns true. **None of that hazard is present in this repo**, because this repo has no `releases` key to be emptied.

If your colleague genuinely sees `info`/`releases`/`urls` keys, they are almost certainly looking at a *different* payload — an HTTP response body, a cached scraped artifact, or a third-party package — not at `reasons.metadata.build_meta`.

## What's missing to answer the original question

To actually explain "how deleted-release empty-list entries affect existence checks" in this codebase, we would need:

1. The file/function that **populates** `info`, `releases`, or `urls` (none of the grep calls found it; `build_meta` is the only metadata builder and doesn't have them).
2. The specific existence check that keys off these structures (none exist in the observations).
3. The deletion path — the code that writes `[]` into `releases[version]` or removes a `urls` entry (grep for `deleted`, `pop`, `del` only turned up `source_deleted` and unrelated `deleted_node`/`drift_target_deleted` tests).

Without (1)–(3), any explanation of the existence-check side-effect would be fabrication.

## Topics to Explore

- [file] `reasons/metadata.py` — The only metadata constructor in the repo; confirm that `build_meta` emits exactly `schema_version`, `project_name`, `created_at`, `updated_at`, `node_count`, `generator` and no `info`/`releases`/`urls` keys.
- [function] `reasons/metadata.py:build_meta` — Verify the docstring claim that this is the "single source of truth for field names"; any new key would need to be added here first.
- [file] `reasons/check_stale.py` — Clarify that `source_deleted` (line 245) is about missing node source files, not about empty release entries, so the grep hit is a false positive for the original question.
- [general] `release-metadata-provenance` — Grep the *whole* repo for `releases`, `urls`, and `info` as dict keys (not just quoted forms) to determine whether such a payload exists in exports, API responses, or fixtures; the current searches only matched string literals and symbol names.
- [file] `reasons_lib/metadata.py` — Confirm the backwards-compat shim does nothing more than `from reasons.metadata import *`, so it cannot introduce additional keys.

## Beliefs

- `metadata-build-meta-is-single-source` — `reasons.metadata.build_meta` is the only metadata constructor in the codebase and emits exactly six keys: `schema_version`, `project_name`, `created_at`, `updated_at`, `node_count`, `generator`.
- `metadata-lacks-info-releases-urls` — The metadata schema produced by `build_meta` contains no `info`, `releases`, or `urls` keys, so an empty-list deletion hazard cannot originate there.
- `source-deleted-is-file-scoped` — `source_deleted` in `reasons/check_stale.py:245` is emitted when a node's `source` file is missing on disk, not when a release entry in metadata is emptied.
- `releases-symbol-is-migration-comment` — Every `releases` occurrence in the observations (`reasons/storage.py:174`, `tests/test_api.py:353`) is prose about a tokenizer migration for releases ≤0.59.0, not a data key.
- `urls-symbol-is-pin-flag` — Every `urls` occurrence in the observations is the `pin_urls` boolean flag/parameter, unrelated to a metadata `urls` key.
- `reasons-lib-metadata-is-shim` — `reasons_lib/metadata.py` is a backwards-compatibility shim that re-exports `reasons.metadata` and adds no fields.
