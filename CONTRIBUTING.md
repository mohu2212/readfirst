# Contributing to ReadFirst

Thanks for helping. ReadFirst is Markdown only, so contributing is mostly writing clearly.

## Good contributions
- **Adapters** for stacks we don't cover yet (Swift/iOS, Kotlin/Android, Go, Rust, Laravel, Django, Spring, .NET…). Copy the shape of `adapters/flutter.md`: *detect first, then follow*, a short list of checks that catch real bugs, and how to verify.
- **Eval scenarios** — especially traps where AI assistants commonly fail. Each needs a setup, the prompt, and a clear pass condition.
- **Eval results** — run `evals/scenarios.md` on real repos with and without the skill and share the scores.
- **Fixes** to workflows when you see the skill do something a senior engineer wouldn't.

## Rules
- Keep `SKILL.md` short. It routes; details belong in `references/` or `adapters/`.
- Adapters must not impose an architecture or library. They detect and follow the project.
- Every new instruction should change behaviour. If it's something Claude already does well, leave it out.
- No dependencies, scripts that phone home, or tracking.
- One topic per pull request. Describe what behaviour changes and how you checked it.

## Reporting issues
Open an issue with: the prompt, the stack, what ReadFirst did, and what a senior engineer would have done instead.
