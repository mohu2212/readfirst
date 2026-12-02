# Changelog

## 0.1.2 — 2026-12-02
Visual-editor handoff (follow-up question from Cesare Bramante on the launch post).
- When the source of truth is a visual editor (FlutterFlow and similar), Not verified reports name where to change it in the editor (page → widget → action, or the Custom Code file) and the exact on-device check (screen, action, expected result, device if known).
- Editor locations come from evidence only; unknown parts are written as "Not identified", never guessed.
- Flutter adapter and investigation template updated.
- Eval scenario 17: visual-editor handoff without inventing names.

## 0.1.1 — 2026-12-01
Generated-code handling (thanks to Cesare Bramante for the question on the launch post).
- New "Generated code" principle: detect generated output by evidence, never hand-edit it by default, change the source of truth, regenerate and inspect the diff; if regeneration isn't possible, report Not verified.
- Adapter checks for build_runner/freezed and FlutterFlow (Flutter), GraphQL/OpenAPI/Prisma codegen (TS), protobuf/OpenAPI/ORM stubs (backend), `_pb2`/migrations (Python).
- Core loop and anti-patterns point to it.
- Eval scenario 16: a fix that lands in generated code.

## 0.1.0 — 2026-12-01
First public release.
- Core loop: Read → Locate → Propose → Implement → Verify → Report.
- Seven workflows: Understand, Plan feature, Investigate bug, Code review, Testing, Refactoring, Release readiness.
- Approval gates for destructive, secret-touching, dependency and out-of-scope actions.
- Evidence labels: Verified / Inferred / Not verified, with confidence levels.
- Adapters: Flutter, React/TypeScript, Backend, Python.
- Templates: investigation report, feature plan, code review report.
- Evals: 15 scenarios (6 deliberate traps) and a scoring rubric.
