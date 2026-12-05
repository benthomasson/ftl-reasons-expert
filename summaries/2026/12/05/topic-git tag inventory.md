---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Run `git tag -l` and `git show-ref --tags` to confirm the `.git/refs/tags/` directory is truly empty and `packed-refs` has no hidden tag lines beyond the 108 returned.

## What the observations show

The actual outputs of `git tag -l` and `git show-ref --tags` are **not included** in the observations, so the Git-level confirmation is incomplete. The current evidence is as follows:

- `list_refs_tags` reports `.git/refs/tags` with `entries: []` and `total_entries: 0`. That confirms there are no **loose** tag refs under `.git/refs/tags/`.
- `read_packed_refs` reports `total_lines: 109`, but only `lines_returned: 108`. The returned lines are all `refs/remotes/origin/*` refs, and `grep_tag_refs_in_packed` reports zero matches for `refs/tags/`.
- Because one line from `.git/packed-refs` was not returned, the observation does **not** by itself prove that the full file has no hidden tag line. The unobserved line is likely line 109, assuming the excerpt is lines 1–108. If `grep_tag_refs_in_packed` was run against the entire `.git/packed-refs` file, that would be stronger evidence, but the observation does not state the grep scope.
- `tests/test_access_tags.py` lines 1–200 are unrelated to this Git check. They test application-level `access_tags` metadata via `api.add_node(..., access_tags=[...])`, not Git tags. The `grep_108_context` result is also irrelevant.

So the current state is consistent with “no tags exist,” but not fully confirmed without running the two Git commands or inspecting the full `packed-refs` file.

## How to confirm

Run:

```bash
git tag -l
git show-ref --tags
```

Interpretation:

- `git tag -l` prints one tag name per line. Empty output means no tags are visible through Git’s ref storage.
- `git show-ref --tags` prints `<sha> refs/tags/<name>` for each tag. Empty output means no `refs/tags/*` refs exist. Note that `git show-ref --tags` may exit with status `1` when no refs match, which is normal for “no tags.”
- To inspect `packed-refs` directly, run:

```bash
wc -l .git/packed-refs
nl -ba .git/packed-refs | sed -n '1,5p;105,115p'
grep -n 'refs/tags/' .git/packed-refs
```

If both Git commands produce no output and `grep -n 'refs/tags/' .git/packed-refs` returns no matches, then there are no loose or packed tag refs.

## Topics to Explore

- [general] `git-ref-storage` — How Git resolves refs from loose files under `.git/refs/` and from `.git/packed-refs`.
- [general] `packed-refs-format` — Why `.git/packed-refs` can contain a header line, peeled tag lines, and ref lines, and why line counts matter here.
- [file] `.git/packed-refs` — Inspect the full 109-line file, especially the unreturned line, for any `refs/tags/` entries.
- [general] `git-tag-vs-access-tags` — Distinguish Git tags from the application-level `access_tags` metadata tested in `tests/test_access_tags.py`.
- [general] `show-ref-exit-status` — Understand why `git show-ref --tags` can exit with status `1` when there are no matching refs.

## Beliefs

- `refs-tags-directory-is-empty` — `list_refs_tags` reports zero entries under `.git/refs/tags`.
- `packed-refs-excerpt-contains-no-tag-refs` — The 108 returned lines from `.git/packed-refs` contain only `refs/remotes/origin/*` lines and no `refs/tags/` lines.
- `packed-refs-has-one-unreturned-line` — `read_packed_refs` reports `total_lines: 109` but `lines_returned: 108`, so one line was not observed.
- `access-tags-tests-do-not-test-git-tags` — `tests/test_access_tags.py` lines 1–200 exercise application `access_tags` metadata, not Git refs.
- `git-command-outputs-missing` — The observations do not include actual `git tag -l` or `git show-ref --tags` output or exit status.
