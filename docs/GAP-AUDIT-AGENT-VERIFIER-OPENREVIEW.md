# Gap Audit: Agent Verifier and OpenReview

This audit compares the local AI code risk review markdown pack with useful patterns from:

- Agent Verifier: security, pattern, quality, and language verification skills.
- OpenReview: progressive skill loading and React/Next.js review skills.

## Added From Agent Verifier

- `[P]` vs `[H]` finding labels so mechanical findings are separated from judgment calls.
- Security checks for hardcoded secrets, dependency pinning, sensitive logs, error exposure, and insecure defaults.
- Agentic-code checks for loop termination, retry limits, tool registry consistency, tools bound to LLM calls, and context-size awareness.
- TypeScript strict-mode and `any` checks.
- Python public type hints, dependency pinning, idioms, and error-handling checks.
- Code quality checks around naming, magic values, mixed concerns, broad exceptions, duplication, and commented-out code.

## Added From OpenReview

- Stronger progressive disclosure framing: small root policy, stack-specific rules loaded only when relevant.
- React/Next performance checks:
  - async waterfalls
  - `Promise.all` for independent work
  - Suspense boundaries
  - bundle size and heavy imports
  - server action authentication
  - RSC serialization boundaries
  - client storage versioning
  - global/passive event listener checks
  - rerender and memoization patterns

## Remaining Optional Additions

These are useful but intentionally not copied into the core pack yet:

- Full Next.js-specific skill for App Router conventions, metadata, image/font optimization, and caching semantics.
- Full web design/accessibility audit skill with visual QA requirements.
- Framework-specific agent checks for LangGraph, CrewAI, AutoGen, and LangChain graphs.
- SARIF/static-analysis integration instructions for Semgrep, CodeQL, Bandit, Ruff, ESLint, and Pyright.
- Repository-specific severity policy that maps risk levels to merge/deploy blockers.

## Recommendation

Keep the current stack files concise. Add separate progressive-disclosure skills only when a repository actually uses Next.js App Router, LangGraph-style agents, or a strict security/compliance workflow.
