---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Verify Git’s documented exit status semantics for `--quiet` and `--exit-code`, especially the difference between `1` and `> 1`.

# Verifying Git's `--quiet` / `--exit-code` exit semantics against this codebase

## The documented contract

`git-diff(1)` documents the two options as:

- `--exit-code`: *"Make the program exit with codes similar to diff(1). That is, it exits with 1 if there were differences and 0 means no differences."*
- `--quiet`: *"Disable all output of the program. Implies `--exit-code`."*

So the two flags differ only in output behavior: `--exit-code` keeps the normal patch/stat output but changes the exit status; `--quiet` suppresses output, implies `--exit-code`, and lets git stop at the first difference (making it the canonical "did anything change?" probe). `--quiet --exit-code` together is redundant. Both share one exit contract:

| Status | Meaning | Nature |
|---|---|---|
| `0` | comparison ran; no differences | a *result* |
| `1` | comparison ran; differences found | a *result* — **not an error** |
| `> 1` | comparison never ran | an *error*: `129` = usage error (bad option/args), `128` = fatal error (bad revision, missing object, not a repository) |

The "codes similar to diff(1)" wording is the anchor: diff(1) exits 0 (same), 1 (different), 2 (trouble). Git documents 0 and 1 explicitly; "trouble" is handled by git's `die()`/usage machinery, which exits 128/129 — long-stable conventions rather than man-page promises per command. The structural guarantee is what matters: **because 1 is reserved for "differences found," every real failure exits strictly above 1.** That reservation *is* the 1-vs->1 distinction:

- `1` — the command's *answer* ("yes, there are differences")
- `> 1` — the command *failed to answer* (nothing can be concluded about the files)

## Why the distinction bites in code

```python
# WRONG: conflates "differences found" with "git broke"
if result.returncode != 0:
    mark_stale(...)          # exit 128 ("bad object") reported as staleness

# RIGHT: three-way discrimination
if result.returncode == 0:    pass                            # unchanged
elif result.returncode == 1:  mark_stale(...)                 # differences found
else:                         raise GitError(result.stderr)   # 128 / 129 / …
```

The same conflation happens with shell `if git diff --quiet; then …` (every nonzero status lands in the `else`) and with `subprocess.run(..., check=True)` (exit 1 raises `CalledProcessError`). Note `--quiet` only suppresses stdout; on a `> 1` failure the diagnostic still lands on stderr, which is what your error branch should surface. Also remember *which* diff is being probed: bare `git diff --quiet` compares worktree-vs-index, so "changed vs HEAD" requires `--quiet HEAD` — an exit code can't save you from comparing the wrong pair.

## What the observations establish about this repo

**(a) The repo never uses either flag.** `find_exit_code_flag_usage` and `find_quiet_flag_usage` both return **0 matches**. This is a strong negative: even argv-list invocations like `subprocess.run(["git", "diff", "--quiet", …])` would contain the literals `"--quiet"` / `"--exit-code"`, so *no* subprocess call anywhere passes them. Nothing in the code — or its tests, which mock `returncode` 0/1 generically (e.g. `tests/test_llm.py:80`) — currently depends on the 0/1/>1 contract.

**(b) The single "git diff" hit is a false positive.** `find_git_diff_invocations` reports `reasons/check_stale.py:215`, but the text is the `check_stale` docstring phrase "…for an older pin `--git` differs from the hash…" — "git differs" merely contains "git diff", and `--git` refers to the module's `git_aware` CLI option. Caveat: the *text* search "git diff" cannot see argv-list calls (`["git", "diff", "--name-only", …]`), so a `git diff` without those flags could exist unseen — but per (a) it could not carry `--quiet`/`--exit-code` without appearing in the flag searches.

**(c) Git is used, and its exit codes are consumed — just not via `git diff`.** The git-aware path described in the `check_stale` docstring reads pinned text via `git show` (`git_pinned_lines_hash`), fetches the newest commit SHA (`get_file_commit_sha`), and probes change-since-`pinned_sha` (`file_changed_since`). Those helpers live beyond the 300 lines returned of 765 and own the returncode checks at **411, 430, 441, 521, 553**. Every visible check is two-state:

- `reasons/check_stale.py:411` — `if result.returncode == 0 and result.stdout.strip():` — the *signal is stdout*, not the exit code, which is immune to the 1-vs->1 trap by construction.
- `reasons/check_stale.py:430, 441, 521, 553` — `if result.returncode != 0:` — nonzero = error. For plumbing like `git show`/`git log` (0 = success with the answer on stdout; 128/129 = failure), binary is the *correct* contract. It would only become wrong if someone "simplified" a helper into `git diff --quiet`.

**Verification result for the current code: no `!= 0` check in `check_stale.py` can ever observe a "meaningful 1", because no command is invoked with `--quiet`/`--exit-code`. The tri-state trap is latent, not live.**

