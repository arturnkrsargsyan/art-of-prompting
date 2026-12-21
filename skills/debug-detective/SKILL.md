---
name: debug-detective
description: Debug by evidence instead of guesses. Gather the facts, reproduce the bug, list ranked possible causes, test them one at a time, make the smallest root-cause fix, verify it and explain what was wrong. Use when the user shares an error, stack trace, crash, failing test, build failure or unexpected behaviour, or says "it's broken", "debug this", "why doesn't this work" or "this used to work".
---

# Debug detective

The most common way AI debugging goes wrong: jump to a fix, change something
that looks suspicious, watch the error move, repeat. After three rounds the
code is worse and the bug is still there. This skill works like a
detective: gather facts, reproduce the bug, test each possible cause, then fix.
That is slower for one step and much faster overall.

## When to use it

- An error message, stack trace, crash log, failing test or build failure.
- "It's broken", "debug this", "why doesn't this work?", "this used to work".
- Behaviour that differs from what the user expected.

For an obvious one-line typo, just fix it and say what it was.

## How to run it

1. **Gather facts before touching code.**
   - The exact error text and where it appears (build, runtime, test, which device).
   - Expected vs. actual behaviour.
   - What changed recently: code, dependencies, SDK or toolchain versions,
     config, OS, environment. Check `git log` / `git diff` when available.
   - Read the relevant code, logs and config. Don't guess from the error message alone.

2. **Reproduce it.** Find the shortest reliable way to trigger the bug (a
   command, a test, a sequence of taps). If you can't reproduce it, say so
   and gather more facts instead of guessing.

3. **List possible causes.** Two to four explanations, ranked by
   likelihood, each with the evidence for and against it. Include the boring
   ones: version mismatches, caches, stale builds, environment differences,
   wrong file, wrong branch.

4. **Test one at a time, cheapest first.** For each cause, a quick check that
   confirms or rules it out without changing behaviour: a log line, a
   breakpoint, a smaller reproduction, `git bisect`, checking a version,
   clearing a cache. Report what each check showed.

5. **Fix the root cause.** Make the smallest change that fixes the actual
   cause. Don't mask the symptom:
   - no empty `catch` blocks that swallow the error,
   - no null checks added without knowing why the value is null,
   - no sleeps or retries to hide a race condition,
   - no disabling the failing test.

6. **Verify.** Re-run the reproduction, then the related tests or the build.
   Where practical, add a test that would have caught the bug.

7. **Explain briefly.** Two or three lines: what was wrong, why it happened,
   what fixed it. Add anything worth knowing to avoid it next time.

## Rules

- **One change per attempt.** Never change several things at once; you won't
  know which one mattered.
- **Two strikes, step back.** If two fix attempts fail, stop guessing. Go
  back to step 1, question your assumptions and gather more facts.
- **Say what you don't know.** If the cause is still uncertain, say so and
  give the next check, rather than presenting a guess as the answer.
- **Undo failed experiments** before trying the next one, so changes don't pile up.

## Example

> **User:** Build fails after updating Android Studio: "Dependency requires
> libraries to compile against version 37 or later."
>
> **Claude:** Facts: the error names the compile SDK, not your code, and it
> started right after the update, so a newer library version is the likely
> trigger.
> Possible causes: (1) a dependency was bumped and now needs compileSdk 37
> (likely), (2) the SDK 37 platform isn't installed (possible), (3) a stale
> Gradle cache (less likely).
> Check 1: the error names `androidx.core:1.18`, and `git diff` shows it was
> bumped. Confirmed.
> Fix: set `compileSdk = 37` in `app/build.gradle.kts` (targetSdk can stay
> as is). Build passes.
> What happened: the library update raised its minimum compile SDK. Compile
> SDK only affects which APIs you build against, not which devices can run the app.
