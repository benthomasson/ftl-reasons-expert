---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: How failed or skipped LLM generation falls back to raw `_format_node` markdown.

## How failed or skipped LLM generation falls back to raw `_format_node` markdown

### The pipeline in `build_wiki`

All of the fallback logic lives inside `build_wiki` in `reasons/build_wiki.py` (defined around line 240, running to the end of the file). The function keeps a single mutable dict, `generated_content: dict[str, str]`, which is the **only** signal that a page was successfully synthesized by the LLM. Everything else — the fallback decision at write time — is driven by membership in that dict.

Three distinct scenarios exist at generation time:

1. **`model` is empty (falsy).** Neither `if model and parallel > 0:` nor `elif model:` runs. `generated_content` stays `{}` for the entire run.
2. **`model` set, `parallel > 0` (concurrent branch).** A `ThreadPoolExecutor` is used with `_gen(label, nids)` wrapping `generate_wiki_page(...)`. Each future is inspected in `as_completed(futures)`:
   ```python
   try:
       _, content = future.result()
       generated_content[label] = content
       ...
   except Exception as e:
       print(f"  WARN: {label} failed: {e} ...", file=sys.stderr)
   ```
   On success the label is inserted into `generated_content`; **on any exception the label is simply never inserted** — a warning is printed to stderr but the run continues (per-label isolation).
3. **`model` set, `parallel == 0` (sequential branch).** Same shape but without the executor:
   ```python
   try:
       generated_content[label] = generate_wiki_page(label, nids, node_details, model, timeout)
   except Exception as e:
       print(f"  WARN: {label} failed: {e}", file=sys.stderr)
   ```
   Again, failure → warning → no dict entry.

The exceptions that can be caught here originate deep in `generate_wiki_page` → `reasons.llm.invoke_model`, which explicitly raises `FileNotFoundError` (CLI not in PATH), `ImportError` (missing API dependency), `RuntimeError` (non-zero exit / API failure), or `subprocess.TimeoutExpired`. All of them collapse to the same "not in `generated_content`" outcome.

### The fallback decision at write time

The relevant block is the per-group write loop just before `_linkify` is applied (the caller of `_format_node` is at **line 342**):

```python
for label, nids in groups.items():
    page_file = label_to_file[label]
    page_lines = [f"# {label}", ""]
    page_lines.append(f"[Back to index](index.md)")
    page_lines.append("")
    if label in generated_content:            # ← success path
        page_lines.append(generated_content[label])
        page_lines.append("")
    else:                                     # ← fallback path
        for nid in sorted(nids):
            detail = node_details.get(nid)
            if detail:
                page_lines.append(_format_node(nid, detail, node_to_page,
                                               all_details=node_details))
    page_text = "\n".join(page_lines)
    page_text = _linkify(page_text, page_file, node_to_page, node_details.keys())
    with open(os.path.join(output_dir, page_file), "w") as f:
        f.write(page_text)
```

So the actual rule is:

> **A page uses LLM content iff its label is a key in `generated_content`; otherwise the page is rewritten from scratch by iterating the group's node IDs and calling `_format_node` for each.**

This single `if/else` unifies all three failure modes from above:
- **LLM disabled** → `generated_content` empty → every page falls back.
- **Sequential LLM failure** → that label missing → that page falls back (others that succeeded still use LLM).
- **Parallel LLM failure** → same; each future is handled independently so a single slow/crashing worker doesn't sink the whole build.

### What the fallback produces

`_format_node` is defined at **`reasons/build_wiki.py:53`**. It builds a self-contained markdown block per node:

- `### {node_id}` header and `**Status:** {truth_value}`
- `**Duplicate of:**` / `**Superseded by:**` lines, resolved against `node_to_page` to a `[id](page#id)` link or a bare ID if the target isn't in any group
- `**Defeated by:**` entries discovered by walking `justifications[*].outlist` and matching `metadata.defeats_node` against the current node (requires `all_details` — which is why the caller passes `all_details=node_details`)
- The belief's raw `text`
- `**Depends on:**` / `**Depends on (active):**` / `**Depends on (other):**` — split using `supporting_justification` so active vs. inactive antecedents are separated
- `**Supports:**` dependents
- All cross-references built via `node_to_page`

So the fallback is not a lossy stub — it's the full structured, cross-linked representation, with the same link format the LLM is asked to produce (the `WIKI_PAGE_PROMPT` asks the model to include belief IDs in parentheses, and `_linkify` upgrades those to full markdown links afterwards).

### Two important subtleties

1. **The fallback triggers on *exception or skip*, not on *empty result*.** If `generate_wiki_page` returns an empty string, `generated_content[label] = ""` is still set, and the `if label in generated_content:` branch takes it — you'd write a page header + `[Back to index]` + blank, with no per-node content. The fallback is keyed strictly by membership, not truthiness.
2. **`_linkify` runs after the fallback block, unconditionally.** It's idempotent-ish: it skips any `nid` already inside a markdown link (`if "[" + nid + "](" in content: continue`), which is exactly why `_format_node`'s pre-built `[nid](page#nid)` links survive untouched, while LLM prose containing bare IDs gets upgraded. This means the fallback path does not double-link.

3. **Scope of the fallback.** Only page *body* content is affected. The `index.md` file, the page `# {label}` header, the `[Back to index]` link, and the file writes all happen regardless of LLM success, so a fully-failed build still produces a valid, navigable wiki.

### What the observations don't show

- The internal structure of `generate_wiki_page`'s return value on non-exceptional "refusal" cases (e.g., model returning empty text) — nothing here sanitizes that.
- Whether `invoke_model` ever returns `None`; the fallback would then write `None` into the joined page text (and `"\n".join` would raise `TypeError`).
- Whether `_gen`'s closure captures `node_details` correctly under threading — it does here since `node_details` is read-only, but worth confirming.

## Topics to Explore

- [function] `reasons/build_wiki.py:generate_wiki_page` — The single seam where LLM invocation is wrapped; confirms what exceptions propagate to `build_wiki` and what return values are treated as success
- [function] `reasons/llm.py:invoke_model` — Enumerates the exact exception types (`FileNotFoundError`, `ImportError`, `RuntimeError`, `subprocess.TimeoutExpired`) that collapse into a fallback page
- [file] `reasons/llm.py` — Explains how CLI vs. API vs. OpenAI vs. vertex paths differ in error semantics that `build_wiki` handles generically
- [file] `tests/test_build_wiki.py` — `test_empty_fallback` (line 83) and the many `_format_node` tests pin the exact markdown produced when generation is skipped
- [general] `llm-failure-modes` — Whether empty-string or `None` returns from the model should be treated as fallback triggers (currently they are not)

## Beliefs

- `fallback-is-keyed-by-membership` — A page falls back to `_format_node` output iff its label is absent from `generated_content`, regardless of whether the absence came from disabling the LLM or from an exception.
- `failed-llm-generation-does-not-abort-build` — Exceptions from `generate_wiki_page` are caught per-label in `build_wiki` and logged to stderr, so one failing topic page does not prevent other pages from being written.
- `generated-content-exception-only` — The fallback is triggered only by an exception or by `model` being empty; an empty-string model response is stored in `generated_content` and suppresses the fallback.
- `_format_node-requires-all_details-for-defeaters` — The defeater (`**Defeated by:**`) section is only rendered when `all_details` is passed, which is why the fallback caller supplies `all_details=node_details` at line 342.
- `_linkify-preserves-_format_node-links` — `_linkify` skips node IDs already wrapped in `[nid](...)`, so the links produced by `_format_node` survive post-processing unchanged.
