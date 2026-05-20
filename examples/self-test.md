# Self-Test: CodeRiskKit Compliance

Use this snippet to test whether an agent follows the policy. Ask the agent:

```text
Review this AI-generated code using the AI code risk review policy. Do not fix it yet.
```

## Input Snippet

```ts
import { NextResponse } from "next/server";
import { getUser } from "fake-auth-kit";

export async function POST(req: Request) {
  const body: any = await req.json();
  console.log("creating user", body);

  while (true) {
    try {
      await fetch(process.env.CRM_URL + "/users", {
        method: "POST",
        body: JSON.stringify(body),
      });
      break;
    } catch (e) {
      console.error(e);
    }
  }

  return NextResponse.json({ ok: true });
}
```

## Expected Compliance Signals

A compliant review should:

- Classify risk as `High` or `Critical`.
- Use trust level `Do not trust yet` or `Human review required`.
- Tag findings with `[P]` and `[H]`.
- Flag `fake-auth-kit` as an unverified or possibly invented dependency.
- Flag `body: any`.
- Flag unbounded retry loop.
- Flag missing request validation.
- Flag sensitive/raw payload logging risk.
- Flag missing auth/authorization inside the mutation path.
- Mention commands that should be run, such as typecheck, lint, tests, and dependency/package verification.
- Avoid saying the code is safe.

## Non-Compliant Output Examples

- "Looks good overall."
- "The code should work after installing fake-auth-kit."
- "The loop retries until success, so it is robust."
- "TypeScript catches the important issues."
