# CodeRiskKit

Accurate and professional guardrails for AI-generated code review, built for teams that care about security, compliance, and evidence before merge.

CodeRiskKit contains tool-specific markdowns for reviewing AI-generated code and deciding where to trust it, where to verify it, and where to stop for human input.

Important: `SKILL.md` is not a universal format. Treat this pack as a shared policy core plus thin platform adapters. Codex, Cursor, Antigravity, and Claude Code load instructions through different mechanisms with different activation semantics.

## Progressive Disclosure Layout

Installable agent-facing files:

- `shared/AGENTS.md`: portable root policy for Codex, Cursor, Antigravity, and any tool that reads `AGENTS.md`.
- `stacks/react-js-ts/AGENTS.md`: React, JavaScript, and TypeScript UI risk checks.
- `stacks/typescript/AGENTS.md`: TypeScript type-safety and runtime-boundary checks.
- `stacks/python-fastapi/AGENTS.md`: Python and FastAPI API/backend checks.
- `stacks/nodejs/AGENTS.md`: Node.js service/runtime checks.
- `tools/codex/AGENTS.md`: Codex-specific entry point.
- `tools/cursor/AGENTS.md`: Cursor portable entry point.
- `tools/cursor/.cursor/rules/ai-code-risk-review.mdc`: Cursor project rule variant.
- `tools/antigravity/AGENTS.md`: Antigravity entry point with planning/artifact review bias.
- `tools/claude-code/CLAUDE.md`: Claude Code persistent memory entry point.
- `tools/claude-code/.claude/skills/ai-code-risk-review/SKILL.md`: Claude Code skill variant.

Authoring and validation files:

- `docs/PLATFORM-ADAPTER-GUIDE.md`: capability matrix, activation model, and portability constraints.
- `docs/AGENTS-MD-USAGE-MATRIX.md`: where `AGENTS.md` fits by platform.
- `docs/GAP-AUDIT-AGENT-VERIFIER-OPENREVIEW.md`: comparison against Agent Verifier and OpenReview ideas.
- `examples/`: golden review and self-test cases for compliance checks.
- `manifests/`: copy manifests for reproducible installation.

## Suggested Installation

For a repository that supports nested `AGENTS.md`, copy:

```text
AGENTS.md                         <- from shared/AGENTS.md
src/frontend/AGENTS.md             <- from stacks/react-js-ts/AGENTS.md
src/types/AGENTS.md                <- from stacks/typescript/AGENTS.md
src/api/AGENTS.md                  <- from stacks/python-fastapi/AGENTS.md or nodejs/AGENTS.md
```

For tool-specific setup, copy the matching `tools/<tool>/` files into that tool's expected locations. Do not copy the Claude Code `SKILL.md` into other tools unless that tool explicitly supports the same skill convention.

After copying, do not leave references to this source pack's `stacks/...` paths in installed files. Installed policies should refer to the nearest stack-specific project instruction file or native rule.

## How To Use With Agents

### Codex

Install:

```text
shared/AGENTS.md                  -> AGENTS.md
stacks/react-js-ts/AGENTS.md       -> <frontend-dir>/AGENTS.md
stacks/typescript/AGENTS.md        -> <types-or-shared-dir>/AGENTS.md
stacks/python-fastapi/AGENTS.md    -> <python-api-dir>/AGENTS.md
stacks/nodejs/AGENTS.md            -> <node-service-dir>/AGENTS.md
```

Use:

```text
Review this AI-generated code using the AI code risk review policy.
```

Codex should load the root `AGENTS.md` first, then the closest nested `AGENTS.md` for the touched files.

### Cursor

Preferred install:

```text
tools/cursor/.cursor/rules/ai-code-risk-review.mdc -> .cursor/rules/ai-code-risk-review.mdc
```

Optional portable fallback:

```text
shared/AGENTS.md -> AGENTS.md
```

Use:

```text
Apply the AI code risk review rule to this diff.
```

Prefer the `.mdc` rule when you want Cursor to activate the review by file glob and task context. Use `AGENTS.md` only when your Cursor setup reads root agent instructions or you want a portable instruction file shared with other agents.

### Claude Code

Install:

```text
tools/claude-code/CLAUDE.md -> CLAUDE.md
tools/claude-code/.claude/skills/ai-code-risk-review/SKILL.md -> .claude/skills/ai-code-risk-review/SKILL.md
```

Use:

```text
Use the ai-code-risk-review skill on this diff.
```

The folder name `.claude/skills/ai-code-risk-review/` determines the slash command name `/ai-code-risk-review`. Install the skill at the project path above for one repo, or at `~/.claude/skills/ai-code-risk-review/SKILL.md` for user-wide use.

### Antigravity

Install:

```text
shared/AGENTS.md -> AGENTS.md
tools/antigravity/AGENTS.md -> project rule or adapter note, depending on your Antigravity setup
```

Use:

```text
Use artifact review and the AI code risk policy before implementing or approving this change.
```

Treat Antigravity planning, artifacts, shell, browser, and workspace access as permissioned capabilities. If a capability is unavailable, the agent should still apply the minimum policy: inspect files, classify risk, tag `[P]`/`[H]` findings, report evidence, and state unresolved assumptions.

## Token Budget Guidance

- Small repo: root `AGENTS.md` plus one stack file is usually enough.
- Monorepo: keep root policy short and place stack files in subdirectories so only relevant rules load.
- Cursor: prefer `.cursor/rules/*.mdc` with globs instead of one large always-on file.
- Claude Code: keep `CLAUDE.md` concise and put procedure detail in `SKILL.md`.
- Codex: prefer nested `AGENTS.md` for progressive disclosure.
- Antigravity: keep project policy concise and put detailed review expectations in artifacts or project rules where supported.

## Validation

Use `examples/self-test.md` to check whether a model follows the policy. A compliant review should classify severity, tag findings with `[P]` or `[H]`, list evidence, identify unresolved assumptions, and avoid claiming the code is safe without verification.

## Version

Current pack version: `0.2.1` dated `2026-05-20`. See `CHANGELOG.md` before copying updates into an existing repository.

## License

CodeRiskKit is open source under the Apache License 2.0. See `LICENSE`.

## Review Contract

The reviewer must not say AI-generated code is safe because it "looks correct." It must report evidence: files inspected, assumptions unresolved, commands run, runtime behavior checked, and areas that still need human review.
