---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Topic: Determines whether public-repo free usage or private-repo included minutes apply.

# Explanation: "Determines whether public-repo free usage or private-repo included minutes apply"

## What the statement describes (the domain concept)

This sentence describes a **billing-branch decision point** in the GitHub Actions pricing model. The rule it encodes:

- **Public repositories**: GitHub Actions usage on standard GitHub-hosted runners is **free and unmetered** (subject only to concurrency and fair-use limits).
- **Private repositories**: usage draws down a monthly **included-minutes quota** (e.g., ~2,000 min/month on a Free plan). Once exhausted, overage is billed per-minute, with OS multipliers applied (Linux 1×, Windows 2×, macOS 10×).

So code that "determines which applies" would need to (1) inspect repository visibility — e.g., `repository.private`, `repository.visibility == 'public'`, or an API call to `GET /repos/{owner}/{repo}` — and (2) branch on it: an unmetered/free path vs. a metered path that counts minutes against the included allotment.

## What the observations actually show: **the logic isn't here**

Every terminology search came back empty:

| Search | Pattern | Matches |
|---|---|---|
| Included-minutes phrase | `included minutes` | **0** |
| Public-repo mentions | `public.{0,4}repo` | **0** |
| Billing/quota terms | `billing\|quota\|free usage\|free tier` | **0** |
| Repo-visibility checks | `visibility\|repository.private\|repository.public` | **0** |

The only structural facts we have are:

- `.github/workflows/` contains exactly **one** file: `tests.yml`
- `.claude/skills/` contains exactly **one** skill: `reasons/SKILL.md`

**Conclusion: the observations are insufficient to explain this statement from the codebase.** No function, file, or line in the searched scope references included minutes, public repos, billing/quota/free-tier terms, or any repository-visibility check. The determination logic the sentence describes is not present in anything the observations captured.

## Why it might not have been found (gaps to consider)

1. **Search-pattern blind spots.** The patterns miss plausible vocabulary: `billing|quota|free usage|free tier` wouldn't catch "metered", "unmetered", "allowance", "allotment", or "minutes used". `public.{0,4}repo` wouldn't catch a bare `visibility == 'public'` comparison (though the visibility search covers that and also found nothing).
2. **Unspecified scope and case sensitivity.** The observations don't state which paths were searched or whether matching was case-insensitive. A match in `SKILL.md` or an unlisted file can't be ruled out from the data given.
3. **Incomplete repo coverage.** Only two directories were enumerated. If a `src/` tree exists, it was never listed — the billing logic could live there.
4. **The sentence's provenance is unknown.** The phrasing reads like a one-line responsibility summary (doc-comment or generated docs style). Its vocabulary — "free usage" / "included minutes" — closely matches GitHub's *official* Actions billing documentation, suggesting it may originate from external docs being mapped onto this code, rather than from the code itself.

## Bottom line

The statement describes a real GitHub billing rule, but nothing in the observed codebase implements or even mentions it. Either the logic lives outside the two enumerated files, uses vocabulary the searches didn't cover, or the sentence comes from external documentation. To ground it, we'd need: the full recursive file tree, the contents of `tests.yml` and `SKILL.md`, and the origin of the sentence.

---

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Read the full workflow: check runner labels, triggers, and any `if:` conditionals (e.g., `github.event.repository.private`) that could gate execution by visibility or consume quota differently.
- [file] `.claude/skills/reasons/SKILL.md` — The only non-workflow file found; it may document the reasoning process that produced this statement or reference the billing concept indirectly.
- [repo] `.` — Obtain a full recursive file listing; only two directories were enumerated, and any `src/` or `lib/` tree where the determination logic would plausibly live is unaccounted for.
- [general] `github-actions-billing-model` — Review GitHub's official Actions billing docs (public = free, private = included minutes with OS multipliers) to understand the exact rule the statement encodes.
- [general] `search-pattern-coverage` — Re-run case-insensitive searches with broader synonyms ("metered", "allowance", "visibility", "gh api", "repos/{owner}") across all file types to rule out a vocabulary mismatch.

## Beliefs

- `workflows-dir-contains-single-workflow` — `.github/workflows` holds exactly one file, `tests.yml`, so this repository has a single CI workflow.
- `skills-dir-contains-single-skill` — `.claude/skills` contains exactly one skill directory (`reasons`) whose sole file is `SKILL.md`.
- `searched-scope-lacks-billing-terminology` — Zero occurrences of "included minutes", `public.{0,4}repo`, `billing|quota|free usage|free tier`, or `visibility|repository.private|repository.public` exist anywhere the searches covered.
- `billing-branch-absent-from-observed-files` — No code path in the observed scope branches on repository visibility or minute metering, so the public/private billing determination is not implemented in any file the observations captured.
- `statement-maps-to-github-billing-docs` — The statement's terminology ("free usage" for public repos, "included minutes" for private) corresponds to GitHub's official Actions billing vocabulary, none of which appears in this codebase.
