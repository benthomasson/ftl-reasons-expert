---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Search for any code that treats agent names ending in `-expert` specially; current observations show only example names, not source-prefix behavior.

# Search: Does any code treat agent names ending in `-expert` specially?

**Short answer: No.** The observations show that `-expert` appears only in docstrings, tests, comments, and a `.gitignore` entry — never as a condition in source logic. Every match is either an example agent name or a comment about historical behavior, not a branch that keys on the `-expert` suffix.

## What the grep evidence actually shows

### 1. No suffix check exists
- `grep_endswith_expert` (pattern `endswith\(.*expert|expert.*endswith`) returned **0 matches**. Nothing in the codebase tests whether an agent name ends with `-expert`.
- `grep_agent_name_endswith` returned exactly **1 match**, and it is unrelated: `reasons/api.py:256` — `if nid.endswith(":active") and node.metadata.get("role") == "agent_premise":`. That suffix test is on **node IDs** (`:active`), not on agent names, and it does not involve `-expert`.

### 2. `-expert` occurrences are examples, not branches
- `reasons/import_agent.py:14–17` — dictates/usage examples: `aap-expert`, `rhel-expert`. These are docstring samples, not logic.
- `reasons/hf.py:30` — docstring example showing `ddia-expert` resolves to `EEM-Hub/ddia-expert`. The resolution logic (per `tests/test_hf_default_org.py:40–52`) handles trailing slash and whitespace; `-expert` is treated as part of the normal repo name, not as a marker.
- `tests/test_export_card.py:56,59,237,239` — `project_name="my-expert"`, `k8s-ops-expert` — test fixtures exercising name-preservation, not suffix behavior.
- `.claude/skills/reasons/SKILL.md`, `README.md:105`, `.gitignore:12` (`.code-expert/`) — documentation/dot-dir entries.
- `reasons/check_stale.py:31` — docstring describing where source files live ("expert repos"), not a name test.

### 3. The one comment that *mentions* `-expert` behavior is archaeology, not logic
`reasons/derive.py:316`:
```python
# Group by prefix (original code-expert behavior)
```
The comment says the grouping logic *used to* be associated with a specific agent (the "code-expert" agent). The code it annotates groups by **node ID prefix** — which is applied to all agents uniformly. That is, the `-expert` suffix is a historical label on the origin story of the feature, not a runtime condition.

### 4. The actual prefix behavior is suffix-agnostic
`reasons/import_agent.py:_import_claims` constructs the namespace as:
```python
prefix = f"{agent_name}:"
```
and `_ensure_agent_nodes` builds `f"{agent_name}:active"` / `f"{agent_name}:inactive"`. There is **no branching** on the name's suffix — `aap-expert`, `rhel-expert`, `test-agent`, and `agent-a` all flow through the same code path. The tests confirm this: `tests/test_import_agent.py::test_import_agent_basic` asserts `result["prefix"] == "test-agent:"` for a name that does not end in `-expert`.

### 5. "Source prefix" is unrelated
`grep_source_prefix` matched only `reasons/check_stale.py:303`:
```python
return f"{prefix}{sha}/{source_path}"
```
This is a URL/path prefix assembled from a hash and a source path — not a function of the agent name and not influenced by `-expert`.

## Conclusion

The `-expert` convention is a **naming/cultural convention** (agents that encapsulate a codebase or domain are conventionally named `<something>-expert`), visible in docs, tests, and the `.gitignore` entry. There is no source-prefix behavior, branch point, or special configuration keyed on that suffix. Namespacing in `import_agent.py` and grouping in `derive.py` are generic across all agent names.

## Gaps in the observations

- The full body of `reasons/hf.py:resolve_repo_id` (only its docstring example was surfaced) — worth confirming there is no hidden suffix logic around the default-org substitution.
- `reasons/derive.py` lines surrounding 316 — the comment implies earlier grouping logic; the surrounding function would confirm grouping is purely prefix-based and not name-suffix-aware.
- `reasons/import_agent.py` lines 300–600 — only the first 300 lines were shown; the sync path (`sync-agent`) could in principle differ, though the shared `_import_claims` helper suggests otherwise.
- Any CLI arg parser or config loader that normalizes agent names — not covered by the `expert` grep, so a `grep` for `agent_name` normalization in `reasons/cli.py` (or similar) would close the loop.

## Topics to Explore

- [file] `reasons/derive.py` — Inspect the function containing the line 316 comment to confirm the grouping key is a node-ID prefix rather than an agent-name suffix
- [function] `reasons/hf.py:resolve_repo_id` — Confirm that `ddia-expert` → `EEM-Hub/ddia-expert` is generic default-org substitution and not `-expert`-triggered
- [function] `reasons/import_agent.py:_import_claims` — Verify the `prefix = f"{agent_name}:"` construction is the sole namespacing mechanism for all agents
- [file] `tests/test_import_agent.py` — Read the remaining ~199 lines to confirm no test exercises `-expert`-specific branching in the sync path
- [general] `agent-naming-convention` — Where the `<domain>-expert` convention is documented (SKILL.md, README) and whether any tooling enforces it

## Beliefs

- `agent-namespace-prefix-is-suffix-agnostic` — `_import_claims` in `reasons/import_agent.py` builds namespaces as `f"{agent_name}:"` with no branching on whether the name ends in `-expert`.
- `no-endswith-expert-check-exists` — A grep for `endswith(...expert)` across the repo returns zero matches; no source file keys on the `-expert` suffix.
- `agent-premise-detection-tests-node-id-suffix` — The only agent-context `endswith` check is `reasons/api.py:256`, which tests `nid.endswith(":active")`, not the agent name.
- `derive-prefix-grouping-is-generic` — Grouping in `reasons/derive.py` operates on node-ID prefixes for all agents; the line-316 comment only records that this behavior was historically called "code-expert behavior".
- `hf-repo-resolution-treats-expert-as-ordinary-name` — `resolve_repo_id` in `reasons/hf.py` handles whitespace and trailing slashes but treats `-expert` as a normal substring, as shown by `tests/test_hf_default_org.py:40–52`.
