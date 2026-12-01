# Adapter: React / TypeScript / frontend

**Detect first, then follow.** Framework (React, Next.js app vs pages router, Vite, Remix, Vue/Angular if present), state (local state, Context, Redux/RTK, Zustand, Jotai, React Query/SWR), styling (CSS modules, Tailwind, styled-components), forms, routing and test stack (Jest/Vitest, Testing Library, Playwright/Cypress). Use what's there.

## Checks
- **Generated code**: GraphQL/OpenAPI clients, Prisma client, route trees (TanStack Router), `*.d.ts` from codegen — edit the schema/spec/config and re-run the project's codegen script, then check the diff.
- **Effects**: missing or wrong dependency arrays, effects that should be derived state or event handlers, missing cleanup (subscriptions, timers, abort controllers). Double requests in dev may be React Strict Mode — confirm before "fixing".
- **Data fetching**: race conditions on fast param changes, no abort on unmount, loading/error/empty states rendered, cache keys correct.
- **Rendering**: stable `key`s (not array index for reorderable lists), unnecessary re-renders from new object/function props, expensive work not memoised where it matters.
- **Types**: no new `any` or non-null `!` to silence errors; types reflect real API shapes; narrow unions properly.
- **Server/client** (Next.js etc.): no secrets or server-only code in client bundles; correct `"use client"` boundaries; env vars exposed only with the public prefix when intended.
- **Security**: no `dangerouslySetInnerHTML` with untrusted input, no tokens in `localStorage` if the project uses httpOnly cookies, validate on the server too.
- **Accessibility**: labels for inputs, buttons not divs, keyboard navigation, focus management in modals, colour contrast.

## Verify with
The project's scripts: `tsc --noEmit` / typecheck, lint, unit tests, and build. For UI changes, render it (dev server or Storybook) and say what you actually looked at.
