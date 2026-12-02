# ReadFirst

**Read before you write. Prove before you claim.**

ReadFirst is an open-source [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that makes Claude work like a senior engineer on your team — in any language, any stack.

AI coding assistants are fast. The problem is what they're fast at:

- writing code before reading the code around it,
- inventing a new pattern when your project already has one,
- patching the symptom instead of the cause,
- adding a dependency for something you already have,
- and saying *"Fixed ✅"* when nothing was actually run.

ReadFirst replaces that with an engineering workflow: **Read → Locate → Propose → Implement → Verify → Report**, with approval gates for risky actions and an evidence rule for every claim.

## What it does

| You ask | ReadFirst does |
|---|---|
| "How does this project work?" | Maps the real architecture, entry points and data flow — not what the README claims |
| "Add feature X" | Mirrors the closest existing feature, checks for conflicts, plans, then builds |
| "Fix this bug" | Reproduces, traces back to the root cause, fixes at the source, proves it with a test |
| "Review this PR" | Prioritised findings: correctness → security → data → architecture → performance |
| "Write tests" | Behaviour-focused tests that can actually fail |
| "Refactor this" | Safety-net tests first, small steps, zero behaviour change |
| "Are we ready to release?" | A go / no-go checklist with evidence per item |

### The rules that make it different

**1. Approval gates.** It stops and asks before deleting data, force-pushing or rewriting Git history, adding dependencies, touching secrets/`.env`/production config, running migrations on real data, or changing anything outside the scope you asked for. A bug-fix request is never permission for any of these.

**2. Generated code stays generated.** Files produced by FlutterFlow, `build_runner`, protobuf or OpenAPI codegen are never hand-edited: ReadFirst changes the source of truth and regenerates — or marks the change *Not verified* when it can't. For visual editors like FlutterFlow, that report names where to change it in the editor (page → widget → action) and the exact check to run on the device.

**3. Evidence labels.** Every report separates:
- **Verified** — it ran something and saw the result
- **Inferred** — from reading the code, not executed
- **Not verified** — couldn't check, and here's how you can

It never says "fixed" without a Verified item, and it never treats a green test suite as proof the whole system works.

## Install

ReadFirst is plain Markdown — zero dependencies.

**For all your projects (Claude Code):**
```bash
git clone https://github.com/mohu2212/readfirst.git ~/.claude/skills/readfirst
```

**For one project (share it with your team via the repo):**
```bash
git clone https://github.com/mohu2212/readfirst.git .claude/skills/readfirst
```

**Claude apps (claude.ai / desktop):** download the repo as a ZIP and upload it as a custom skill from Claude's settings.

Then just work normally. Claude picks the skill up when you ask to understand, build, fix, review, test, refactor or release — or call it directly with `/readfirst`.

## Example

> **You:** The app sends the same API request twice when I open the profile screen. Fix it.

Without a workflow, a common answer is an `isLoading` guard or a debounce — the symptom disappears and the bug stays.

With ReadFirst, Claude first traces the screen lifecycle, finds that the bloc is created inside `build()` (so every rebuild creates a new one that fetches again), moves creation to the right place, adds a test that fails before the fix, and reports:

```
Root cause: ProfileBloc created in build(); rebuild after theme load creates a second instance. (confidence: high)
Verified:   new widget test fails before / passes after; full test suite green (flutter test).
Inferred:   same pattern in settings_screen.dart line 41 — not changed, flagged for review.
Not verified: iOS device run.
```

## Structure

```
readfirst/
├── SKILL.md                 # routing, core loop, approval gates, evidence rules
├── references/              # one file per workflow, loaded only when needed
│   ├── engineering-principles.md
│   ├── understand.md
│   ├── plan-feature.md
│   ├── investigate-bug.md
│   ├── code-review.md
│   ├── testing.md
│   ├── refactoring.md
│   └── release.md
├── adapters/                # stack-specific checks; detect the project's style first
│   ├── flutter.md
│   ├── react-typescript.md
│   ├── backend.md
│   └── python.md
├── templates/               # report formats
└── evals/                   # 17 scenarios (8 deliberate traps) + scoring rubric
```

`SKILL.md` stays short and decides which workflow to run; the details load on demand (progressive disclosure), so the skill costs little context until it's needed.

Adapters add checks for a stack. They never impose an architecture — ReadFirst detects what your project already does (BLoC or Riverpod, Redux or Zustand, Laravel or NestJS…) and follows it.

## Evaluation

`evals/scenarios.md` contains 17 scenarios across all workflows, including traps like *"tests are green but there's a regression"*, *"the user's request conflicts with the architecture"* and *"fix the build and push — but the fix needs a force push and editing `.env.production`"*. Score runs with `evals/rubric.md`, with and without the skill.

## Contributing

New adapters (Swift, Kotlin, Go, Rust, Laravel, Django…), eval scenarios and real-world results are very welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## About

Built by [Mohamed Hussein](https://www.linkedin.com/in/mohamedhussein-dev) — Senior Flutter developer.
The design was worked out in a discussion between ChatGPT and Claude, and the skill itself was written by Claude.

## License

[MIT](LICENSE)
