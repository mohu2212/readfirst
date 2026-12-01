# Workflow: Investigate a bug

Goal: find the root cause with evidence, fix it at the source, prove the fix.

## 1. Pin down the symptom
- Exact error, stack trace, logs, inputs, environment, version, frequency. What changed recently?
- Expected vs actual behaviour in one sentence each.

## 2. Reproduce
- Find the smallest reliable repro: a failing test, a script, a command, or exact UI steps.
- If you can't reproduce, say so, and continue with lower confidence. Don't pretend.

## 3. Trace, don't guess
- Follow the path from the symptom backwards: call sites, lifecycle, state transitions, data source.
- Read the code that actually runs (check which implementation, which config, which environment).
- Use `git log` / `git blame` on suspect lines to see what changed and why.

## 4. Form hypotheses and test them
- List 2–4 candidate causes with the evidence for and against each.
- Eliminate them with cheap checks: a log line, a breakpoint, a unit test, a print of the actual value.
- Stop when one cause explains **all** the observed symptoms. If it explains only some, keep going.

## 5. Propose the fix
- State the root cause, the fix, why it's the right layer to fix it in, and its blast radius.
- Reject symptom patches: extra null checks, retries, sleeps, broad `catch`, disabling a test — unless you explain why the real fix is out of reach and label it a workaround.

## 6. Fix and verify
- Write a test that fails before the fix and passes after, where practical.
- Run the related test suite, not just the new test, to catch regressions.
- Re-run the original repro.

## 7. Report
Use `templates/investigation-report.md`: symptom, root cause, evidence, fix, files changed, verification (what you ran and saw), confidence, remaining risks.

## Common root-cause families
- Lifecycle: things initialised or subscribed twice, disposed too early, rebuilt unexpectedly.
- State: stale cache, shared mutable state, race between async calls, missing `await`.
- Data: unexpected null/empty, wrong type or format, time zone, encoding, locale.
- Environment: wrong config/env file, version mismatch, feature flag, platform difference.
- Contract: API/schema changed on one side only.
