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
