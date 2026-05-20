# Platform Adapter Guide

This guide addresses cross-platform portability. The shared rules are portable as markdown policy, but each agent platform injects context differently.

## Principle

Do not build one giant universal skill. Build:

1. A short shared core: `shared/AGENTS.md`.
2. Stack-specific progressive disclosure: `stacks/*/AGENTS.md`.
3. Thin platform adapters: `tools/<platform>/...`.

## Capability Matrix

| Capability | Codex | Cursor | Antigravity | Claude Code |
|---|---|---|---|---|
| Root project instructions | `AGENTS.md` | `AGENTS.md` or rules | `AGENTS.md` / project rules depending setup | `CLAUDE.md`, plus repo files |
| Scoped rules | nested `AGENTS.md` | `.cursor/rules/*.mdc` globs, possibly `AGENTS.md` | project/rules files and artifacts | skills, subdirectory files, explicit context |
| Skill-style `SKILL.md` | Not a default universal mechanism | Not a default universal mechanism | Not assumed | Native Claude Code skill convention |
| Shell access | Usually available in coding agent sessions | Depends on Cursor mode and permissions | Controlled by agent settings and permissions | Usually available, permissioned by mode |
| Browser/screenshot tools | Environment-specific | Not guaranteed | Environment-specific | Environment-specific |
| Mid-task user questions | Supported in chat, but should be minimized | Depends on workflow | Artifact review and permission model may pause | Supported in chat |
| Best progressive disclosure | nested `AGENTS.md` | `.mdc` rules with globs | project rules + artifact review | `CLAUDE.md` + `SKILL.md` |

## Invocation Triggers

### Codex

Use `AGENTS.md` for always-on behavior. Put stack-specific `AGENTS.md` files near the code they govern.

Recommended trigger phrase:

```text
Review this AI-generated code using the AI code risk review policy.
```

### Cursor

Use `.cursor/rules/ai-code-risk-review.mdc` for activation by file glob and task description. Keep the root `AGENTS.md` only as portable fallback.

Recommended trigger phrase:

```text
Apply the AI code risk review rule to this diff.
```

### Antigravity

Use `AGENTS.md` for shared project policy and Antigravity project/rules/artifact review for workflow-specific enforcement. Treat shell execution, non-workspace access, and artifact review as permissioned capabilities, not assumptions.

Recommended trigger phrase:

```text
Use artifact review and the AI code risk policy before implementing or approving this change.
```

### Claude Code

Use `CLAUDE.md` for concise always-on memory and `.claude/skills/ai-code-risk-review/SKILL.md` for the full procedure.

Recommended trigger phrase:

```text
Use the ai-code-risk-review skill on this diff.
```

## Environment Detection

Because markdown instructions cannot reliably detect the host platform, each adapter should say what platform it is for. Do not put conditional execution logic like "if Cursor then..." inside the shared core unless the behavior is purely textual.

Use this pattern:

```md
This adapter is for <platform>. If running elsewhere, use `shared/AGENTS.md` and the relevant stack file instead.
```

## Minimum Portable Subset

Every platform can implement this minimum:

- Inspect changed files and nearby call sites.
- Classify risk and trust level.
- Mark findings as `[P]` pattern or `[H]` heuristic.
- Identify stack-specific risks.
- Report evidence and unresolved assumptions.
- Ask before auth, payments, migrations, data deletion, secrets, deployment config, or public API contract changes.

Do not require shell commands, screenshots, browser automation, PR comments, or artifact review in the shared core. Those belong in platform adapters.

## Token Budget Guidance

- Root policy should stay short enough to be always loaded. Treat ~100-150 lines as the upper bound before splitting.
- Stack policies should be loaded only when relevant to the touched files.
- Golden examples and self-tests are validation assets, not always-on context.
- Platform guides, gap audits, manifests, and changelogs are authoring docs. Do not install them as agent instructions unless the user explicitly wants that context.
- If a platform has rule globs or skill triggers, prefer those over one large universal instruction file.

## Verification Fallbacks

If shell commands are available:

- Run typecheck, lint, tests, build, or targeted runtime checks.

If shell commands are not available:

- Inspect config files manually.
- List the exact command the user or host agent should run.
- Downgrade confidence to `Runtime verification required` or `Do not trust yet`.

If browser/screenshot tools are available:

- Use them for UI and interaction changes.

If browser/screenshot tools are not available:

- Review DOM/component logic, accessibility attributes, tests, and expected states.
- Require manual UI QA before trust.

## What Not To Port Blindly

- Claude Code `SKILL.md` frontmatter and invocation semantics.
- Cursor `.mdc` metadata.
- Antigravity artifact review or permission settings.
- Codex nested `AGENTS.md` behavior.
- Any daemon, browser harness, local server, or external tool lifecycle.

Each platform adapter must own its own lifecycle assumptions.
