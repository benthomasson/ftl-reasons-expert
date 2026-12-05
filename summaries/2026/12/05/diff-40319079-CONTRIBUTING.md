---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Diff: CONTRIBUTING.md (40319079)

## Step 1: Relevance Check

The file `CONTRIBUTING.md` is new in this commit, and the current file content shown above is identical to the added lines. Nothing has superseded or rewritten it. **Relevant.**

## Step 2: Beliefs

The change adds a contributor-facing document that codifies the project's development workflow. Two things are notable beyond the literal text: (1) the documented install command `pip install -e ".[test]"` is only valid if the packaging config actually declares a `test` optional-dependency extra — the guide is effectively a contract on `pyproject.toml`/`setup.cfg`; (2) the guide makes concrete claims about the test harness (`pytest`, `tests/` directory, `pytest-cov` as the only plugin) and about the integration workflow (`main` is the base branch), which downstream automation and docs can rely on. The observations returned only tool errors (`reasons.db` missing, wrong arity for `related_test_files`/`file_imports`), so none of these claims could be corroborated against the repository — they currently rest on the document alone.

## Beliefs

- `test-extra-provides-pytest` — The project is expected to declare a `test` optional-dependency extra (installable via `pip install -e ".[test]"`) that supplies the pytest toolchain.
- `tests-run-with-pytest-from-tests-directory` — The canonical test invocation is bare `pytest`, with test modules located under `tests/`.
- `pytest-cov-is-only-test-plugin` — pytest-cov is the sole pytest plugin the project relies on; no other plugins need to be installed for the suite to run.
- `pull-requests-target-main` — Changes are submitted as PRs branched from and merged into `main`, with one logical change per PR.
- `contributing-guide-references-code-of-conduct` — The project adopts the Contributor Covenant Code of Conduct, stored at `CODE_OF_CONDUCT.md` at the repository root.

## Belief Maintenance Signals

No existing beliefs were retrieved (`reasons_search` failed — no `reasons.db`), so nothing can be directly invalidated. Beliefs of these kinds would need revisiting if present:

- Any belief about the test harness or plugin set (e.g. "tests require plugin X") — this guide asserts pytest-cov is the *only* plugin.
- Any belief about packaging extras (e.g. a differently-named dev/test extra, or a plain `requirements-dev.txt` flow) — the guide mandates the `.[test]` extra form.
- Any belief about the default/base branch (e.g. `master`) — the guide states PRs target `main`.
- Any belief about `CODE_OF_CONDUCT.md` existence or governance policy — the guide now asserts a Contributor Covenant CoC is in force.
