# Where `AGENTS.md` Fits

Use this matrix to decide how to install the AI code risk review policy with progressive disclosure.

## Tool Matrix

| Tool | Best Always-On File | Best Progressive Disclosure Mechanism | Use `AGENTS.md` For | Use Native Alternative For |
|---|---|---|---|---|
| Codex | `AGENTS.md` | nested `AGENTS.md` by directory | root project policy, stack-specific directory policy | Codex skills/plugins when the workflow needs supporting files or scripts |
| Cursor | `AGENTS.md` or `.cursor/rules/*.mdc` | `.cursor/rules/*.mdc` with globs, or nested `AGENTS.md` where supported | portable rules shared with other agents | `.cursor/rules/*.mdc` for scoped activation and metadata |
| Antigravity | `AGENTS.md` | nested/project rules plus planning/artifact review | shared project policy and stack-specific review instructions | Antigravity settings, artifacts, plugins, and permission policies |
| Claude Code | `CLAUDE.md` | `.claude/skills/<skill>/SKILL.md` and scoped project files | portable repo guidance for other agents in the same repo | `CLAUDE.md` for always-on memory and `SKILL.md` for procedures |

## Recommended Progressive Disclosure

Keep root guidance short:

```text
AGENTS.md
```

Put detailed stack rules close to the code they govern:

```text
src/frontend/AGENTS.md       # React, JS, TS UI
src/types/AGENTS.md          # TypeScript schemas/shared types
src/api/AGENTS.md            # FastAPI or Node backend
workers/AGENTS.md            # Node workers/queues
```

For tools with native scoping, prefer native scoping:

```text
.cursor/rules/ai-code-risk-review.mdc
.claude/skills/ai-code-risk-review/SKILL.md
```

## Rule Of Thumb

- Use `AGENTS.md` for persistent, portable, short project policy.
- Use nested `AGENTS.md` for directory-specific risk rules.
- Use tool-native skills/rules when the tool can activate instructions by file glob, command, or task intent.
- Do not put every stack checklist into one root file unless the repository is tiny.

## Non-Portable Assumptions

Do not assume these transfer across tools:

- `SKILL.md` activation outside Claude Code or OpenReview-style skill harnesses.
- Cursor reading Claude `CLAUDE.md` memory.
- Claude Code reading Cursor `.mdc` metadata.
- Antigravity exposing the same terminal, browser, or artifact-review controls as Codex/Cursor/Claude.
- Any agent being able to ask a mid-task user question, run shell commands, inspect screenshots, or edit files without permission.
