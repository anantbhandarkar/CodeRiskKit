# Node.js Risk Review

Use this file when reviewing AI-generated Node.js services, Express/Fastify/Nest APIs, CLIs, workers, queues, streams, package scripts, or server-side JavaScript/TypeScript.

## High-Risk Areas

- `tsconfig.json` strictness disabled in TypeScript Node services.
- Generated dependencies missing from `package.json` or lockfiles.
- Unhandled promise rejections and missing `await`.
- Async Promise executors, floating promises, and framework handlers that start async work without returning/awaiting it.
- Event loop blocking from CPU-heavy work, sync filesystem calls, or large JSON parsing.
- Unsafe path handling, shell execution, template rendering, redirects, or SSRF-prone URLs.
- Environment variable assumptions without validation.
- Stream, upload, and body parser limits.
- Queue handlers without idempotency, retries, dead-letter behavior, or observability.
- Package/version hallucinations and invented middleware APIs.
- Sensitive data logging and error responses that expose stack traces, tokens, payloads, or internal paths.

## Do Not Trust Without Runtime Verification

- Auth, permissions, payment callbacks, webhooks, file uploads, job processors, migrations, or production config.
- Code that changes process lifecycle, shutdown, clustering, cron, queues, or retry behavior.
- Security middleware and rate limiting changes.

## Review Checklist

1. Confirm package imports exist and match installed versions.
2. Confirm dependency versions are pinned acceptably and lockfiles are updated when packages change.
3. Check TypeScript strictness if this is a TS service.
4. Check every promise path for `await`, `return`, `catch`, `void`, or framework error forwarding.
5. Verify request validation exists before business logic.
6. Check path, URL, shell, and template inputs for injection or traversal.
7. Inspect env/config loading and defaults.
8. Confirm timeouts, body limits, and rate limits for public endpoints.
9. Check retries, polling loops, workers, and schedulers for explicit bounds and backoff.
10. Run targeted tests, typecheck, or start the service and hit the changed route/job.

## Runtime Safety

- Prefer async filesystem/network calls unless startup-only or demonstrably tiny.
- Add graceful shutdown only using the project's existing lifecycle pattern.
- Do not introduce global mutable state without explaining concurrency and test isolation impact.
- Do not introduce unbounded retry loops, intervals, queues, or recursive jobs.
- Validate env vars at startup using the project's existing config pattern.

## Agentic Node Checks

If Node code defines LLM tools, prompts, or agent flows:

- Cross-check prompt tool names against registered tool names.
- Verify tool schemas validate input and reject privileged operations without confirmation.
- Confirm tools are actually passed to the model or agent runtime.
- Estimate prompt/tool-description size and flag oversized always-loaded context.

## Evidence To Report

- Routes/jobs/scripts inspected.
- Commands run.
- Package/version checks.
- Strict mode and promise handling status.
- Retry, loop, and queue bounds.
- Unverified runtime, security, or operational assumptions.
