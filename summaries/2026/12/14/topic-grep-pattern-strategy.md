---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: The regexes used were anchored (`^def ...`) and narrow; an unanchored search for `premise` alone would confirm whether the vocabulary exists anywhere in the tree.

## What the observation is really saying

The two anchored regexes tell you **where `premise` shows up as a name in a `def` line**, not whether the concept is used. They are useful for enumerating API surface, but they are deliberately narrow.

### What the anchored regexes actually cover

- `^def .*premise` — **27 matches**. All module-level function definitions containing `premise`/`premises` on the same line as `def`. Examples:
  - `reasons/mcp_server.py:101` — `def list_beliefs(status..., premises_only: bool = False, ...)`
  - `reasons/repair.py:181` — `def find_matching_premises(...)`
  - `reasons/repair_premises.py:53`, `:129` — `format_premise_for_repair`, `repair_premises`
  - `reasons/review_premises.py:64, :86, :128`
  - `reasons/api.py:1187, :5046, :5163`
  - `reasons/cli.py:35, :689, :2915, :3027`
- `^\s+def .*premise` — **91 matches**. Indented `def`s (class methods and pytest test functions). Examples:
  - `reasons/network.py:660` — `def convert_to_premise(self, node_id: str) -> dict:`
  - `reasons/pg.py:1168, :1533, :3375`
  - Many `tests/test_*.py` functions like `tests/test_backtracking.py:18` (`test_premise_traces_to_itself`).

Both patterns require `premise` to be **on the `def` line**. They miss anything where `premise` appears inside a function body, a comment, a docstring, a parameter used at a call site, a dict key, or a module path.

### What those anchored searches miss

The unanchored `premise` search (`total_count: 1210`) shows the vocabulary used in ways the `def` regexes can never see. From the sample of matches:

- **Comments and docstrings**
  - `reasons/__init__.py:31` — `A premise has no justifications and is IN by default.`
  - `reasons/derive.py:32, :37, :150` — base premises / `# Skip the :active premise nodes`.
  - `reasons/import_agent.py:4, :9, :533, :540` — docstrings describing `agent:active` premise behavior.
- **Parameter names on functions whose `def` line the anchored search already matched, but whose bodies only reference `premise` elsewhere**
  - `reasons/derive.py:440, :480, :483, :499` — `premises_only=…` parameter usage inside `build_prompt`-style code (the def line itself in `reasons/derive.py` isn't a `def .*premise` hit).
- **Local variables and dict keys**
  - `reasons/export_card.py:56, :57` — `premises = sum(...)`, `derived = total - premises`.
  - `reasons/import_agent.py:48, :56, :67, :266, :327, :339, :507` — `created_premise` returned from `_ensure_agent_nodes` (whose `def` line does not contain `premise`).
- **Parameter in the function signature** — `reasons/mcp_server.py:101` (`premises_only`) is the only one where the anchored search overlaps the unanchored hit.
- **Markdown docs** — `premise_in_markdown_docs` shows 45 hits across `.claude/skills/reasons/SKILL.md`, `CHANGELOG.md`, `CLAUDE.md`, and `README.md`. Anchored regexes never look at these files.
- **Module paths** — `reasons_lib/repair_premises.py` is a 1-line shim (`from reasons.repair_premises import *`), so the vocabulary is also encoded in package paths and imports.

So: **1210 unanchored hits vs 27 top-level `def` hits** means the anchored search captures roughly 2% of the vocabulary surface. The anchored hits answer "what functions are named after this concept," but not "does the codebase talk about this concept."

### Caveats about the observations themselves

- The `unanchored_premise_in_python_tree.matches` list is a **sample** (30 shown) of `total_count: 1210`. The 1210 also includes comment/doc noise, so the number overstates API-level usage — but it is still the right signal for "does the word `premise` exist anywhere in the tree."
- The `premise_in_tests` entry reports `matches: [], total_count: 0`. That is **inconsistent with the indented-def results**, which contain many test functions like `tests/test_backtracking.py:18`, `tests/test_any_mode.py:50`, and `tests/test_import_agent.py:65`. The observations do not state the path or config for that search, so treat the 0 as an artifact (wrong pattern or wrong path) rather than a real finding.
- `read_reasons_repair_premises.content` starts mid-file (no module docstring opening), indicating the snippet is truncated — it does not affect the regex argument, only the specific line references inside it.

### The takeaway

The anchored `^def .*premise` searches are a **narrow structural probe** (function naming) and the unanchored `premise` search is an **existence probe** (is the concept part of the codebase at all). Using only the anchored regexes produces a plausible-looking but wrong conclusion like "this feature only exists in a handful of files" — the unanchored search shows it is pervasive across implementation, tests, docs, and even re-export shims.

## Topics to Explore

- [general] `unanchored-search-vs-anchored-search` — Practice on this repo: compare `total_count` for `^def .*premise` (27) vs `^def .*premises` vs bare `premise`; see how much surface each pattern exposes.
- [file] `reasons/import_agent.py` — `created_premise` is a returned value from `_ensure_agent_nodes` (`reasons/import_agent.py:266`), whose def line does not match `.*premise`; good example of behavior-level vocabulary invisible to anchored search.
- [file] `reasons/derive.py` — `premises_only` is used as a parameter at lines 440/480/483/499 but the containing functions aren't named after the concept; shows why a name-based probe under-counts.
- [file] `reasons_lib/repair_premises.py` — A 3-line re-export shim: the vocabulary lives in the package path even though the file body contains no logic of its own.
- [general] `test-scoped-search-anomaly` — Re-run the `premise_in_tests` search with an explicit path (`tests/`) and an unanchored pattern; the observed `total_count: 0` is inconsistent with `tests/test_backtracking.py:18` and `tests/test_any_mode.py:50`.

## Beliefs

- `premise-vocabulary-exists-in-comments-and-identifiers-not-just-defs` — The bare `premise` search returns 1210 matches vs 27 for `^def .*premise`, so most occurrences are comments, params, variables, and dict keys rather than function names.
- `premises-only-is-a-shared-filter-surface` — The identifier `premises_only` appears as a parameter in `reasons/mcp_server.py:101` and `reasons/pg.py:1168`, so it is a cross-layer filter option, not a one-module helper.
- `created-premise-is-returned-across-import-agent` — `_ensure_agent_nodes` in `reasons/import_agent.py` initializes `created_premise = False` (line 48), sets it to `True` (line 56), and returns it (line 67, then re-exposed at lines 327 and 507), which makes `created_premise` a public contract of that function.
- `premise-concept-spans-api-cli-and-mcp` — Top-level `def ...premise` hits exist in `reasons/api.py` (1187, 5046, 5163), `reasons/cli.py` (689, 2915, 3027), and `reasons/mcp_server.py` (101), so the concept is exposed through three separate entry points.
- `test-scoped-premise-search-is-inconsistent-with-anchored-results` — The `premise_in_tests` search returned 0 matches even though `^\s+def .*premise` lists multiple `tests/test_*.py` functions, so the test-scoped probe in the observations cannot be trusted as a real existence check.
