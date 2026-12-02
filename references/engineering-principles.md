# Engineering principles

These apply to every workflow. They are short on purpose.

## Respect what exists
- The codebase is the spec for style. Match its structure, naming, formatting, error handling and test style even if you'd choose differently.
- Before proposing a new pattern, find out why the current one exists (comments, commit messages, ADRs, README). If you still think it should change, propose it separately — don't smuggle it into a bug fix.
- Inconsistency already in the project is information: find which style is newer or more common and follow that.

## Keep changes small and local
- Smallest diff that fully solves the problem.
- One concern per change. Formatting, renames and refactors go in their own change.
- Don't touch files you don't need to. Don't reformat lines you didn't change.

## Generated code
Some files are produced by a tool (FlutterFlow, `build_runner`/freezed/json_serializable, protobuf/gRPC, OpenAPI/GraphQL codegen, ORM clients, scaffolders). Edits to them are overwritten on the next build.
- **Detect** generated output by evidence, not folder names alone: "GENERATED CODE – DO NOT MODIFY"-style headers, `part '*.g.dart'` / `*.freezed.dart`, codegen config (`build.yaml`, `codegen.yml`, `openapitools.json`, `buf.gen.yaml`, `prisma/schema.prisma`), tool-owned folders, `.gitignore`/linguist entries, and build scripts.
- **Never edit generated output directly** by default. Find the source of truth (the annotated class, schema, spec, `.proto`, or the tool's own UI / custom-code area) and change that.
- **Regenerate** with the project's own command, then inspect the resulting diff — confirm the generated change is what you intended and nothing unrelated moved.
- If you cannot regenerate (tool is a GUI like FlutterFlow, missing CLI, no access), report the change as **Not verified** and tell the user exactly what to regenerate and what to check.
- When the source of truth is a **visual editor** (FlutterFlow and similar), the Not verified report must point into the editor and to the device:
  - **Where to change it:** the path inside the editor — page → widget → action / property, or the Custom Code file and function. Name only what the evidence shows (generated file names, widget keys, route names, the user's description). If you can't identify a part, write **Not identified** for it — never guess a page or widget name.
  - **How to confirm it:** the screen to open, the exact action the user performs, the expected result, and the device or environment if known.
- Exception: edit generated files directly only when the project's documented workflow explicitly requires it — and say so in the report.

## Dependencies
- Prefer the standard library and what the project already uses.
- A new dependency needs a reason: what it replaces, its maintenance status, licence and size. Ask first.

## Errors
- Handle errors where you can do something meaningful; otherwise let them propagate with context.
- Never swallow an exception silently. Never replace a specific error with a generic one.
- User-facing messages and logs are different things.

## Data and safety
- Validate input at boundaries (API, user input, files, env).
- Treat secrets as untouchable: don't read them into output, don't commit them, don't move them.
- Anything irreversible — deletes, migrations, force pushes — goes through an approval gate.

## Honesty
- Distinguish Verified / Inferred / Not verified (see SKILL.md).
- "I don't know yet" plus a plan to find out beats a confident guess.
- If the user's request conflicts with the architecture, security or their own stated goal, say so before doing it.
