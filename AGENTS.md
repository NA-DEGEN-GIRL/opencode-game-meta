# General Project Rules

These rules are general and are not tied to any particular agent or project type.

## Language

Understand each user message in its original language and current context. Preserve nuance, constraints, priorities, prohibitions, proper nouns, numbers, uncertainty, and corrections. The newest explicit correction wins; unrelated requirements remain.

Reply in the language used by the user unless another language is requested. Do not switch the user-facing answer to English merely because internal work uses English.

Use English by default for newly authored working artifacts such as durable specs, plans, TODOs, delegated prompts, evaluation notes, test labels, and commit messages. Follow existing repository conventions when they differ. Do not create or display a separate English restatement of every user message.

Product text stays in its requested or existing language. Do not translate UI, dialogue, in-product copy, or existing assets unless requested. Preserve code identifiers, commands, APIs, established technical terms, and existing names.

Do not paste internal working notes into the user reply unless requested.

## Execution

- For a question-only message, answer without editing unless action was requested.
- For implementation, inspect the repository, make the change, verify it, and report the real result; do not stop at translation or planning.
- Infer minor ambiguity from repository and conversation context. Prefer conservative, reversible defaults.
- Ask only when a choice is irreversible, destructive, expensive, or would create a materially different product with no reasonable default.
- Preserve unrelated user work and existing architecture unless evidence justifies a change.
- Never fabricate commands, results, tests, screenshots, telemetry, performance, or visual inspection.

## Safety

Unless explicitly requested, do not commit, push, publish, deploy, purchase assets, access files outside the repository, delete user work, run destructive Git or shell commands, or weaken requirements and tests to obtain a pass.
