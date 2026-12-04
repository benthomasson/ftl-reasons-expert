---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Determine whether the prompt lists raw keys or human-readable descriptions, since that determines how the synchronization test should parse it.

Based on the observations, the synchronization test (`tests/test_sync_agent.py`) does **not** use an LLM prompt. Instead, it directly parses belief files in either Markdown or JSON format. Those files contain **both raw keys (node IDs) and human-readable descriptions (text)**. The test and the underlying sync logic already handle both components correctly.

### What the test actually parses

- **Markdown beliefs** – `INITIAL_BELIEFS` in `tests/test_sync_agent.py` (around lines 15–40) uses headings like `### alpha-fact [IN] OBSERVATION`. The raw key is `alpha-fact`, and the human-readable description is the following line: `"Alpha is the first letter of the Greek alphabet"`. The parser `parse_beliefs` (imported in `reasons/import_agent.py` line 21 from `reasons/import_beliefs.py`) extracts the ID from the heading and the text from the next line.  
- **JSON beliefs** – The JSON tests (e.g., `test_sync_json_adds_and_updates` around line 250) use a `"nodes"` dictionary where the keys are raw IDs (e.g., `"premise-a"`) and each value contains a `"text"` field with a human-readable description.

### How parsing is implemented

- `_normalize_markdown` in `reasons/import_agent.py` (around line 100) calls `parse_beliefs` and builds claim dicts with `id` and `text` fields.
- `_normalize_json` in `reasons/import_agent.py` (around line 130) iterates over `data["nodes"]`, using the dictionary key as `id` and `ndata.get("text", "")` as `text`.
- The core sync function `_sync_claims` (line 336) uses `claim["id"]` to form the node ID (`f"{prefix}{claim['id']}"`) and `claim["text"]` to set the node's text.
- The test verifies this by calling `api.show_node("test-agent:alpha-fact")` and asserting `node["text"]` contains the human-readable description (e.g., `"Α"` after an update).

Therefore, the synchronization test should parse **both** the raw key (for the node ID) and the human-readable description (for the node text). It already does so for both Markdown and JSON inputs.

### Clarification about “prompt”

The grep results for “prompt” (e.g., in `reasons/ask.py`, `reasons/build_wiki.py`) are unrelated to synchronization – they build prompts for QA, wiki generation, and contradiction detection. The synchronization test never invokes those prompt-building functions; it passes a file path directly to `api.sync_agent`. If the question refers to an LLM prompt that lists beliefs, the observations do **not** contain any such prompt used in the sync test, so we cannot determine its format from the provided data. The relevant data files (Markdown/JSON) unambiguously contain raw keys plus human-readable descriptions.

## Topics to Explore

- [file] `reasons/import_beliefs.py` — Contains `parse_beliefs`, which extracts IDs and text from Markdown headings; understanding it confirms the exact parsing rules.
- [function] `reasons/import_agent.py:_normalize_markdown` — Shows how Markdown claims are normalized into `{id, text, ...}` dicts before syncing.
- [function] `reasons/import_agent.py:_sync_claims` — The core synchronization logic that maps claim IDs to node IDs and claim text to node text.
- [file] `reasons/api.py` — The `sync_agent` dispatch logic (lines 2088–2166) that selects between Markdown and JSON parsing based on file extension.
- [general] `prompt-templates-in-ask.py` — Explore `FTS_RAG_PROMPT`, `MERGE_PROMPT`, and `CONTRADICTION_PROMPT` to see if any prompt lists beliefs and whether it uses raw keys or descriptions (if relevant to a different feature).

## Beliefs

- `sync-agent-test-uses-markdown-and-json-beliefs` — The test file `tests/test_sync_agent.py` exercises synchronization using both Markdown and JSON belief files.
- `markdown-beliefs-encode-id-in-heading` — Markdown belief files store the raw key (ID) in the `###` heading (e.g., `### alpha-fact [IN] OBSERVATION`) and the human-readable text on the following line.
- `json-beliefs-encode-id-as-dict-key` — JSON belief files store the raw key as the dictionary key under `"nodes"` and the human-readable description in the `"text"` field.
- `normalize-markdown-extracts-id-and-text` — `_normalize_markdown` in `reasons/import_agent.py` uses `parse_beliefs` to extract `id` and `text`, which are then consumed by `_sync_claims`.
- `sync-claims-uses-id-for-node-name-and-text-for-content` — `_sync_claims` constructs the node ID as `{agent_name}:{claim['id']}` and sets the node text to `claim['text']`.
