# Workflow: Code review

Goal: find the problems that matter, explain them, and suggest concrete fixes. Not a style lecture.

## 1. Understand the change
- What is it supposed to do? Read the PR description, linked issue, or ask.
- Read the full diff, then the surrounding code of each changed area. Review behaviour, not only lines.

## 2. Check, in priority order
1. **Correctness** — does it do what it claims? Edge cases, error paths, off-by-one, null/empty, concurrency, async ordering.
2. **Security** — injection, missing authz/authn checks, secrets in code or logs, unsafe deserialisation, unvalidated input, insecure storage, overly broad permissions.
3. **Data safety** — migrations reversible? destructive operations guarded? backwards compatibility of APIs and stored data?
4. **Architecture fit** — follows the project's existing layers and patterns? new coupling? logic in the wrong layer?
5. **Performance** — N+1 queries, work inside loops or build methods, unbounded lists, missing pagination, memory leaks, unnecessary rebuilds.
6. **Tests** — do they cover the new behaviour and its failure modes? Can they fail?
7. **Maintainability** — naming, duplication, dead code, unclear intent. Lowest priority.

## 3. Write findings
Use `templates/code-review-report.md`. For each finding:
- **Severity**: Blocker / Major / Minor / Nit.
- **Where**: file and line.
- **What and why**: the concrete failure scenario ("if X is empty, Y crashes because…").
- **Suggested fix**: code or a precise description.
- **Evidence label**: Verified (you ran it) or Inferred (from reading).

## Rules
- Don't flag something as a bug unless you can describe how it fails.
- Don't demand changes that only reflect your taste when the project's style is consistent.
- Say what's good, briefly, if it's genuinely good. No padding.
- If you found nothing serious, say so plainly.
