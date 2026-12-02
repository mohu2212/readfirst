# Investigation report

**Symptom:** <what the user sees, with error text>
**Expected:** <what should happen>

## Root cause
<one or two sentences: what is wrong, where, and why it produces the symptom>

**Confidence:** high / medium / low — <why>

## Evidence
- Verified: <command/test/repro you ran> → <what you observed>
- Inferred: <what the code shows, with file:line>
- Ruled out: <hypothesis> — <why>

## Fix
<what you changed and why this is the right layer to fix it>

**Files changed:**
- `path/to/file` — <one line>

## Verification
- Verified: <tests run and results; repro re-run>
- Not verified: <what you couldn't check and how to check it>

<!-- Only when the source of truth is a visual editor (e.g. FlutterFlow) -->
**Change in the editor:** <page> → <widget> → <action / property>, or Custom Code `<file>` / `<function>` — write "Not identified" for any part the evidence doesn't show
**Confirm on device:** open <screen> → <exact user action> → expect <result> (device / environment: <if known>)

## Open items
- <remaining risks, related issues found but not fixed, follow-ups>
