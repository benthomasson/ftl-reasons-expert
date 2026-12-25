---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: The unobserved include/exclude globs and regex-flag handling of whatever tool ran `(?i)nogood`; the actual root cause lives here.

## What ran `(?i)nogood` — and why its configuration, not this codebase, is the root cause

The short version: every anomaly in these observations — 664 `nogood` hits including raw `.git` metadata, plus three probes that returned zero where ordinary regex semantics would expect hits — is explained by the include/exclude scope and regex dialect of the tool that executed `(?i)nogood`. None of that configuration exists anywhere in the repo, which is precisely why it remains unobserved, and why it is the actual root cause of the confusing evidence.

### The pattern exists only at invocation time

The probe `find_inline_regex_flag_usage` searched for `\(\?i` (the literal `(?i`) and returned **0 matches** across the entire searched tree — including `.git` internals and `.claude/`. So no file anywhere contains the byte sequence `(?i`. The pattern `(?i)nogood` was a command-line or agent-tool invocation, and its meaning depends entirely on the engine that received it:

- **ripgrep / Rust regex / PCRE / Python `re`-style engines**: `(?i)` is an inline case-insensitivity flag; the query becomes a case-insensitive search for `nogood`.
- **Plain POSIX `grep`, or any substring-matching tool**: `(?i)` is literal junk; the query matches only the literal string `(?i)nogood`, which — per the zero-result probe above — matches nothing in this tree.

The repo cannot distinguish these cases, and neither can the displayed sample: all ~31 shown matches contain lowercase `nogood`, so none of them *requires* the flag to match. Even the effect of `(?i)` is unobservable here. Note also that `pyproject.toml` contains no tool configuration — only `[tool.setuptools]` and `[tool.pytest.ini_options]` — so nothing pins the tool's behavior from the repo side. We can't even rule out the repo's own CLI: `CHANGELOG.md:137` lists a `search` verb among `reasons`' commands, and the zero hits for `re\.compile|re\.search|IGNORECASE` suggest that if it executed the pattern, it did so as a literal substring.

### The repo contains none of its own filtering machinery

Three probes came back empty, and together they establish that all pattern/filter semantics live outside the codebase:

- `find_glob_and_filter_handling` (`include|exclude|glob|fnmatch`): **0 matches**
- `find_regex_flag_handling` (`re\.compile|re\.search|IGNORECASE`): **0 matches**
- `find_inline_regex_flag_usage` (`\(\?i`): **0 matches**

This fits the project's nature: `ftl-reasons` (pyproject description: "automatic belief retraction and dependency-directed backtracking") uses "nogood" as an ATMS-style domain concept — `reasons nogood node-a node-b` records a contradiction (`SKILL.md:98-99`), IDs are content-based (`nogood-a-b`, duplicates get `-2`, per `tests/test_nogood_id.py`), and compaction prioritizes nogoods as "never dropped" (`reasons/compact.py:80-91`, `SKILL.md:162`). It is belief-network logic, not text-search logic.

### The result set leaks the tool's exclude set

The `nogood` search hit:

- `.git/packed-refs:28,43-45` — branch names `feature/nogood-proposals-and-tags`, `fix/issue-26-nogood-ids-assume-append-only-list-delet`, `fix/issue-26-nogood-persisted-counter`, `fix/port-nogood-fixes-from-reasonsforge`
- `.git/FETCH_HEAD:29,45-47,100` — the same branches plus `port-stats-list-nogoods`
- `.claude/skills/reasons/SKILL.md` — a hidden directory

Any ripgrep-style default run would never traverse `.git` or `.claude` (hidden-file skipping is core behavior, independent of `.gitignore`). So the tool ran with something equivalent to `--hidden`, and possibly `--no-ignore`: 664 total matches far exceeds the visible tracked-file hits in `CHANGELOG.md`, `CLAUDE.md`, `SKILL.md`, and `reasons/compact.py`. The gitignored workflow artifacts (`entries/`, `logs/`, `reviews`, `beliefs.md`, `proposed-beliefs.md`) are prime candidates for the 633 unshown matches — but whether gitignore was respected is unobservable from the sample.

This is the noise mechanism: the maintainer's own branch names encode the history of nogood work (issue-26 ID fixes, a persisted counter), so VCS *metadata* talks about "nogood" as much as the code does. A tool that doesn't exclude `.git` surfaces development history as if it were content, and `(?i)` broadens it further (e.g., sentence-initial "Nogood" in `CHANGELOG.md:17`).

### The contradiction that localizes the root cause

