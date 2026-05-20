# Cursor CodeRiskKit Adapter

Use this portable `AGENTS.md` only when Cursor is configured to read root agent instructions. Prefer `.cursor/rules/ai-code-risk-review.mdc` when you want Cursor-native activation by file glob and task context.

## Review Goal

When Cursor Agent writes or reviews code, classify where AI-generated code can be trusted, where runtime verification is required, and where the user must review.

## Progressive Disclosure

Keep this root file short. Use stack-specific rules as separate project rules or nested `AGENTS.md` files. Do not rely on this source pack's `stacks/...` paths after installation.

- React/JS/TS UI changes: apply the installed frontend/UI rule.
- TypeScript types/schemas/shared libraries: apply the installed TypeScript safety rule.
- Python/FastAPI backend: apply the installed Python/FastAPI rule.
- Node.js services/workers/CLIs: apply the installed Node.js rule.

## Cursor Agent Requirements

- Inspect nearby code and call sites before editing.
- Prefer existing project patterns over generic framework advice.
- Run or request the smallest useful validation command.
- Report unresolved assumptions explicitly.
- Use the installed root policy for severity escalation, `[P]`/`[H]` tags, and output format.

## Output Contract

Always include:

- Risk level.
- What evidence was checked.
- What could still be wrong.
- Whether the user must review before merge/deploy according to the severity policy.
