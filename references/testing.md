# Workflow: Testing

Goal: tests that would catch real regressions, written in the project's existing style.

## 1. Learn the setup
- Test framework, folder layout, naming, fixtures/factories, mocking approach, how tests run locally and in CI.
- Run the existing suite first so you know the baseline (and which tests were already failing).

## 2. Decide what to test
- Start from behaviour and risk, not from coverage numbers.
- For each unit: happy path, each documented failure path, boundaries (empty, one, many, max), invalid input, and any bug that was fixed (regression test).
- Prefer the lowest level that can catch the failure: unit → integration → end-to-end.

## 3. Write good tests
- One behaviour per test; the name says what and when ("returns empty list when API responds 404").
- Arrange / Act / Assert, readable without scrolling.
- Assert on outcomes (returned values, state, rendered output, persisted data), not just on mocks being called.
- Mock at boundaries (network, clock, filesystem, randomness), not the code under test.
- Deterministic: no real time, network or order dependence.

## 4. Prove the test can fail
- For a new test, break the code briefly (or check it fails before the fix) and confirm the test goes red. Mention that you did.

## 5. Report
- Tests added, what each protects, the command you ran and the result.
- Gaps you knowingly left, and why.
- Remember: a green suite proves only what it covers.
