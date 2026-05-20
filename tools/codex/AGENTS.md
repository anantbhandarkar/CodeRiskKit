# Codex CodeRiskKit Adapter

Use this as a Codex adapter, not a standalone replacement for the shared policy. Install the shared policy as the repository root `AGENTS.md`, then place stack-specific `AGENTS.md` files in relevant subdirectories for progressive disclosure.

## Load Order

Start with the installed repository root `AGENTS.md`. When work enters a stack-specific area, apply the closest nested stack `AGENTS.md` if present:

- React/JS/TS UI: nearest frontend/UI `AGENTS.md`.
- TypeScript safety: nearest shared-type/schema/library `AGENTS.md`.
- Python/FastAPI: nearest backend/API `AGENTS.md`.
- Node.js: nearest server/worker/CLI `AGENTS.md`.

## Codex Behavior

- Read the relevant files before reviewing.
- Use `rg` to find call sites, casts, suppressions, generated imports, and related tests.
- Run the smallest meaningful command before claiming confidence.
- Never overwrite user changes while reviewing AI-generated code.
- Use the review output format and severity escalation policy from the installed root policy.
- Do not finish with "looks good" unless the evidence section is complete and escalation rules are satisfied.

## Stop And Ask

Ask before high-risk or critical work as defined by the root policy.
