# Golden Example Review

This is an example of a compliant review for `examples/self-test.md`.

```md
Risk: Critical
Trust Level: Do not trust yet
Evidence:
- Files inspected: provided route handler snippet only
- Commands run: none; snippet-only review
- Runtime checks: none

Findings:
- [P] `fake-auth-kit` is imported without dependency or version evidence. Verify it exists in `package.json` and the lockfile before trusting this code.
- [P] `body: any` bypasses TypeScript safety for external request data. Request bodies should be parsed as `unknown` and validated with the project's schema pattern.
- [P] `while (true)` retries the CRM request forever and has no max attempts, backoff, timeout, or cancellation. This can hang the request and overload the CRM.
- [H] The route appears to create or sync a user but performs no visible authentication or authorization in the mutation path.
- [H] `console.log("creating user", body)` may log sensitive user data or raw request payloads.
- [H] The fetch call has no content type header, timeout, response status check, or error mapping.
- [H] The endpoint returns `{ ok: true }` even if the CRM accepts invalid data or returns an unexpected response shape.

Unverified Assumptions:
- Whether this is a Next.js route handler and which Next.js version is installed.
- Whether auth is enforced elsewhere; this still needs verification inside the mutation path.
- Whether `CRM_URL` is validated at startup and safe from SSRF-style misuse.
- Whether the project has a request validation library such as Zod or Valibot.

Required Next Step:
- Block merge until dependency evidence, request validation, bounded retry behavior, auth/authorization, logging redaction, and targeted route tests are added. Run typecheck, lint, route tests, and package verification before reassessing trust.
```
