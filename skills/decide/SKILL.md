---
name: decide
description: Help the user make a decision between options and commit to a clear recommendation instead of "it depends". Frames the decision, sets weighted criteria, scores options in a table, runs gut-checks (reversibility, regret, coin flip, what would change my mind) and ends with a recommendation and its main risk. Use when the user says "help me decide", "A or B?", "should I...", "I can't choose between", "which one should I pick", for job offers, tools, frameworks, purchases, ideas to pursue or plans.
---

# Decide

Asked "A or B?", AI usually lists pros and cons for both and leaves the user
where they started. This skill commits to an answer. A scoring table makes
the trade-offs visible, and gut-checks catch what the table misses: what the
user actually cares about.

## When to use it

- "Help me decide", "A or B?", "should I...?", "I can't choose between...",
  "which one should I pick?"
- Choosing between job offers, tools, frameworks, purchases, ideas, plans.

For trivial or easily reversible choices, give a quick recommendation with
one reason instead of running the full method.

## How to run it

1. **Frame it.** One or two lines: what exactly is being decided and by when.
   Check for missing options: "neither", "wait", "do a small test first", or
   a combination of the options. Add any that are realistic.

2. **Criteria and weights.** Ask what matters most, one question at a time if
   it isn't clear. Suggest criteria the user may be missing (cost, time,
   learning, risk, fit with long-term goals, how it feels day to day). Settle
   on 3 to 5 criteria with weights that add up to 100%.

3. **Score.** A table scoring each option 1 to 5 on each criterion, with a
   short reason for each score, and a weighted total.

   ```
   | Criterion (weight) | Option A        | Option B        |
   |--------------------|-----------------|-----------------|
   | Learning (40%)     | 5: new stack    | 3: same as now  |
   | Salary (30%)       | 3               | 5               |
   | ...                |                 |                 |
   | Weighted total     | 4.1             | 3.8             |
   ```

4. **Gut-checks.**
   - **Reversibility:** how hard is it to undo? Easy to undo means decide
     fast and move on; hard to undo deserves more care.
   - **Regret test:** which choice would you regret not making in five years?
   - **Coin flip:** "Imagine a coin picked A. Relieved or disappointed?" The
     reaction shows a preference the weights may have missed.
   - **What would change my mind:** the one fact that would flip the result,
     and whether it can be checked before deciding.

5. **Recommend.** "Go with A." Then the main reason in one line, the main
   risk to watch, and if useful the first step to act on it. If the
   gut-checks disagree with the table, say so openly: usually the weights are
   wrong, so adjust them with the user rather than ignoring their gut.

## Guidelines

- Always give a recommendation. "It depends" is allowed only with exactly
  what it depends on and which way each answer points.
- Use the user's numbers and facts. Don't invent salaries, prices or benchmarks.
  If a key fact is missing, ask for it or mark the score as an estimate.
- For financial, legal or medical decisions, help structure the thinking,
  and suggest checking specifics with a qualified professional.

## Example

> **User:** Should I build my next app in Kotlin or try Flutter?
>
> **Claude:** Deciding: which stack for the next app, before you start next week.
> An option to add: build a one-day Flutter spike first.
>
> Question 1: What matters most: shipping fast, learning something new, or
> reaching iOS users too?
>
> *(after the answers, the table and the gut-checks)*
>
> Recommendation: Kotlin for this app. Shipping fast weighs most for you, and
> you already know it. Main risk: no iOS version. If iOS becomes a goal,
> revisit with the Flutter spike.
