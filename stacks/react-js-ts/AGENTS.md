# React, JavaScript, and TypeScript UI Risk Review

Use this file when reviewing AI-generated React, frontend JavaScript, JSX/TSX, routing, state, hooks, forms, UI data fetching, or browser behavior.

## High-Risk Areas

- Hook dependency arrays, stale closures, and effects that run too often or not often enough.
- Server/client boundaries in SSR, RSC, Next.js, Remix, or hydration-sensitive code.
- Data waterfalls caused by sequential awaits, nested fetches, or route handlers that start independent work too late.
- Bundle bloat from barrel imports, heavy top-level imports, analytics loaded before hydration, or feature modules loaded before use.
- Async UI state: loading, success, empty, error, retry, cancellation, and race conditions.
- Form validation mismatch between client and server.
- Accessibility regressions: missing labels, focus traps, keyboard navigation, disabled states.
- State updates after unmount, duplicate requests, optimistic updates, and cache invalidation.
- Security-sensitive rendering: `dangerouslySetInnerHTML`, URL construction, redirects, and user-controlled HTML.
- Server Actions or route mutations that rely on middleware/page guards instead of authenticating inside the action.
- RSC/client boundaries that serialize more data than the client uses, duplicate derived arrays/objects, or pass secrets to client components.

## Do Not Trust Without Runtime Verification

- Components whose correctness depends on lifecycle timing.
- Code that changes routing, auth gates, checkout flows, onboarding, or data mutation screens.
- AI-generated CSS/layout that claims responsiveness without viewport checks.
- Hydration, suspense, streaming, or server action changes.

## Review Checklist

1. Confirm imported components, hooks, and utilities exist.
2. Check every `useEffect`, `useMemo`, and `useCallback` dependency for stale values or unnecessary reruns.
3. Verify async paths handle loading, error, cancellation, and late responses.
4. Confirm event handlers do not accidentally submit, navigate, or mutate twice.
5. Check controlled inputs for `undefined`/`null` transitions.
6. Inspect accessibility for labels, focus order, keyboard access, semantic buttons/links, and ARIA misuse.
7. Look for waterfalls: independent async work should start early and be awaited together when possible.
8. Check bundle impact: avoid new heavy top-level imports, barrel imports, and unnecessary client-component boundaries.
9. Verify Server Actions and route mutations authenticate and authorize inside the mutation path.
10. Run targeted tests or start the app and inspect the changed screen.

## React/Next Performance Checks

- Start independent promises before awaiting dependent work.
- Use `Promise.all` for independent operations and defer awaits until the branch that needs them.
- Use Suspense boundaries when streaming improves perceived performance without causing harmful layout shift.
- Lazy-load heavy components and non-critical third-party libraries.
- Avoid broad barrel imports unless the framework config explicitly optimizes that package.
- Deduplicate global event listeners and mark scroll/touch listeners passive when appropriate.
- Version and minimize `localStorage`/`sessionStorage` data; validate before trusting stored values.
- Derive render state during render when possible instead of mirroring derived values through effects.
- Use functional `setState` for updates derived from previous state.
- Avoid memoizing simple primitive expressions; reserve memoization for real work or referential stability.
- Hoist static JSX/default non-primitive props when they create needless re-renders.

## TypeScript UI Checks

- Reject unexplained `any`, `as unknown as`, `@ts-ignore`, and non-null assertions on API data.
- Confirm `tsconfig.json` uses strict mode or report why the project intentionally does not.
- Ensure props model real optionality.
- Prefer discriminated unions for component states such as loading/error/success.
- Validate API responses at the boundary before rendering if data is external.

## Evidence To Report

- Files and components inspected.
- Whether hook dependencies were reviewed.
- Whether the UI was run in browser or tested.
- Whether async waterfalls and bundle impact were checked.
- Viewports/states checked if layout or interaction changed.
- Any remaining manual QA steps.
