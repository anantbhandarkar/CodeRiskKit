# Python and FastAPI Risk Review

Use this file when reviewing AI-generated Python, FastAPI routes, Pydantic models, dependency injection, database access, background tasks, or async backend behavior.

## High-Risk Areas

- Blocking I/O inside `async def` routes.
- Incorrect Pydantic version assumptions.
- Public functions, services, and route helpers without useful type hints.
- Unpinned dependencies or generated imports not present in `pyproject.toml`, `requirements.txt`, or lockfiles.
- Missing request validation, response models, or error schemas.
- Auth dependencies that are bypassed or inconsistently applied.
- Database sessions not closed, transactions not handled, or lazy queries leaking outside request scope.
- Background tasks with lost exceptions or missing idempotency.
- Broad `except Exception` blocks that hide failures.
- Retry loops or decorators without maximum attempts/timeouts.
- Logs or error responses that expose secrets, PII, stack traces, SQL errors, or internal paths.

## Do Not Trust Without Runtime Verification

- Auth, authorization, billing, migrations, data deletion, or admin endpoints.
- Async route changes using external APIs, database calls, or file operations.
- Dependency injection changes that alter security or resource lifecycle.
- Generated OpenAPI or schema changes.

## Review Checklist

1. Confirm route decorators, HTTP methods, prefixes, and dependencies match existing patterns.
2. Check Pydantic model fields, aliases, defaults, validators, and version-specific syntax.
3. Verify auth and authorization are explicit on protected endpoints.
4. Check async code for blocking calls and missing timeouts.
5. Inspect database transaction and session lifecycle.
6. Validate error handling returns correct status codes and safe messages.
7. Check public functions and route helpers for parameter and return type hints.
8. Check dependency versions for pinning and lockfile consistency.
9. Check retries, polling, background tasks, and recursive flows for explicit bounds.
10. Run targeted tests with the project's FastAPI test pattern, or exercise the endpoint locally.

## Security Checks

- Never trust user input in SQL, paths, shell commands, redirects, templates, or external request URLs.
- Confirm secrets come from configuration, not code.
- Confirm sensitive fields are redacted from logs and user-facing errors.
- Check CORS, cookies, tokens, and headers when auth/session behavior changes.
- Flag insecure defaults such as wildcard CORS, `verify=False`, debug mode, insecure cookies, and disabled CSRF.

## Python Quality Checks

- Prefer specific exceptions over bare `except` or broad `except Exception`.
- Avoid `except: pass` and silent fallback behavior.
- Do not raise generic `Exception` for domain errors.
- Prefer idiomatic constructs: `if items:`, `enumerate`, direct dict iteration, context managers for resources.
- Keep business logic, database I/O, and external service calls separable enough to test.

## Evidence To Report

- Routes and dependencies inspected.
- Test or endpoint command run.
- Pydantic/FastAPI version assumptions verified.
- Type hints and dependency pinning status.
- Retry/timeouts and logging/error exposure risks.
- Remaining auth, database, or async risks.
