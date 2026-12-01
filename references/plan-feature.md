# Workflow: Plan and implement a feature

Goal: turn a request into a change that fits the existing system, then build it.

## 1. Clarify
- Restate the feature in one or two sentences, including what is out of scope.
- List assumptions. Ask only the questions whose answers would change the design (data shape, permissions, offline behaviour, platforms, backwards compatibility).

## 2. Study the neighbourhood
- Find the closest existing feature and copy its shape: folder layout, layers, naming, state handling, error handling, tests.
- Identify every place the feature touches: models, APIs, DB schema, UI, permissions, analytics, translations, docs, config.

## 3. Check for conflicts
- Does the request fight the architecture (e.g. UI calling the database directly in a layered app)? Say so and offer the in-pattern alternative.
- Does it break public contracts (API responses, DB schema, stored files, events)? That's an approval gate.
- Does it need a new dependency? Approval gate.

## 4. Write the plan
Use `templates/feature-plan.md`. Include: files to add/change, data and API changes, edge cases, error states, migration/rollout notes, test plan, risks. For anything beyond a small change, wait for the user to approve the plan.

## 5. Implement
- Build in thin vertical slices that each compile and pass tests.
- Edge cases to always consider: empty, null/missing, very large, duplicate, concurrent, slow/failed network, permission denied, unauthenticated, localisation/RTL, time zones.
- Follow the adapter for the stack if there is one.

## 6. Verify and report
- Run tests, build and lint. Add tests for the new behaviour (see `testing.md`).
- Read the full diff once before reporting.
- Report with Verified / Inferred / Not verified and list follow-ups you deliberately left out.
