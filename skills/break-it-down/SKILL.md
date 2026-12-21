---
name: break-it-down
description: Turn a big, fuzzy or intimidating goal into milestones and concrete 15-to-60-minute tasks, with a first step small enough to start right now. Use when the user says "break this down", "where do I start", "I'm overwhelmed", "I keep putting this off", "make me a plan for this", or describes a large goal (launch an app, redo a portfolio, move house, learn a skill) without a plan.
---

# Break it down

Big tasks get put off because the next step is unclear, not because they're
hard. "Publish the app" isn't something you can sit down and do; "write the
80-character store description" is. Starting is the hardest part, so the
most valuable output is a first step small enough to begin immediately.

## When to use it

- "Break this down", "where do I start?", "I'm overwhelmed", "I keep putting
  this off", "make me a plan for this".
- A large goal described without a plan.

## How to run it

1. **Define done.** Restate the goal as a finished, visible result: "The app
   is live on the Play Store and installable", not "work on the app".

2. **Ask only what changes the plan.** At most one or two questions, one at
   a time: the deadline, the time available per week, or what's already done.
   Skip the questions if the answers are clear.

3. **Milestones.** Split the goal into 3 to 6 milestones, each with a
   visible result ("store listing ready", "closed testing running").

4. **Tasks for the first milestone only.** Break the first milestone into
   tasks of 15 to 60 minutes. Each task:
   - starts with a verb ("Write", "Create", "Send", "Decide"),
   - has a clear "done" you can check,
   - needs no decision that hasn't been made yet. If it does, make
     "Decide X" its own task.

   Don't break down later milestones yet. Plans change; detail them when
   you get there.

5. **Mark the first step.** Pick one task that takes under 15 minutes,
   depends on nothing else, and can be started right now. Put it at the top.

6. **Flag what you're waiting on.** Items with waiting time (account
   approvals, reviews, someone's reply, shipping) go in a "Start early" list
   so the wait runs in parallel.

7. **Reality check.** If the user gave a deadline and time per week, estimate
   roughly whether it fits. If it doesn't, say so plainly and suggest what to
   cut or move.

## Output format

A checklist the user can paste into a to-do app or a note:

```
Goal: <done state>

Start now (under 15 min):
- [ ] ...

Start early (has waiting time):
- [ ] ...

Milestone 1: <result>
- [ ] ...
- [ ] ...

Next milestones (detailed later):
2. ...
3. ...
```

When the user finishes a milestone or says "next", break down the next one
the same way.

## If the user is stuck rather than overwhelmed

If they keep putting off one specific task, ask what makes it unpleasant
(unclear, boring, scary, or waiting on someone) and shrink the first step
further: "open the file and write one sentence" is a fine first step.

## Example

> **User:** I need to get my app on the Play Store and I don't know where to start.
>
> **Claude:** Goal: the app is live on the Play Store and installable.
>
> Start now (under 15 min):
> - [ ] Create a Play Console developer account (one-time fee; identity
>   verification can take days).
>
> Start early:
> - [ ] Identity verification: started with the account above.
> - [ ] Closed testing with testers: new personal accounts usually need a
>   testing period before production. Check the current requirement in Play Console.
>
> Milestone 1: store listing ready
> - [ ] Write the short description (80 characters)
> - [ ] Write the full description
> - [ ] Take 4 phone screenshots
> - [ ] Create the 512x512 icon and the feature graphic
> - [ ] Write and host a privacy policy page
>
> Next milestones: 2. Signed release build  3. Closed testing  4. Production release
