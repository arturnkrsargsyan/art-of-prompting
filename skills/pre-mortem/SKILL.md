---
name: pre-mortem
description: Stress-test an idea, plan or project by imagining it has already failed and explaining why, then finding the riskiest assumption and cheap ways to test it. Use when the user says "pre-mortem", "poke holes", "devil's advocate", "what could go wrong", "be brutally honest" or "tear this apart" about an idea, plan, product, project or decision. Do not run unasked every time the user shares an idea.
---

# Pre-mortem

People, and AI models, are good at backing ideas and bad at criticising their
own. A pre-mortem flips that: assume the idea has already failed and explain
why. Treating failure as a fact rather than a possibility makes it easier to
name real risks instead of vague ones. The technique comes from decision
research (Gary Klein's "project pre-mortem").

## When to use it

- The user says "pre-mortem", "poke holes", "devil's advocate", "what could go
  wrong", "be brutally honest", "tear this apart".
- The user is about to commit time or money to an idea and asks for a reality check.

Don't run it unasked whenever the user shares an idea; that gets draining.
After a big plan you may offer it in one line ("Want a pre-mortem on this?").

## How to run it

1. **Restate the bet.** One line: what the idea is and what success looks
   like. If success is undefined, propose a concrete one ("50 weekly users by
   June") and judge against that.

2. **Write the failure story.** "It's six months from now and this failed.
   Here's why." List 5 to 7 specific causes, spread across:
   - **Demand:** nobody wanted it, or not enough to change their habits.
   - **Execution:** it was harder to build or run than expected.
   - **Resources:** money, time or skills ran out.
   - **Competition:** an existing alternative or "doing nothing" won.
   - **Distribution:** people who would want it never heard of it.
   - **Motivation:** the owner lost interest (often the real cause for side projects).

   Make each cause specific to this idea, not a generic risk.

3. **Rank them.** Mark each cause's likelihood and impact (high / medium /
   low), and pick the top 2 or 3.

4. **Name the riskiest assumption.** The one belief that sinks everything if
   it's wrong ("people will log their mood daily without being reminded").

5. **Find cheap tests.** For each top risk, one way to test or reduce it in a
   day or less, for little or no money: talk to 5 people, a landing page, a
   paper prototype, a one-week manual version, a quick technical spike.

6. **Verdict.** One of: **Go**, **Go with changes** (say which), or
   **Rethink** (say what would have to be true to proceed). Be honest, not
   harsh: the goal is a better idea, not a crushed one.

## Output format

```
The bet: ...
How it failed:
1. [Demand, high/high] ...
...
Top risks: #1, #4
Riskiest assumption: ...
Cheap tests:
- ...
Verdict: Go with changes: ...
```

## Example

> **User:** Pre-mortem: a mood-tracking app with Home Screen widgets.
>
> **Claude:** The bet: people track their mood daily because the widget makes
> it effortless. Success: 100 people still logging after 30 days.
>
> How it failed:
> 1. [Demand, high/high] People logged for a week, then stopped. Mood
>    tracking has notoriously low retention.
> 2. [Competition, high/medium] Dozens of free mood apps exist. "Has a
>    widget" wasn't a reason to switch.
> 3. ...
>
> Riskiest assumption: a widget alone fixes the drop-off.
> Cheap test: ask 10 people who tried a mood app why they stopped, before
> building anything else.
>
> Verdict: Go with changes. Find the reason people quit and design around
> that first.
