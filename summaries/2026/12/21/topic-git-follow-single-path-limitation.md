---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Why `--follow` cannot be combined with multiple pathspecs, and how that breaks the "across both files + renames" claim.

# `--follow` × multiple pathspecs: the constraint is real — but it isn't in this codebase

Before the *why*, a flag on the *whether*. I went to ground this explanation in the observations, and the premise doesn't hold up: **this repository contains no file-history feature, no `--follow` invocation, and no "across both" claim.** What I can do is (a) show you the absence, (b) explain the underlying git constraint — which is real and is exactly why any such claim would break, wherever it was made — and (c) tell you what evidence we'd need to make this a codebase question instead of a git question.

## What the observations actually show

| What the question presupposes | Grep result |
|---|---|
| A `--follow` flag in code | **0 matches** |
| The "across both" claim text | **0 matches** |
| `git log` invocations | **0 matches** |
| `pathspec` handling | **0 matches** |
| Rename handling | **0 matches** |

The only "follow" hits anywhere are prose false positives:

- `.claude/skills/reasons/SKILL.md:175` — `reasons add conclusion-1 "What follows from both" --sl observation-1,observation-2`. This is a TMS example: a conclusion node justified by two antecedents. It's the **only place in the repo where "follow" and "both" co-occur**, and it's about logical consequence, not file history. If someone half-remembered "a claim about follow… across both…" from this repo, this line is almost certainly the red herring.
- `CODE_OF_CONDUCT.md:71` and `CONTRIBUTING.md:43` — ordinary English ("Community leaders *will follow* these…", "This project *follows* the…").

And this checks out against `CLAUDE.md` (99 lines, read in full): the project is a Doyle-style truth-maintenance system — SQLite persistence, IN/OUT propagation, Merkle hashes. The only "renamed" in the docs is the note that the *tool itself* was renamed from "rms" to "reasons" (a naming ablation, not file renames). So: **the "across both files + renames" claim has no source in the current tree.**

## The git constraint: why `--follow` is single-pathspec by construction

This part is real, so let's do it properly. `--follow` is not a query-time filter — it's a **stateful rewrite loop inside the log walker**:

1. `git log --follow path` walks commits, pruning each commit's diff to the current pathspec.
2. When the walk reaches a commit where the file *appears* (exists in the commit, absent from its first parent), that looks like an addition — unless it was a rename.
3. At that boundary, git drops the path filter, runs **rename detection over the full parent↔commit tree diff**, and looks for a rename pair whose *destination* is the followed file.
4. If found, it **rewrites the pathspec** to the pre-rename path and continues the walk under the old name.

This lives in `try_to_follow_renames()` in git's `revision.c`, and it bails unless **exactly one** pathspec is active. Current git enforces this up front — `git log --follow a b` fails with `fatal: --follow requires exactly one pathspec` — while older versions silently degraded to a rename-blind multi-path log. The man page states the contract plainly: *"Continue listing the history of a file beyond a rename (only works for a single file)."*

Three reasons this is structural, not incidental:

- **One piece of state.** The follow machinery's entire state is "the current name of the file," implemented by wholesale replacing a one-element pathspec at each rename boundary. N files would need N independent current names, each hitting rename boundaries at *different commits*. The code does a `free_pathspec` + re-parse of a singleton; there is no per-entry mutation model.
- **Rename *matching* becomes ambiguous.** Per-commit rename detection handles multiple renames fine (`git diff -M` does it constantly) — that's not the blocker. The blocker is *chaining*: with several followed files, one commit could rename two of them, or cross-rename A→B while you're also following B, and content-similarity heuristics can't always say which old path continues which followed history. The single-file case sidesteps this — exactly one candidate destination.
- **History simplification has no per-path model.** `--follow` interacts with TREESAME pruning (which commits count as "empty," which parent to descend at merges). Rewriting one pathspec at one well-defined boundary is tractable; rewriting a *subset* of a pathspec set, at per-file boundaries, would change parent selection per path — the walker can't express that. (It already cheats at merges: first parent only.)

