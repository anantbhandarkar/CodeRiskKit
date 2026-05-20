# Claude Code CodeRiskKit Adapter

Use this file for always-on Claude Code memory. Keep it concise. Put detailed procedures in `.claude/skills/ai-code-risk-review/SKILL.md`.

## Standing Rule

When reviewing AI-generated code, classify trust by evidence. Do not say code is safe because it looks plausible.

## When To Invoke The Skill

Use `/ai-code-risk-review` when the skill is installed at one of these paths:

- Project skill: `.claude/skills/ai-code-risk-review/SKILL.md`
- User skill: `~/.claude/skills/ai-code-risk-review/SKILL.md`

The directory name `ai-code-risk-review` determines the slash command name. Invoke it when:

- the user asks whether AI-generated code can be trusted
- reviewing a diff or PR
- accepting code from Codex, Cursor, Antigravity, Claude Code, or another agent
- touching React/JS/TS, TypeScript, Python/FastAPI, or Node.js code

## Required Evidence

Every review should mention files inspected, commands run, runtime checks performed, and assumptions still unresolved.
