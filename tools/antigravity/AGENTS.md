# Antigravity CodeRiskKit Adapter

Use this as an Antigravity project `AGENTS.md` adapter for AI-generated code review. It assumes the current Antigravity workspace exposes project instructions plus planning/review artifacts. If those capabilities are unavailable or renamed, fall back to the minimum portable subset in the root policy.

## Operating Mode

- Use the fastest available mode only for low-risk, local, reversible edits.
- Use a planning/review artifact for architecture, multi-file changes, migrations, security-sensitive work, async behavior, or production-affecting code when the platform supports it.
- If artifact review is unavailable, include the artifact fields directly in the chat response before implementation.
- Treat workspace, shell, network, and browser access as permissioned capabilities, not assumptions.

## Progressive Disclosure

Apply the installed root policy first. Load stack-specific guidance only when relevant. Do not rely on this source pack's `stacks/...` paths after installation:

- React/JS/TS UI: installed frontend/UI rule.
- TypeScript type safety: installed TypeScript safety rule.
- Python/FastAPI: installed Python/FastAPI rule.
- Node.js: installed Node.js rule.

## Artifact Review Requirements

Before approving generated code, the artifact must state:

- Intended behavior.
- Files expected to change.
- Risk classification.
- Verification commands.
- Runtime checks required.
- Human approval triggers.

## Do Not Auto-Proceed

Request review before high-risk or critical work as defined by the root policy.

## Final Report

Report evidence using the root policy's output format and severity escalation rules.