So the feature matrix is:

| Invocation | Multiple paths? | Rename chaining? |
|---|---|---|
| `git log -- p1 p2` | ✅ | ❌ |
| `git log --follow p1` | ❌ | ✅ |
| `git log --follow p1 p2` | ❌ rejected/degraded | ❌ |

## How that breaks the "across both files + renames" claim

If a tool or doc claims a single history view spans "both files *and* renames," and the implementation is (or is imagined as) one `git log --follow p1 p2`:

1. **Git refuses or silently degrades.** Either the command dies, or you get a rename-blind two-path log. In neither case do you get what was claimed.
2. **The only real workaround changes the semantics.** Run N separate single-path `--follow` walks and merge client-side — but that's a *union of independent per-file histories*, not one history across two files. Rename events in A's chain say nothing about B; interleaving two commit streams can misrepresent relative ordering; each chain is already first-parent-approximated at merges.
3. **The claim is therefore category-confused.** "Multiple files" and "rename chaining" place competing demands on the same mechanism — the pathspec set, which is the unit of history simplification and which `--follow` works by *mutating*. A claim that one invocation satisfies both is either describing the client-side merge (and should say so) or is simply false.

## What's missing to ground this in the repo

- **The source of the claim.** "across both" has 0 matches in the tree. Was it said in a PR description, a chat, a deleted README, or a commit message? `git log -S'across both' --all` would settle it.
- **Any git-invoking code.** No `git log`, no subprocess-to-git, no pathspec logic exists. The nearest in-repo analog is `reasons/check_stale.py` (source-hash staleness detection) — but that's content-hash comparison of *current* files against stored hashes, keyed by path, with zero rename handling. A renamed source would presumably become unresolvable, not tracked.
- **The actual invocation or tool** that supposedly produced "both files + renames" output.

## Topics to Explore

- [general] `git-follow-internals` — Read `try_to_follow_renames()` in git's `revision.c` to see the single-pathspec guard and the wholesale pathspec rewrite that makes N-file following structurally hard.
- [file] `.claude/skills/reasons/SKILL.md` — The only doc where "follows" and "both" co-occur (line 175); confirm it's purely TMS semantics (a conclusion node with two SL antecedents) and that no file-history claim hides elsewhere in the file.
- [diff] `git log -S'--follow' --all` — Pickaxe the full history for deleted code, docs, or commit messages containing the `--follow` invocation, since the working tree has none.
- [file] `reasons/check_stale.py` — The nearest in-repo analog: sources are hashed by path for staleness detection, and with zero rename handling a renamed source presumably becomes unresolvable rather than tracked.
- [general] `multi-file-rename-history-strategies` — Compare the real options: N separate `--follow` runs merged client-side, `git log --full-history --find-renames -- p1 p2` (per-commit detection, no chaining), or building a per-file rename graph yourself.

## Beliefs

- `reasons-has-no-git-integration` — Greps for `git log`, `pathspec`, `rename`, and `--follow` in code each return exactly 0 matches, so the working tree contains no file-history or rename-tracking feature.
- `across-both-claim-absent-from-repo` — The phrase "across both" occurs nowhere in the repository, so the "across both files + renames" claim has no in-tree source.
- `follow-doc-matches-are-prose-not-flags` — The only "follow" hits in docs (`CODE_OF_CONDUCT.md:71`, `CONTRIBUTING.md:43`, `.claude/skills/reasons/SKILL.md:175`) are natural-language prose or a TMS CLI example; none reference a git flag.
- `git-follow-requires-exactly-one-pathspec` — `git log --follow` chains renames only for a single path; current git rejects the flag outright when the pathspec count is not exactly one.
- `git-follow-implements-single-pathspec-rewrite` — `--follow` is implemented as a per-commit rewrite of a one-element pathspec (`try_to_follow_renames()` in git's `revision.c`), which structurally limits it to following one file's rename chain.
