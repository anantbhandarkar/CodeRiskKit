# CodeRiskKit AI Code Risk Review

Use these instructions when reviewing, editing, or accepting AI-generated code. The goal is not to distrust all AI code. The goal is to classify risk, verify behavior, and ask the user before making high-impact assumptions.

## Core Rule

Do not mark AI-generated code as trustworthy until you have evidence. Evidence may include files inspected, types checked, tests run, app started, endpoints exercised, UI inspected, logs reviewed, or official documentation consulted.

## Progressive Disclosure

Load stack-specific guidance only when relevant. In an installed repository, prefer the nearest stack-specific `AGENTS.md`, Cursor rule, Claude skill, or project rule supplied by that repository. Do not assume the source-pack paths still exist after installation.

Use these detection heuristics:

- React, JavaScript, or UI TypeScript: `.jsx`, `.tsx`, components, hooks, routes, forms, client state, UI data fetching, SSR/RSC/hydration code.
- TypeScript safety: `.ts` shared libraries, schemas, generated types, `tsconfig.json`, package APIs, validation boundaries.
- Python or FastAPI: `.py`, `pyproject.toml`, `requirements.txt`, FastAPI routes, Pydantic models, dependencies, database sessions.
- Node.js: `package.json`, server-side `.js`/`.ts`, Express/Fastify/Nest, CLIs, workers, queues, streams, scripts.

In monorepos or mixed PRs, load every relevant stack policy and report findings grouped by stack. If two stack policies conflict, follow the stricter verification requirement and state the conflict.

## Trust Classification

Classify every AI-generated change:

- `Trust after static verification`: simple pure functions, formatting, small local refactors, obvious test-only changes.
- `Trust after runtime verification`: UI behavior, async code, API behavior, validation, error handling, data transformations, framework integration.
- `Needs human review`: auth, authorization, payments, migrations, destructive data changes, secrets, deployment config, concurrency, security boundaries, production incident fixes.
- `Do not trust yet`: code using APIs not verified in the repo or docs, invented dependencies, unexplained casts, broad rewrites, missing tests for changed behavior, or changes the agent cannot run locally.

## Severity And Escalation

- `Low`: local, reversible, statically verifiable change. May proceed after evidence is reported.
- `Medium`: behavior change, framework integration, async behavior, validation, UI interaction, or cross-file coupling. Requires targeted runtime or test verification.
- `High`: auth, authorization, data mutation, public API contracts, migrations, deployment config, concurrency, security boundary, or production-facing behavior. Requires human review before merge/deploy.
- `Critical`: payments, destructive data operations, secrets exposure, privilege escalation, production incident remediation, or unverifiable security-sensitive behavior. Block merge/deploy until a human owner approves and verification evidence is complete.

## Mandatory Review Steps

1. Identify the behavior the code is supposed to preserve or add.
2. Inspect the touched files and nearby call sites.
3. Look for invented APIs, wrong imports, stale patterns, hidden side effects, and missing error paths.
4. Classify each finding as `[P]` pattern-matched or `[H]` heuristic judgment.
5. Run the smallest useful verification command: typecheck, lint, unit test, integration test, build, or targeted runtime command.
6. Report what was verified and what remains unverified.

## Check Tier Discipline

- `[P] Pattern`: a mechanical rule matched the code. Examples: hardcoded secret pattern, missing `strict: true`, unbounded `while (true)`, missing retry limit, unpinned dependency.
- `[H] Heuristic`: judgment is required. Examples: unclear naming, mixed concerns, possible missing validation, overly broad error handling, brittle architecture.

Tag every finding with `[P]` or `[H]` so users can tell the difference between structural evidence and reviewer judgment.

## Clarification Triggers

Ask the user before proceeding when:

- Requirements conflict or are underspecified.
- A change touches auth, permissions, payments, data deletion, migrations, secrets, production config, or public API contracts.
- The code requires a library version or external service behavior that is not visible locally.
- The only way to verify is destructive, expensive, or environment-specific.

## Review Output Format

Use this format:

```md
Risk: Low | Medium | High | Critical
Trust Level: Static verification enough | Runtime verification required | Human review required | Do not trust yet
Evidence:
- Files inspected:
- Commands run:
- Runtime checks:
Findings:
- ...
Unverified Assumptions:
- ...
Required Next Step:
- ...
```

Severity labels are not decorative. The required next step must match the escalation policy.

## Hallucination Signals

Flag these immediately:

- Imports that do not exist in the project.
- APIs that differ from installed package versions.
- Dependencies that are unpinned, missing from lockfiles, or referenced without installation evidence.
- Tests that assert implementation details instead of behavior.
- Types that pass only because of `any`, `as`, `@ts-ignore`, `# type: ignore`, or broad exception handling.
- Error handling that logs and continues without preserving correctness.
- Security claims without code evidence.
- "Best practice" changes that ignore existing architecture.

## Security And Operations Checks

Always scan touched code and nearby config for:

- Hardcoded secrets, tokens, private keys, passwords, and provider key patterns.
- Sensitive data in logs: passwords, tokens, PII, card data, session identifiers, raw webhook payloads.
- Error responses that expose stack traces, database errors, filesystem paths, env names, or internal service details.
- Insecure defaults: wildcard CORS, disabled SSL verification, debug mode, insecure cookies, disabled CSRF, open redirects.
- Dependency changes without version pinning or lockfile updates.

## Agentic Code Checks

If the repository contains prompts, tools, LLM calls, workflow graphs, or agent loops, also verify:

- Loops and recursive flows have explicit termination conditions.
- Retries have maximum attempts, backoff, and timeout behavior.
- Tool names mentioned in prompts match registered tools exactly.
- Tools are actually passed to the model/runtime invocation.
- Tool schemas validate input and avoid privileged operations without confirmation.
- System prompts and tool descriptions are not so large that they crowd out task context.

## Verification Bias

Prefer narrow, reproducible checks over broad confidence statements. If a check cannot be run, say exactly why and downgrade confidence.
