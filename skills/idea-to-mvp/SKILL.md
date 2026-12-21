---
name: idea-to-mvp
description: Turn a rough product or project idea into a one-page brief, covering problem, target user, current alternative, the smallest useful version (MVP), what to leave out, a definition of done, a simple tech choice and a first-week plan. Use when the user says "I have an idea", "help me shape this idea", "what's the MVP", "how would I start building this" or describes an app, tool, side project or business idea they want to build. Not for ideas the user only wants brainstormed (use give-me-five) or stress-tested (use pre-mortem).
---

# Idea to MVP

Side projects usually stall in one of two ways: they try to do everything and
never ship, or coding starts before anyone decides what "done" means. This
skill cuts the idea down to the smallest version worth building and gives it
a finish line.

## When to use it

- "I have an idea for...", "help me shape this", "what's the MVP?", "how
  would I start building this?"
- The user describes an app, tool, product or side project they want to make.

## How to run it

1. **Interview briefly, one question at a time.** Skip anything already
   known. Usually two to four questions:
   - Who exactly is it for? (one specific type of person)
   - What do they do today instead?
   - What made you want this? (a personal itch is a strong signal)
   - How much time can you put in per week, and is there a deadline?

2. **Write the brief.**

   ```
   Problem:      one sentence, in the user's words, not the solution's
   Who:          one specific type of person, not "everyone"
   Today they:   the current alternative (if "nothing", question whether
                 the problem is real or just not painful enough)
   MVP:          at most 3 core features, written as user actions
                 ("log a mood in 2 taps")
   Not now:      features deliberately left out, so it's easy to say no
   Done means:   a testable finish line ("I use it daily for a week",
                 "10 friends installed it")
   Tech:         the simplest stack that works, preferably one the user
                 already knows; no new framework unless it's the point
   Riskiest part: the piece most likely to fail or take longest
   Week 1:       5 to 7 concrete tasks, the first one doable today
   ```

3. **Build the risky part first.** Recommend building or testing the
   riskiest part first: a technical spike, a quick prototype, or asking five
   potential users.

4. **Push back on scope creep.** If the user adds features, ask whether each
   is needed to reach "Done means". If not, it goes under "Not now".

## Guidelines

- Prefer manual over automated for an MVP: a spreadsheet, a shared note or a
  human doing the step is fine at first.
- Prefer one platform. "Android first" beats "Android, iOS and web".
- If the idea is really a feature of an existing app, say so. A shortcut or
  a script may beat building a new app.
- Afterwards, offer `pre-mortem` for a reality check, or `break-it-down` for
  the next milestones.

## Example

> **User:** I want an app that reminds me to drink water but in a fun way.
>
> **Claude:** Question 1: Is this mainly for you, or for a group, like friends
> or coworkers?
>
> **User:** Just me for now.
>
> **Claude:**
> Problem: I forget to drink water during work and only notice when I have a headache.
> Who: me, a desk worker who ignores generic reminders.
> Today I: ignore phone reminders after day two.
> MVP: (1) a reminder every 90 minutes during work hours, (2) one tap to log
> a glass, (3) a playful message that changes with the day's count.
> Not now: streaks, friends, smartwatch, stats screens.
> Done means: I use it every workday for two weeks.
> Tech: Android, Kotlin, local storage only.
> Riskiest part: whether "fun" messages actually stop me ignoring reminders.
> Week 1: write 20 messages first (today, 15 minutes), ...
