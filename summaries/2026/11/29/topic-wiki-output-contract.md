---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: There is no return-value field distinguishing generated vs. fallback pages; consider adding `failed_groups` to the `build_wiki` return dict as the cleanest fix.

## Explanation

The issue is that `build_wiki` already knows which pages were LLM-generated and which fell back to deterministic markdown, but that information never leaves the function.

In `reasons/build_wiki.py:246`, `build_wiki` tracks successful generations in the local `generated_content` dict. Both LLM modes handle failures by printing a `WARN` to stderr:

- The parallel branch uses `as_completed` and catches exceptions from each future.
- The sequential branch catches exceptions around `generate_wiki_page`.
- In both cases, the group label is **not** appended to any persistent failure collection.

Later, the page-writing loop checks:

```python
if label in generated_content:
    page_lines.append(generated_content[label])
else:
    for nid in sorted(nids):
        ...
        _format_node(...)
```

So a failed LLM generation produces a valid fallback page, but the only trace is the temporary `WARN` log. Once `build_wiki` returns, `generated_content` is gone.

The final return dict currently contains only:

```python
{
    "output_dir": output_dir,
    "pages": len(groups),
    "total_nodes": total,
}
```

That means callers cannot distinguish between:

1. no LLM was requested (`model=""`),
2. LLM generation succeeded for every page,
3. LLM generation failed for one or more pages and fallback markdown was written.

This is especially relevant because the API wrapper at `reasons/api.py:3634` imports `build_wiki` as `_build_wiki` at `reasons/api.py:3652` and returns it directly at `reasons/api.py:3696`. Any new key added to the implementation return dict would automatically propagate to API callers. The CLI entry point `cmd_build_wiki` at `reasons/cli.py:2467` calls `api.build_wiki` at `reasons/cli.py:2473`, so it could also surface or report `failed_groups`.

The existing test `tests/test_build_wiki.py` around the `test_llm_failure_falls_back` case already verifies that a failed LLM call falls back to deterministic page content, but it does not assert anything about the return value. Existing tests generally inspect `result["pages"]` and `result["total_nodes"]`, so adding a `failed_groups` key is additive and low-risk. The observation search for `failed_groups` returns zero matches, confirming this field does not exist yet.

The cleanest fix is to add `failed_groups` to the `build_wiki` return dict:

```python
failed_groups = []
...
except Exception as e:
    failed_groups.append(label)
...
return {
    "output_dir": output_dir,
    "pages": len(groups),
    "total_nodes": total,
    "failed_groups": failed_groups,
}
```

In the parallel path, append in the main `as_completed` loop where the exception is already caught. In the sequential path, append in the existing `except`. This keeps page markdown unchanged, preserves backward compatibility, and gives API/CLI/tests a programmatic way to detect fallback pages.

One nuance: this reports LLM generation failures, not “empty or low-quality LLM output.” If you later need to treat empty generated content as a failure, that validation should happen separately before adding the label to `generated_content`.

## Topics to Explore

- [file] `reasons/build_wiki.py` — Contains the local `generated_content` tracking, fallback write path, and the return dict that needs `failed_groups`.
- [function] `reasons/build_wiki.py:build_wiki` — Main implementation where both parallel and sequential LLM exceptions are caught but not recorded in the return value.
- [function] `reasons/api.py:build_wiki` — Wrapper that returns `_build_wiki(...)` directly at line 3696, so any new return key propagates to API consumers.
- [function] `reasons/cli.py:cmd_build_wiki` — CLI entry point that calls `api.build_wiki` at line 2473 and could report `failed_groups`.
- [file] `tests/test_build_wiki.py` — Existing fallback and API tests that should be extended to assert `failed_groups` behavior.

## Beliefs

- `build-wiki-return-dict-lacks-generation-status` — The return dict from `reasons/build_wiki.py:build_wiki` contains `output_dir`, `pages`, and `total_nodes`, but no generated/fallback status field.
- `failed-groups-has-zero-codebase-matches` — The observation search for `failed_groups` returns no matches in the codebase.
- `llm-generation-failure-causes-fallback-page-write` — When `generate_wiki_page` raises, `build_wiki` catches the exception, logs a warning, and writes the page via `_format_node`.
- `generated-content-is-local-to-build-wiki` — Successfully generated LLM content is tracked only in the local `generated_content` dict and is discarded after page writing.
- `api-build-wiki-propagates-implementation-return` — `reasons/api.py:build_wiki` returns `_build_wiki(...)` directly at line 3696, so new return keys reach API callers without API-layer changes.
