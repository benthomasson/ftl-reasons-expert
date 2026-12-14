---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Determine whether the injected source text is untrusted user input, repo content, or model output, and whether downstream steps act on the model's response.

Note: the observations give file spans and function bodies, but not numbered lines. I’ll reference by `file:symbol`. Also, `locate_llm_call_sites` returning `0` is a false negative: the wrapper actually calls `llm.invoke(...)` in `reasons/llm.py:_invoke_api` and `client.responses.create(...)` in `reasons/llm.py:_invoke_openai`, which the regex did not match.

Short answer: this code does **not** have one single trust class. The LLM prompt-injection surface is primarily **belief-network node text**, whose provenance is not enforced at prompt-build time. It can be user-authored, repo-derived, or prior model output. The only explicit repo-content read in the observed code is `reasons/check_quotes.py`, and it uses source files for literal quote matching, not LLM prompting. Model responses are handled in several ways: parsed into structured proposals, rendered as markdown, or written directly to wiki files; the observed snippets do not show automatic execution of model output.

## Trust-boundary classification

| Flow | Injected text | Is it user input, repo content, or model output? | Does downstream act on the model response? |
|---|---|---|---|
| `reasons/llm.py:invoke_model` | Caller-supplied `prompt` string | Opaque to the wrapper. It does not classify or sanitize provenance. | Returns model response as a string via `_parse_cli_json`, `_invoke_api`, or `_invoke_openai`. |
| `reasons/derive.py:build_prompt` | `{beliefs_section}` and `{derived_section}` built from belief nodes | Primarily belief-network text. Provenance is not checked; it may include user input, imported repo content, or prior model output. | `parse_proposals` regex-parses `### DERIVE` / `### GATE` blocks into dicts. The observed code does not show whether those proposals are applied to the network; that would be after line 500 of 697. |
| `reasons/build_wiki.py:generate_wiki_page` | `{beliefs}` built by `_format_beliefs_for_prompt` | Belief-network text again, not raw source files. | `generate_wiki_page` returns `invoke_model(...)` output directly. `_linkify` mutates it with markdown links, and `write_pages` writes it to disk. It is not executed as code. |
| `reasons/propose_update.py:propose_updates` | Belief text, source URLs, justification chains, dependents | Belief-network data. Source metadata is included, but the raw source file is not read here. | `parse_update_proposals` extracts a JSON array and allowlists `action`, `failure_mode`, and `basis`. `format_proposal_markdown` renders proposals and suggested shell commands, but the observed code does not execute them. |
| `reasons/check_quotes.py:check_quotes` | Quotations extracted from `node.text`, checked against source files | Source files are repo content, read with `Path.read_text` in `_FileIndex.__init__`. Belief text may be user/model/repo-derived. | No model call. It performs literal string matching and returns statuses such as `FOUND`, `MISSING`, `UNRESOLVED`. |

## Key details

### 1. `reasons/llm.py` treats prompts and responses as opaque strings

`reasons/llm.py:invoke_model` accepts a prompt and returns text. For CLI models, it runs a subprocess with `input=prompt` and reads stdout. For API models, `_invoke_api` calls `llm.invoke(prompt, config=config)` and returns `response.content`; `_invoke_openai` calls `client.responses.create(...)` and concatenates `response.output` text.

`_parse_cli_json` tries `json.loads(output)` and returns `data.get("result", output)` or `data.get("response", output)`. This means model output is not validated as safe or trusted; it is just extracted and passed back to the caller.

### 2. `reasons/derive.py` embeds belief text into a prompt and parses model output into proposals

`DERIVE_PROMPT` has placeholders `{beliefs_section}` and `{derived_section}`. `_build_beliefs_section` builds `{beliefs_section}` from `in_nodes`, taking `node["text"][:120]` and formatting it as markdown bullets. `_build_derived_section` similarly includes derived conclusion text and antecedents.

This is the main prompt-injection surface: belief text is inserted into the prompt without escaping or provenance tagging. If a belief’s text contains instructions such as `### DERIVE ...`, the model may echo or follow them. `parse_proposals` then regex-scans the entire model response for `### DERIVE <id>` and `### GATE <id>` blocks and returns structured proposal dicts.

The observed `reasons/derive.py` stops at line 500 of 697. So we cannot confirm from this observation whether the returned proposals are automatically applied to the belief network. That is a critical missing piece.

