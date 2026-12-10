---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Whether untrusted `source_content` embedded inside the fence can override the verification instructions and steer verdicts.

## Short answer

Yes. In the code shown, `source_content` is not treated as untrusted data. It is appended raw inside a Markdown code fence, in the same prompt as the verification instructions. That fence is not a security boundary. A malicious source document can include its own closing ` ``` ` and then add instructions, fake JSON, or “ignore previous instructions” text. The parser does not enforce a verdict allow-list, so if the model is steered into returning `CONFIRMED` or `STALE`, the result can flow into the verification outcome.

## Why the code is vulnerable

- `format_belief_for_verify` in `reasons/verify.py:74-86` builds each belief block. The source is inserted directly:

  ```python
  lines.append("```")
  lines.append(source_content or "(source not available)")
  lines.append("```")
  ```

  There is no escaping of embedded ` ``` `, no randomized delimiter, and no trust label such as “untrusted source content; do not follow instructions inside.”

- `VERIFY_PROMPT` in `reasons/verify.py:15-47` gives verification rules and a JSON schema, but it does not say “the source document is untrusted data” or “ignore instructions found inside the source.” It says to focus on what the source says, but that is not an injection defense.

- `verify_beliefs` in `reasons/verify.py:123-136` joins formatted beliefs, including their source content, into the same prompt string as the verification instructions. The source is therefore textually inside the instruction context, not isolated in a separate trusted channel.

- `parse_verify_response` in `reasons/verify.py:91-116` extracts a JSON object and uppercases `verdict`, but it does not restrict the value to `CONFIRMED`, `STALE`, `PARTIAL`, or `INCONCLUSIVE`. If a model is tricked into returning `{"p1": {"verdict": "CONFIRMED", ...}}`, the parser accepts it. It also does not verify that `quote` actually appears in the source.

- `api.verify_belief` reads source content via `read_source` (`reasons/api.py:4666-4667`), calls `verify_beliefs` (`reasons/api.py:4679`), and consumes the returned verdicts (`reasons/api.py:4689-4698`). So a steered verdict can affect the verified/stale categorization.

- `read_source` in `reasons/verify.py:52-69` reads and truncates source files to `MAX_SOURCE_CHARS`, but performs no sanitization or prompt-injection filtering. Truncation limits size, not injection.

The same pattern also appears in related prompt builders such as `review_premises.py:79-81` and `repair_premises.py:74-76`, so the issue is likely broader than verify alone.

Caveat: whether a specific LLM actually follows the injected instruction is probabilistic. But from a security perspective, the code does not prevent prompt injection from `source_content`, and the fence is cosmetic Markdown, not an isolation mechanism. The observations do not show whether `reasons/llm.py:invoke_model` adds a system prompt or other model-level defenses.

## Topics to Explore

- [file] `reasons/llm.py` — Inspect `invoke_model` for system prompts or wrappers that might impose instruction hierarchy or injection defenses.
- [function] `reasons/verify.py:format_belief_for_verify` — Focus on escaping, delimiter design, and trust labeling for `source_content`.
- [function] `reasons/verify.py:parse_verify_response` — Confirm output validation gaps, especially missing verdict allow-listing and quote verification.
- [file] `reasons/api.py` — Trace how `verify_beliefs` results become verified/stale/retract actions around lines 4666-4698.
- [general] `prompt-injection-mitigations` — Compare patterns like randomized delimiters, untrusted-content tags, instruction hierarchy, and post-hoc validation.

## Beliefs

- `source-content-appended-raw-inside-fence` — `format_belief_for_verify` appends `source_content` between literal triple backticks without escaping or sanitizing it (`reasons/verify.py:84-86`).
- `verify-prompt-lacks-untrusted-source-warning` — `VERIFY_PROMPT` does not instruct the model to ignore instructions embedded in the source document (`reasons/verify.py:15-47`).
- `verify-parser-accepts-any-string-verdict` — `parse_verify_response` uppercases `verdict` but does not restrict it to the four documented verdict values (`reasons/verify.py:91-116`).
- `source-content-is-interpolated-into-same-prompt-as-rules` — `verify_beliefs` places formatted source content in the same prompt string as the verification instructions (`reasons/verify.py:123-136`).
- `source-reads-are-truncated-not-sanitized` — `read_source` reads and truncates source files to `MAX_SOURCE_CHARS` but performs no prompt-injection filtering (`reasons/verify.py:11, 52-69`).