Here is the sharpest evidence that the tool — not the code — is the cause. `CHANGELOG.md:17` reads: "Nogood filtering in exports: nogoods referencing restricted nodes are **excluded**." If `find_glob_and_filter_handling` ran `include|exclude|glob|fnmatch` as ordinary regex alternation over the same scope that produced the `nogood` hits (which demonstrably included `CHANGELOG.md`), it must have matched line 17 via the `exclude` alternative. It returned 0. Therefore at least one of the following holds, and every option is a fact about the harness, not about ftl-reasons:

1. Patterns are matched literally (no `|` alternation) — in which case `(?i)` was also literal and the `(?i)nogood` run silently returned nothing.
2. Matches are word-bounded, so "exclude" ≠ "excluded".
3. Each probe had its own include/exclude globs (e.g., code-only scope for the filter probes, all-files for `nogood`).
4. Different tools ran different probes.

The most likely home for that configuration is invisible by design: `.gitignore` excludes `.sdlc-loop/`, `.code-expert/`, `logs/`, and `entries/` — the working directories of an agentic dev loop. The harness's invocation history and glob settings almost certainly live there, which is why every probe from inside the tree comes back "unobserved."

### What the observations cannot tell us

They are insufficient to identify the tool or its flags. Missing:

- The tool's identity and invocation string (ripgrep wrapper? `grep -r`? a Python `search_files` harness tool?) — the single datum that would resolve flag-vs-literal handling of `(?i)`.
- The full 664-match list, to test whether gitignored paths (`entries/`, `logs/`, `*.db`) were traversed.
- Confirmation that one tool ran all five probes.
- The output of the `(?i)nogood` run itself — we only see the plain-`nogood` results.
- The contents of `.sdlc-loop/` and `.code-expert/`.

If the point of running `(?i)nogood` was to find the real nogood logic, the signal is small and specific: `reasons/compact.py:50-91`, the `add_nogood` path exercised by `tests/test_nogood_id.py`, and the CLI documented at `SKILL.md:98-99`. The other ~600 hits are the tool's fault, not the code's.

## Topics to Explore

- [general] `harness-invocation-flags` — Reconstruct the search tool's dialect by running controlled probes (e.g., search `excluded` vs `exclude` vs `exclude*`) to distinguish literal, word-bounded, and regex-alternation matching.
- [file] `.sdlc-loop/` — Gitignored (`.gitignore` line 10) dev-loop artifacts; its logs/transcripts most plausibly contain the literal command line that ran `(?i)nogood`.
- [file] `.code-expert/` — The other ignored tool directory (`.gitignore` line 12); likely holds the include/exclude glob configuration invisible to any in-tree probe.
- [diff] `fix/issue-26-nogood-persisted-counter` — Branch head `e08b095a…` (`​.git/packed-refs:44`); diffing against main reveals the nogood-ID persistence fix and explains why "nogood" saturates branch metadata.
- [function] `reasons/network.py:add_nogood` — The actual nogood-creation path exercised throughout `tests/test_nogood_id.py`; the code the noisy search was presumably hunting for.

## Beliefs

- `nogood-search-traverses-git-dir` — The `nogood` result set includes matches from `.git/packed-refs` (lines 28, 43–45) and `.git/FETCH_HEAD` (lines 29, 45–47, 100), proving the executing tool did not exclude the `.git` directory that ripgrep-style defaults skip.
- `repo-lacks-regex-and-filter-machinery` — No file in the searched tree matches the literal `(?i`, the pattern `include|exclude|glob|fnmatch`, or `re\.compile|re\.search|IGNORECASE`, so all pattern semantics and file filtering for the `(?i)nogood` run must live outside the repo.
- `zero-filter-probe-contradicts-changelog` — `CHANGELOG.md:17` contains the substring "exclude" (in "excluded"), yet the `include|exclude|glob|fnmatch` probe returned 0 matches, so that probe used literal, word-bounded, or narrower-scope matching rather than plain regex alternation.
- `nogood-ids-are-content-based` — `Network.add_nogood(["b", "a"])` yields ID `nogood-a-b` from sorted node IDs, duplicates get a `-2` suffix, and imports preserve legacy numeric IDs like `nogood-005` (tests/test_nogood_id.py).
- `harness-config-lives-in-gitignored-dirs` — `.gitignore` excludes `.sdlc-loop/`, `.code-expert/`, `entries/`, `logs/`, and `reviews`, so the search harness's configuration and invocation transcripts cannot appear in any git-tracked probe.