### 3. `reasons/build_wiki.py` writes model output to wiki pages

`WIKI_PAGE_PROMPT` asks the model to synthesize beliefs into a wiki page. `_format_beliefs_for_prompt` inserts belief IDs, statuses, text, dependencies, and dependents. `generate_wiki_page` calls `invoke_model` and returns the response.

Downstream, `_linkify` replaces known belief IDs in the generated content with markdown links, and `write_pages` writes the resulting text to `output_dir`. This is a real downstream action on model output: the model response becomes persisted markdown. It is not executed, but if the wiki is later rendered as HTML without escaping, model-generated content could become an injection vector.

### 4. `reasons/propose_update.py` parses model output into update/retract proposals

`format_belief_for_update` includes belief text, source, source URL, stale reason, justifications, antecedents, outlist entries, and dependents. `propose_updates` sends batches of these to `invoke_model`.

`parse_update_proposals` scans the response for a JSON array, then validates:
- `action` must be `update` or `retract`;
- `failure_mode` must be in `FAILURE_MODES`;
- `basis` must be in `BASES`.

Invalid values are replaced with defaults or empty strings. The parsed proposals are returned and can be rendered by `format_proposal_markdown`, which even emits suggested shell commands such as `reasons update ...` and `reasons retract ...`. However, the observed code does **not** execute those commands automatically. It renders them for a human to review.

### 5. `reasons/check_quotes.py` is the explicit repo-content reader, but it does not call an LLM

`check_quotes.py` reads source files through `_FileIndex.__init__` using `path.read_text(...)`. It extracts quotations from belief text via `extract_quotations`, resolves source paths, and checks whether the quoted text appears in the source file. This is literal matching, with whitespace collapsing, ellipsis-piece sequencing, and word-boundary checks.

So here the injected source text is repo content, but it is used only for comparison. It does not flow into a model prompt and is not executed.

## Practical conclusion

- The most important untrusted-input path is **belief text flowing into LLM prompts** in `derive.py`, `build_wiki.py`, and `propose_update.py`. The code does not track whether that text came from a user, a repo import, or a previous model response.
- Model responses are **parsed and rendered**, and in `build_wiki.py` they are **written to files**. In `derive.py` and `propose_update.py`, model responses become structured proposals; whether they are automatically applied is not visible in the provided snippets.
- The only clear repo-content read is in `check_quotes.py`, and it is for literal quote verification, not LLM reasoning.
- To complete the risk assessment, we need the missing parts of `reasons/derive.py` after line 500 and the CLI handlers that call `build_prompt`, `parse_proposals`, `generate_wiki_page`, and `propose_updates`.

## Topics to Explore

- [file] `reasons/derive.py` — Inspect lines after 500 to see whether `parse_proposals` output is applied to the belief network or only printed.
- [function] `reasons/derive.py:parse_proposals` — Understand how model-generated `### DERIVE` / `### GATE` blocks are validated and whether malformed output can create unintended proposals.
- [function] `reasons/build_wiki.py:write_pages` — Confirm how model-generated wiki text is persisted and whether later rendering escapes markdown/HTML.
- [function] `reasons/propose_update.py:parse_update_proposals` — Check allowlisting and whether any caller auto-applies returned update/retract proposals.
- [general] `belief-provenance` — Determine how node text and source metadata are created, imported, or derived from prior model output.

## Beliefs

- `llm-wrapper-returns-raw-model-output-as-string` — `reasons/llm.py:invoke_model` returns response text from CLI/API adapters without executing or classifying it.
- `derive-prompt-embeds-belief-text-without-provenance-check` — `reasons/derive.py:_build_beliefs_section` inserts truncated node text into `DERIVE_PROMPT` and does not distinguish user input, repo content, or prior model output.
- `derive-parser-turns-model-output-into-proposals` — `reasons/derive.py:parse_proposals` regex-parses `### DERIVE` and `### GATE` blocks into structured proposal dictionaries.
- `build-wiki-writes-model-output-to-files` — `reasons/build_wiki.py:generate_wiki_page` returns model output, and `write_pages` persists it as markdown after `_linkify` processing.
- `check-quotes-reads-repo-content-for-literal-matching` — `reasons/check_quotes.py:_FileIndex` reads source files with `Path.read_text` and `check_quotes` compares extracted quotations without calling an LLM.
