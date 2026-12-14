---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Explore `FTS_RAG_PROMPT`, `MERGE_PROMPT`, and `CONTRADICTION_PROMPT` to see if any prompt lists beliefs and whether it uses raw keys or descriptions (if relevant to a different feature).

## Explanation

The three prompts fall into two categories: two are answer-synthesis prompts that do **not** list beliefs, and one is a contradiction-audit prompt that **does** list beliefs.

| Prompt | Defined at | Formatted at | Lists beliefs? | Raw keys vs descriptions |
|---|---|---|---|---|
| `FTS_RAG_PROMPT` | `reasons/ask.py:268` | `reasons/ask.py:327` in `_fts_rag_answer` | No | Uses retrieved source-document excerpts via `{context}`; cites `[filename]`, not belief IDs |
| `MERGE_PROMPT` | `reasons/ask.py:294` | `reasons/ask.py:333` in `_merge_answers` | No | Consumes two already-produced answer strings: `{answer_tms}` and `{answer_fts}`; may preserve belief-ID citations from Answer A, but does not build a belief list |
| `CONTRADICTION_PROMPT` | `reasons/contradictions.py:15` | `reasons/contradictions.py:168` and `reasons/contradictions.py:244` | Yes | Uses both raw belief IDs and text descriptions |

### `FTS_RAG_PROMPT`

`FTS_RAG_PROMPT` is RAG over source documents, not over belief-network nodes. Its `{context}` placeholder is filled by `_search_source_chunks`, which formats retrieved document chunks as filenames/sections/text. The prompt instructs the model to cite `[filename]`, so there are no raw belief keys or belief descriptions here.

### `MERGE_PROMPT`

`MERGE_PROMPT` merges two answers:

- `{answer_tms}` — an answer produced from the belief network
- `{answer_fts}` — an answer produced from full-text search over source documents

It does not list beliefs itself. It only says to preserve citations, including “belief IDs in [brackets] from Answer A,” but those IDs are already embedded in the answer string, not supplied as a structured belief list.

### `CONTRADICTION_PROMPT`

`CONTRADICTION_PROMPT` is the only one of the three that lists beliefs. Its `{beliefs}` placeholder is populated by `format_beliefs_for_contradiction_check`, which formats each belief roughly as:

```text
- `belief-id`: belief text...
```

So the contradiction prompt uses:

- **raw keys**: exact belief IDs such as `` `{nid}` ``
- **descriptions**: the node’s `text`, truncated to 200 characters

The prompt also explicitly says “Claims must use exact belief IDs from the list below.” The parser `parse_contradiction_response` then filters parsed claims against `valid_ids`, so raw belief IDs are part of the prompt/parser contract.

For comparison, the separate `compact.py` feature also lists beliefs with raw node IDs and truncated descriptions (`- {node.id}: {_text(node)}`), but that is outside the three prompts asked about.

## Topics to Explore

- [file] `reasons/contradictions.py` — Full contradiction detection flow, including batching, prompt formatting, parsing, and ID validation
- [function] `reasons/contradictions.py:format_beliefs_for_contradiction_check` — Exact serialization of belief IDs and descriptions into the prompt
- [file] `reasons/ask.py` — How FTS-RAG, TMS answers, and answer merging fit together in the `ask` flow
- [function] `reasons/ask.py:_fts_rag_answer` — How source-document chunks are retrieved and inserted into `FTS_RAG_PROMPT`
- [general] `belief-id-citation-contract` — How belief IDs flow from prompts to parsers and merged answers

## Beliefs

- `fts-rag-prompt-uses-document-excerpts-not-beliefs` — `FTS_RAG_PROMPT` is formatted with source-document excerpts from `_search_source_chunks`, not with belief records.
- `merge-prompt-consumes-answers-not-belief-lists` — `MERGE_PROMPT` receives `{answer_tms}` and `{answer_fts}` answer strings and does not directly receive a structured belief list.
- `contradiction-prompt-lists-beliefs-with-raw-ids-and-descriptions` — `CONTRADICTION_PROMPT`’s `{beliefs}` is built as ``- `{nid}`: {text}`` lines, so it includes both raw belief IDs and text descriptions.
- `contradiction-parser-filters-claims-by-valid-belief-ids` — `parse_contradiction_response` filters parsed claims against `valid_ids`, making exact belief IDs part of the contradiction output contract.
- `contradiction-prompt-requires-exact-belief-ids` — The contradiction prompt explicitly instructs the model to use exact belief IDs from the provided belief list.
