---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Trace how a `source_url` moves from input → stored node metadata → markdown export, to see where a directory link would first break.

# Tracing `source_url`: Input → Storage → Export

**Headline answer:** a directory link never breaks *as data* — it breaks *as a link*. Nothing in this codebase treats `source_url` as a URL. It's an opaque string end-to-end, and the first guaranteed break is at `reasons/export_markdown.py:68`, where the value is emitted as inert plain text rather than markdown link syntax. The only earlier risk point is `check_stale.py:634-635` (`pin_source_url`), the single transform in the pipeline — and we can't fully audit it from these observations.

(By "directory link" I'll assume you mean a `source_url` pointing at a directory rather than a file — e.g. `https://github.com/org/repo/tree/main/docs` or a relative path like `docs/`.)

One orienting note first: `reasons_lib/metadata.py`, `reasons_lib/export_markdown.py`, and `reasons_lib/import_beliefs.py` are 3-line star-import shims over `reasons/*`. All real logic — and all line references below — live in `reasons/`.

## Stage 1 — Input: five doors, zero checks

There are four input paths, and every one accepts an arbitrary string:

- **CLI:** `reasons/cli.py:55` — `source_url=args.source_url or ""`
- **MCP tool:** `reasons/mcp_server.py:381` — parameter `source_url: str = ""`; the docstring at `:398` says only "source_url: Source URL" (no documented constraints); forwarded verbatim at `:409`
- **Agent import:** `reasons/import_agent.py:158` (`ndata.get("source_url", "")`), plus claim construction at `:301` and `:454`
- **Markdown import:** `reasons/import_beliefs.py:85` (init to `""`), `:103` (line parsing), `:263` (passed into node creation)

The critical evidence is the `find_url_validation_and_classification` search: **zero matches** for `source_type`, `urlparse`, or `://` repo-wide. There is no scheme check, no URL-vs-path classification, anywhere. A directory link sails through every door. Note also the uniform defaulting pattern — `.get("source_url", "")` and `or ""` everywhere — so a *missing* value becomes `""`, never `None`.

## Stage 2 — Storage: an opaque string field

`network.add_node` takes the parameter at `reasons/network.py:77` and forwards it verbatim at `:105` into the node field declared at `reasons/__init__.py:40` (`source_url: str = ""`). No normalization, no transformation.

One wrinkle worth knowing: consumers access it two different ways — attribute access (`node.source_url` at `export_markdown.py:67`, `import_agent.py:377`, `check_stale.py:634`) versus dict access (`node.get("source_url")` at `propose_update.py:107`, `cli.py:547`, `build_wiki.py:84`). Some call sites hold Node objects, others hold dict serializations; the field survives both, but it means there are two parallel node representations in play.

## Stage 3 — The only two mutation points

After creation, exactly two places can rewrite a stored `source_url`:

1. **`reasons/import_agent.py:377-378`** — if an incoming claim's `source_url` differs from the node's, the node's value is overwritten.
2. **`reasons/check_stale.py:634-635`** — `node.source_url = pin_source_url(node.source_url, sha, node.source)` when `pin_urls` is enabled.

The second is the interesting one for your question. `pin_source_url` (`:571`) has signature `(url: str, sha: str, source_path: str = "")` and receives both the URL *and* the node's `source` path — strongly suggesting it rewrites file URLs into sha-pinned form (blob-style URLs). A `tree/` URL or relative directory path is exactly the shape most likely to fall outside its assumptions. **We don't have the function body, so whether it passes directory links through, pins them wrongly, or mangles them is unverifiable from these observations.**

## Stage 4 — Export: where the link dies

The canonical export, `reasons/export_markdown.py:67-68`:

```python
if node.source_url:
    lines.append(f"- Source URL: {node.source_url}")
```

Two things to notice:

1. **Truthiness gate** — empty string means the line is omitted entirely.
2. **Raw interpolation, no link syntax** — the output is `- Source URL: docs/`, a literal list item. Not `[label](url)`, not `<url>`. A relative directory path will *never* be linkified by any renderer; an absolute `https://.../tree/...` URL only becomes clickable if the renderer autolinks bare URLs. If your mental model is "source_url becomes a working link in the export," that model breaks right here.

Also note: `export_markdown.py` imports `build_meta` from `metadata`, which presumably renders the other metadata lines (`- Source:`, `- Source hash:`, `- Date:` — all asserted in tests). The `- Source URL:` line is written *inline*, separately, at `:67-68`.

## Stage 5 — Re-import: the round-trip contract

`reasons/import_beliefs.py:103` is the parser half of a de-facto wire format:

```python
current["source_url"] = line[len("- Source URL: "):].strip()
```

It expects exactly the 14-character `- Source URL: ` prefix that `export_markdown.py:68` writes, then strips whitespace. So the **canonical round-trip is lossless** for any single-line value — including directory URLs. The value doesn't break here.

But watch the sibling serializations, which do *not* match this prefix:

- `propose_update.py:109` emits `Source URL: {url}` — **no bullet**
- `verify.py:81` emits `**Source URL:** {url}` — **bold**

If either of those artifacts were ever fed back through `import_beliefs`, the URL lines wouldn't match the parser's prefix (the slicing length at `:103` implies an exact-prefix guard, though the guard itself isn't shown) and would be **silently dropped**, not errored.

## So, where does a directory link first break? (ranked)

1. **Input / storage: no break.** Proven by the zero-match validation search — the string flows through untouched.
2. **`check_stale.py:634-635`: possible early break** — the only transform, but only if `pin_urls` is enabled, and its behavior on non-file URLs is unconfirmed. This is the first thing to check if pinning is in your pipeline.
3. **`export_markdown.py:68`: guaranteed break as a link** — the first point in the standard pipeline where the value fails to behave like a link, because it's rendered as plain text.
4. **Re-import of sibling artifacts: conditional break** — URLs embedded in `propose_update`/`verify` output would be lost via the prefix mismatch at `import_beliefs.py:103`.

One more thing that makes all of this easy to miss: `tests/test_export_markdown.py` (131 lines) asserts `- Source:`, `- Source hash:`, `- Date:`, `- Depends on:`, stale metadata, and defeater lines — **but never asserts a `- Source URL:` line**. The export branch at `:67-68` has no test coverage, so a directory-link break here ships silently.

## What the observations can't tell us

- The body of `pin_source_url` (`check_stale.py:571`) — how it handles tree URLs, relative paths, or scheme-less values.
- The body of `_source_text` in `build_wiki.py` (`:84`, `:90`) — this may be the *only* place `source_url` becomes real markdown link syntax, in which case the wiki is where a relative directory link would resolve (or misresolve) against page location.
- The exact guard above `import_beliefs.py:103` (the `startswith` condition is inferred from the slicing).
- `build_meta`'s responsibilities versus the inline `source_url` line.
- The node→dict serialization path that `propose_update.py:107`, `cli.py:547`, and `build_wiki.py:84` read from.
- The grep found **155 total** matches but only ~30 were returned — remaining touchpoints (likely tests and other modules) are unseen.

## Topics to Explore

- [function] `reasons/check_stale.py:pin_source_url` — The only code that transforms a stored `source_url`; read the body to see whether directory/tree URLs are pinned, passed through, or mangled.
- [function] `reasons/build_wiki.py:_source_text` — Likely the only place `source_url` becomes actual markdown link syntax; determines whether a directory link renders as a broken relative link in the wiki.
- [file] `reasons/import_beliefs.py` — The parser half of the `- Source URL: ` wire format; confirm the prefix guard and how parsed claims map onto nodes at `:263`.
- [file] `reasons/import_agent.py` — The conflict-resolution rule at `:377-378` that lets an agent claim silently overwrite a stored `source_url`.
- [general] `source-url-serializations` — The four divergent `Source URL` text formats (export_markdown:68, propose_update:109, verify:81, import_beliefs:103) and which combinations round-trip.

## Beliefs

- `source_url-lacks-validation` — No code in the repo inspects the shape of `source_url` (repo-wide search for `urlparse`, `://`, and `source_type` returns zero matches), so a directory path is accepted verbatim at every entry point.
- `export-markdown-produces-plain-text` — `reasons/export_markdown.py:68` interpolates `source_url` into `- Source URL: {value}` as literal text with no markdown link syntax, so the canonical export never renders it as a constructed link.
- `source_url-has-two-mutation-sites` — After `add_node`, a stored `source_url` is rewritten only at `import_agent.py:377-378` (agent-claim conflict) and `check_stale.py:634-635` (sha pinning via `pin_source_url`).
- `markdown-roundtrip-requires-canonical-prefix` — The parser at `import_beliefs.py:103` slices on the exact 14-character `- Source URL: ` prefix, so the unprefixed form from `propose_update.py:109` and the bold form from `verify.py:81` would not be recognized on re-import.
- `source_url-export-lacks-test-coverage` — `tests/test_export_markdown.py` asserts the `- Source:`, `- Source hash:`, and `- Date:` lines but never asserts a `- Source URL:` line, leaving the export branch at `export_markdown.py:67-68` untested.