**(d) The repo's own exit convention is binary.** All 30 listed `sys.exit` calls in `reasons/cli.py` (lines 32–694) use status 1, and `README.md:189` documents `reasons check-quotes` as "exits 1". There is no repo-level analogue of git's "1 = noteworthy condition, >1 = error" split — if `check-stale` ever wanted to distinguish "stale nodes found" (1) from "tooling error" (>1), nothing observed in `cli.py` does that yet.

**(e) A useful contrast.** `reasons/llm.py:310` uses the same `result.returncode != 0` pattern against a different child (the `llm` CLI), where it is right because *that* child's contract is binary. The implicit rule — match your returncode check to the child's exit-status contract — is exactly the rule `git diff --quiet` breaks.

**(f) Errors are already treated as soft fallbacks.** Per the comment in the git-aware branch ("git error, binary or non-UTF-8 text, range past the end: the whole file decides below, as before"), a failed git lookup degrades to whole-file SHA-256 comparison rather than surfacing. If a future refactor introduced `git diff --quiet` with a `!= 0` check under this same philosophy, exit 1 ("changed") and exit 128 ("bad object") would collapse into one branch — the exact staleness-vs-error conflation the fallback is meant to avoid.

## Verdict and gaps

**Verified:** the codebase does not rely on `--quiet`/`--exit-code` semantics anywhere; its visible git handling is binary against commands with binary contracts; its own CLI uses a flat exit-1 convention (also true in CI: `find_git_usage_in_ci_workflows` found no `git diff` usage).

**Insufficient observations to finish the job:**

1. **`reasons/check_stale.py` lines 300–765 are unread.** We don't know which subcommands/arguments `git_pinned_lines_hash`, `get_file_commit_sha`, and `file_changed_since` run, which function owns each returncode check (411? 430? …), or what `file_changed_since` returns when git itself errors — True (assume changed), False (assume fresh), or None (fallback). Each has different staleness semantics.
2. **Match lists are truncated:** 30 of a reported 84 `returncode` matches and 30 of a reported 85 `sys.exit` matches are shown; unobserved occurrences (e.g., a `returncode == 1` or `> 1` check) could change the conclusions.
3. **"Documented" must be pinned to a version.** The repo carries no git documentation (the only "exit" doc hit is `README.md:189`). Verify against the installed git: `git diff --help` for the option texts, `man git`'s EXIT STATUS section for the general rule, and empirical probes:

```bash
git diff --quiet; echo $?                 # 0 unchanged / 1 changed
git diff --quiet --bogus; echo $?         # 129 (usage)
git -C /tmp diff --quiet; echo $?         # 128 (not a repository)
git diff --quiet $BAD_SHA; echo $?        # 128 (bad revision)
```

## Topics to Explore

- [file] `reasons/check_stale.py` — Lines 300–765 (unread) contain the git helpers `git_pinned_lines_hash`, `get_file_commit_sha`, and `file_changed_since` that own the returncode checks at 411–553; reading them is required to finish this verification.
- [function] `reasons/check_stale.py:file_changed_since` — The natural home for a `git diff --quiet`-style change probe; confirm which subcommand it runs and whether a git error is reported as "changed", "fresh", or a fallback (the docstring says the whole file decides).
- [general] `git-exit-status-conventions` — The documented 0/1/>1 contract for `--exit-code`/`--quiet` plus the convention-level die→128 and usage→129 behaviors; probe the installed git version, since the repo bundles no git docs.
- [file] `reasons/cli.py` — The repo's flat exit-1 convention (30 listed `sys.exit(1)` sites, lines 32–694); decide whether commands like `check-stale` should adopt a git-style tri-state (1 = findings, >1 = error).
- [general] `subprocess-exit-contract-matching` — Compare the child-specific exit contracts consumed here (`git show`/`git log` are 0-or-128/129 at check_stale.py:411–553; `llm` is binary at llm.py:310) and codify when `!= 0` is safe versus when a three-way 0/1/>1 branch is required.

## Beliefs

- `repo-never-passes-quiet-or-exit-code` — Repo-wide searches for `--quiet` and `--exit-code` return zero matches, so no subprocess invocation in the codebase relies on git's 0/1/>1 diff exit contract.
- `git-diff-search-hit-is-docstring-false-positive` — The only "git diff" match (reasons/check_stale.py:215) is the docstring phrase "…--git differs from the hash…", referring to the module's `--git` option, not a git command.
- `check-stale-returncode-checks-are-binary` — Every observed returncode test in reasons/check_stale.py (lines 411, 430, 441, 521, 553) treats git results as 0-or-nonzero; the module nowhere distinguishes exit 1 from exits above 1.
- `cli-signals-failure-with-exit-one-only` — All 30 listed `sys.exit` calls in reasons/cli.py use status 1, and README.md:189 documents `reasons check-quotes` as "exits 1"; the repo's observed CLI convention has no git-style 1-vs->1 distinction.
- `git-error-falls-back-to-whole-file-hash` — In check_stale's git-aware path, a failed git lookup (bad SHA, binary/non-UTF-8 content, short range) degrades to whole-file hashing instead of surfacing an error, per the in-branch comment "the whole file decides below, as before."
