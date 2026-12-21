---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Decide at the product level whether merged answers are allowed to mix `[id]` and `[filename]` shapes; check what downstream consumers of `ask` output expect.

# Mixing `[id]` and `[filename]` citations in merged `ask` answers

## The short version

Two citation regimes coexist in `reasons/ask.py`: belief IDs in brackets (`_CITE_RULE`, top of file) and source filenames in brackets (`reasons/ask.py:289`). A merged-answer flow assembles answers from both halves — the call `answer_tms = ask(...)` at `reasons/ask.py:408` is the smoking gun. Critically, the observations show **no code in the repo parses either shape** — they exist purely as prompt-instruction conventions — so mixing shapes breaks nothing in-repo. The consumers that actually *interpret* brackets are humans (CLI) and LLMs (via `api.py`/LangGraph, and potentially the MCP server). The decision can be framed from this evidence, but the merge mechanics themselves live in the unobserved half of `ask.py`, so it can't be finalized yet.

## Where the two shapes come from

Citation policy in `ask.py` is **per-prompt, not global**:

- **`[id]` shape**: `_CITE_RULE` — *"Cite belief IDs in [brackets] when referencing specific beliefs."* It's interpolated into all three synthesis prompts (`ASK_PROMPT`, `FINAL_ASK_PROMPT`, `SIMPLE_ASK_PROMPT`) via the `{cite_rule}` slot.
- **`[filename]` shape**: `reasons/ask.py:289` — *"- Cite sources using [filename] notation."* This line sits in a prompt defined past the observed 200-line window, almost certainly the source-chunk Q&A prompt (tests import `_search_source_chunks` and `NO_BELIEFS_MSG`, confirming a chunk-based path exists).
- **Third option**: `_CITE_RULE_NATURAL` — *"Do not cite belief IDs"* — selected via the `natural` flag, plumbed through `build_ask_prompt` (line 130), `build_final_prompt`, `build_simple_prompt`, and used at line 498.

Each half of a merged answer receives its own rule text; nothing observed reconciles them at merge time.

## Where merged answers are assembled

`def ask(question, db_path="reasons.db", timeout=300, no_synth=False, format=None, ...)` starts at `reasons/ask.py:383`. At line 408, `answer_tms = ask(question, db_path=db_path, timeout=timeout, ...)` shows the merged flow obtaining a TMS-only answer (recursion with a mode flag, or a sibling path in the unobserved region) and combining it with a source-chunk answer built under the line-289 prompt.

**The decisive unknown: is the merge concatenation or re-synthesis?**
- *Concatenation* → both shapes coexist by construction; mixing is the default outcome unless one half runs with `natural=True`.
- *LLM re-synthesis* → a merge prompt would own the cite rule — but none of the three visible prompts mentions merging, so such a prompt would live in lines 200–566.

Note that the merge flow is itself a **consumer of `ask` output**: the `[id]`-cited TMS answer becomes an input to the final artifact.

## Downstream consumers of `ask` output

The symbol search is noisy — it substring-matches "task" (hence the `derive.py`, `repair.py`, `contradictions.py` hits, which are not consumers). Filtering to real ones:

| Consumer | Evidence | What it expects |
|---|---|---|
| Merge flow | `ask.py:408` | Consumes the TMS `ask` result as a component |
| CLI | `cli.py:1549` (`cmd_ask`), `:1562` (call), `:3998` (subparser), `:4441` (dispatch); `cli.py:1530` imports `search_source_chunks` | Prints the returned string to stdout for humans. Body unobserved — unknown whether it post-processes citations |
| api.py / LangGraph | `api.py:4584` (`from .ask import search_source_chunks`), `:4791` (`from . import ask`); CLAUDE.md calls api.py "Functional Python API (returns dicts, for CLI + LangGraph)" | **LangGraph is a downstream consumer**; whether its nodes parse brackets is unobserved |
| MCP server | `mcp_server.py` — first 200 of 600 lines show `search`, `show`, `explain`, `list_beliefs`, etc., but **no `ask` tool** | If an ask tool exists past line 200, its consumers are LLM agents. Crucially, `show(node_id)`/`explain(node_id)` resolve node IDs *only* |
| Tests | `test_ask.py` — pins `"[IN] prop-bfs"`, refusal strings, `NO_BELIEFS_MSG` | The only *formal* pinned expectations — and the visible 200 of 840 lines pin no-synth formats, not synthesized citation shapes |
| Legacy importers | `reasons_lib/ask.py` shim | External code inherits whatever contract `reasons.ask` has |

## What the grep proves

The literal search for `\[id\]|\[filename\]` returns exactly two matches: the prompt rule at `ask.py:289`, and `network.py:126` (`self.nodes[id] = node`) — an incidental dict access, i.e., a false positive. Tellingly, `_CITE_RULE`'s own text says "[brackets]," so it doesn't even match its own shape. Two conclusions:

