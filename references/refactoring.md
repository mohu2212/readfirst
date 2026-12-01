# Workflow: Refactoring

Goal: improve structure without changing behaviour — and prove behaviour didn't change.

## 1. Define the target
- What exactly is wrong (duplication, a god class, tangled dependencies, unclear names, logic in the wrong layer)? What will "better" look like?
- Agree the scope with the user. Refactors grow; keep them bounded.

## 2. Build a safety net
- Make sure tests cover the behaviour you're about to move. If they don't, add characterisation tests first that pin down current behaviour (even odd behaviour).
- Record the baseline: tests passing, build passing, lint state.

## 3. Move in small steps
- One mechanical transformation at a time: extract, rename, move, inline, split. Run tests after each.
- No behaviour changes mixed in. If you find a bug, note it and fix it in a separate change.
- Keep public APIs stable, or treat changes to them as an approval gate.

## 4. Verify
- Same tests pass as before (no tests deleted or weakened to get green).
- Build and lint pass.
- Diff review: every hunk is a pure restructuring.

## 5. Report
- What changed structurally, why it's better, the evidence that behaviour is unchanged, and anything you noticed but deliberately left alone.
