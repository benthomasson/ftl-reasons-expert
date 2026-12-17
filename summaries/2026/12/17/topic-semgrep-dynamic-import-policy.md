---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Write the residual `getattr(importlib, "import_module")(...)` pattern rule that Ruff/Vulture/Pyright cannot express

## Explanation

The observations do **not** contain an existing residual pattern rule to inspect. The key searches came back empty:

- `find_dynamic_import_pattern` searched for:
  `getattr\(importlib,\s*["']import_module["']\)`
  and found **0 matches**.
- `find_pattern_rule_refs` searched for `pattern rule|residual|dynamic import|import_module`
  and found **0 matches**.

The only `importlib` usage observed is static metadata import usage:

- `reasons/metadata.py:17` — `from importlib.metadata import version`
- `reasons/cli.py:13` — `from importlib.metadata import version as _pkg_version`

The Ruff/Vulture/Pyright search is also not evidence of linter configuration. Its only matches are incidental copyright text:

- `.git/hooks/pre-rebase.sample:3`
- `LICENSE:3`
- `LICENSE:12`

So, based on these observations, there is no actual `getattr(importlib, "import_module")(...)` call and no project-local residual rule definition. If such a rule were needed, it would have to be a custom regex/AST check because Ruff, Vulture, and Pyright do not provide a generic project-specific rule DSL for this exact dynamic-import idiom:

- **Ruff** enforces predefined lint/AST rules; it is not a generic regex-rule engine.
- **Vulture** detects unused code/names; it does not expose a custom pattern language for banning dynamic imports.
- **Pyright** type-checks code; it does not enforce architectural bans on `getattr(importlib, "import_module")`.

A more complete residual regex for the actual call idiom would be:

```regex
getattr\s*\(\s*importlib\s*,\s*["']import_module["']\s*\)\s*\(
```

The observed probe regex was narrower:

```regex
getattr\(importlib,\s*["']import_module["']\)
```

That probe would match the `getattr(...)` portion but not require the trailing call. It currently matches nothing. To handle aliases such as `import importlib as il`, a regex is insufficient; use an AST-based rule instead.

What is missing: the actual linter configuration files, custom lint script, or pattern-rule configuration. The observations do not show `pyproject.toml`, `ruff.toml`, `.vulture`, `pyrightconfig.json`, or any project-local rule implementation.

## Topics to Explore

- [file] `reasons/metadata.py` — Contains the only non-aliased observed `importlib.metadata.version` import at line 17.
- [file] `reasons/cli.py` — Contains the aliased observed `importlib.metadata.version` import at line 13.
- [general] `lint-config-discovery` — Search for `pyproject.toml`, `ruff.toml`, `pyrightconfig.json`, and `.vulture` because the observations do not include them.
- [general] `dynamic-import-policy` — Decide whether `getattr(importlib, "import_module")(...)` is banned and whether alias handling requires an AST rule instead of regex.
- [general] `residual-rule-location` — Locate the project-local lint script or pattern-rule config; searches for `residual`, `pattern rule`, `dynamic import`, and `import_module` returned zero matches.

## Beliefs

- `dynamic-import-pattern-absent` — The regex `getattr\(importlib,\s*["']import_module["']\)` has zero matches in the observed codebase.
- `importlib-usage-is-static-metadata-only` — The only observed `importlib` references are `from importlib.metadata import version` at `reasons/metadata.py:17` and `reasons/cli.py:13`.
- `ruff-vulture-pyright-references-are-incidental` — All observed Ruff/Vulture/Pyright matches are copyright text in `.git/hooks/pre-rebase.sample:3` and `LICENSE:3,12`, not configuration.
- `residual-pattern-rule-not-observed` — Searches for `pattern rule`, `residual`, `dynamic import`, or `import_module` return zero matches, so no residual rule definition is present in the observations.
- `dynamic-import-ban-needs-custom-check` — No observed Ruff/Vulture/Pyright configuration encodes the `getattr(importlib, "import_module")(...)` pattern; enforcing it requires a project-local regex or AST check.