1. **No observed code parses, validates, links, or renders these citation shapes.** They're presentation conventions aimed at humans and LLMs. Mixing shapes won't crash anything in-repo.
2. Caveat: a regex-based parser (`\[[\w-]+\]`) wouldn't match this grep. Before declaring the contract machine-free, check `api.py` around line 4791 and the unobserved halves of `ask.py`, `cli.py`, and `mcp_server.py`.

Also note brackets are already overloaded on this output surface: no-synth compact mode emits `[IN]`/`[OUT]` status prefixes (pinned by tests). A merged answer mixing `[belief-id]` and `[filename]` tokens would add a *third* bracket semantics.

## The policy is already porous

`build_ask_prompt` (`ask.py:130`) accepts `mcp_instructions=""` and renders it under "## Data Source Instructions" in `ASK_PROMPT`; `mcp_client.py`'s docstring confirms ask.py dispatches tool calls to external MCP servers. So an external data source can **already inject citation instructions that conflict with `_CITE_RULE`** — mixed shapes are possible today, even outside the merge flow. Any product policy must decide whether `mcp_instructions` is authoritative over, subordinate to, or merged with the built-in cite rule.

## Framing the decision

- Nothing in-repo breaks if shapes mix (no parsers found).
- The consumers that interpret brackets — LLMs via api/LangGraph and MCP — face a **resolvability asymmetry**: `[id]` citations resolve via MCP `show`/`explain` or `reasons show`; `[filename]` citations have no observed resolution path. Mixing invites agents to call `show` with a filename and get `{"error": "Node ... not found"}`.
- The `natural` flag is the existing precedent for consumer-driven citation policy, and it uses a **dual mechanism**: rule text *and* stripping identifiers from context (`_strip_belief_metadata` removes `### ` headers, `**Status:**`, `**Source:**`, `**Depends on:**`, `**Justification:**` lines). A consistent merged policy should do the same: one shape per answer (e.g., `natural=True` for the TMS half when sources contribute `[filename]` citations), or namespaced citations (`[id: ...]` / `[file: ...]`), enforced in the merge step.

**Tentative recommendation**: default to a single shape per merged answer; treat mixing as opt-in. But this can't be finalized without the missing code below.

## What the observations can't settle

- `ask.py` lines 200–566: the source prompt containing the line-289 rule, `ask()`'s body, merge mechanics at 408, `search_source_chunks`, `NO_BELIEFS_MSG`, `format` handling.
- `cmd_ask`'s body: does the CLI post-process citations?
- `api.py` around 4584/4791: does the wrapper post-process or expose citations structurally?
- `mcp_server.py` lines 200–600: is there an `ask` tool?
- `test_ask.py` lines 200–840: are citation shapes or merged mode pinned?
- Product docs: CLAUDE.md's command list doesn't include `ask` at all — there is no documented citation contract to consult; docs lag the feature.

## Topics to Explore

- [function] `reasons/ask.py:ask` — The body starting at line 383 contains the merged flow (`answer_tms` at line 408) and the source-prompt assembly; the merge mechanics determine whether mixed shapes are structurally possible or a policy choice.
- [function] `reasons/cli.py:cmd_ask` — The CLI consumer at line 1549; its body reveals whether citations are post-processed (linkified, resolved) or passed through raw to the terminal.
- [file] `reasons/api.py` — Import sites at lines 4584 (`search_source_chunks`) and 4791 (`ask`) show how the functional API wraps ask output for LangGraph; check for any citation parsing here.
- [file] `reasons/mcp_server.py` — Lines 200–600 are unobserved; confirm whether an `ask` tool exists, since MCP consumers can resolve `[id]` via `show`/`explain` but have no filename-resolution tool.
- [file] `tests/test_ask.py` — Lines 200–840 are unobserved; existing tests pin exact output strings (`[IN] prop-bfs`, `NO_BELIEFS_MSG`), so any citation policy decision likely needs matching coverage here.

## Beliefs

- `citation-shapes-are-prompt-conventions-only` — A literal codebase search for `[id]`/`[filename]` matches only the prompt rule at reasons/ask.py:289 and an incidental dict access at reasons/network.py:126; no code parses or validates either citation shape.
- `merged-ask-consumes-tms-ask-output` — reasons/ask.py:408 assigns `answer_tms = ask(...)`, so the merged-answer flow uses the TMS-only `ask` result (cited via `_CITE_RULE`) as a component of the final answer.
- `natural-flag-prevents-id-citations` — Passing `natural=True` swaps `_CITE_RULE_NATURAL` into all three ask prompts, and `_strip_belief_metadata` removes IDs and metadata lines from the belief context, suppressing `[id]` citations by both rule and context.
- `api-exposes-ask-to-langgraph` — reasons/api.py imports the ask module (line 4791) and `search_source_chunks` (line 4584), and CLAUDE.md designates api.py as the functional layer for CLI and LangGraph, making LangGraph a downstream consumer of ask output.
- `mcp-tools-resolve-node-ids-only` — The observed `mcp_server.py` tools `show` and `explain` accept only a `node_id` argument; no observed MCP tool resolves `[filename]` citations, leaving them unresolvable by current MCP consumers.
