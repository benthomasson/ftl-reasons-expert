---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Check whether bumps are batched with feature PRs or done in dedicated release commits, which determines how far out of sync `pyproject.toml` and `CHANGELOG.md` drift.

## How the version bump and changelog update relate

The observations show a **large, silent drift** between the two version sources, and the surrounding evidence (docs + CI) suggests there is **no enforced coupling** — i.e. bumps in `pyproject.toml` are not gated by the `CHANGELOG.md` update, and vice versa.

### What the observations directly show

- **`pyproject.toml` line 6** declares `version = "0.59.0"`.
- **`CHANGELOG.md` line 8** — the newest heading — is `## [0.18.0] - 2026-04-25`.
- That is a **41-minor-version gap** between the declared package version and the newest documented release.

### Why this points to *batched / decoupled* bumps rather than disciplined releases

**1. There is no release guidance in `CONTRIBUTING.md`.**
The file has 44 lines covering "Setting up", "Running tests", "Submitting changes", "Reporting bugs", and "Code of Conduct". Nowhere does it say "bump the version", "update the changelog", or "tag the release". A project that *required* a bump + changelog entry per feature PR would almost certainly document that in the contributing guide. The absence is telling.

**2. There is no release automation in CI.**
`.github/workflows/` contains only `tests.yml`. The pattern search over workflows for `release|version|bump|CHANGELOG|changelog|pyproject|tag` returned **0 matches**. So no workflow verifies that a bump lands alongside a changelog entry, and no workflow publishes a tagged release. This means nothing is stopping `pyproject.toml` from being edited on its own.

**3. The changelog itself shows evidence of retrospective batching.**
Look at the `[0.10.0]` entry:
- `--exhaust` flag on `derive` is annotated *"(0.9.0)"*
- Topic filter / budget / random sampling is annotated *"(0.8.0)"*

Yet there are **no `[0.8.0]` or `[0.9.0]` headings** in the file. Similarly `[0.11.0]` is skipped entirely between `[0.12.0]` and `[0.10.0]`. So the changelog is being written in **batches spanning multiple version numbers** — exactly the behavior you'd expect from a project that bumps `pyproject.toml` freely (once per feature) but only writes changelog entries in larger release swaths.

### What this means for drift

Given (a) `pyproject.toml` at `0.59.0`, (b) `CHANGELOG.md` at `0.18.0`, (c) no release checklist, and (d) no CI sync check, the most likely interpretation is one of:

- **Version bumps ride along with feature PRs** (each feature bumps `pyproject.toml` in its own commit), while changelog entries are written later, infrequently, and in batches — which is how you accumulate 41 undocumented versions.
- Or the changelog is effectively **abandoned** as a per-release artifact while the package version keeps moving.

Either way, the answer to the question "are bumps batched with feature PRs or dedicated release commits?" is: **the observable behavior is consistent with bumps being batched into feature work without corresponding changelog updates** — i.e. the changelog is *not* a required part of the bump, and drift is unbounded and uncontrolled.

### What is missing that would nail it down

The observations do **not** include git history or tags, so we can't literally inspect whether a bump commit is titled `chore: bump to 0.59.0` (dedicated release commit) or is buried inside a feature commit. To confirm, we'd need:

- `git log --oneline -- pyproject.toml` — to see whether version lines are touched by standalone commits or feature commits.
- `git log --oneline -- CHANGELOG.md` — to see the cadence of changelog edits.
- `git tag -l` / `git describe` — to know which versions are actually released.

## Topics to Explore

- [general] `git-log-pyproject` — Run `git log --oneline -- pyproject.toml` to determine whether version bumps arrive as dedicated `bump x.y.z` commits or are folded into feature commits.
- [general] `git-log-changelog` — Run `git log --oneline -- CHANGELOG.md` to see whether changelog edits are batched at release time or happen per-feature.
- [file] `CHANGELOG.md` — Inspect the skipped headings (`0.11.0`, `0.9.0`, `0.8.0`) to confirm the "batched/changelog-neglected" pattern and date the entries against actual tag history.
- [general] `git-tag-convention` — Use `git tag -l` and `git describe --tags` to see which of the 0.1.0–0.59.0 versions actually correspond to releases and how they line up with changelog headings.
- [file] `.github/workflows/tests.yml` — Confirm there is no version-sync or publish step that would gate a bump on a changelog entry.

## Beliefs

- `pyproject-version-drifts-ahead-of-changelog` — `pyproject.toml` declares `0.59.0` while the newest `CHANGELOG.md` heading is `0.18.0`, a 41-minor-version gap.
- `contributing-md-lacks-release-guidance` — `CONTRIBUTING.md` contains no section on version bumping, changelog updates, tagging, or release process.
- `no-release-automation-workflow` — `.github/workflows/` contains only `tests.yml`; no workflow references `release`, `version`, `bump`, `CHANGELOG`, `pyproject`, or `tag`.
- `changelog-batches-skipped-versions` — The `[0.10.0]` entry retroactively documents `0.8.0` and `0.9.0` features, and `[0.11.0]` has no heading, showing batched changelog authoring.
- `version-bumps-decoupled-from-changelog` — The declared package version and the changelog heading are edited independently, with no CI or documented process enforcing sync.
