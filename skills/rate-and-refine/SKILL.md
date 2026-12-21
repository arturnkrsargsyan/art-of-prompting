---
name: rate-and-refine
description: Critique a draft against the user's actual goal, list the specific gaps, then rewrite it to fix only those. Use when the user says "rate it", "rate this", "make it 100", "make it better", "refine this", "what would improve this?" or "critique this", about a draft Claude wrote or one the user pasted. Judges against the audience, objective and tone of the task, not against a vague score. Do not run automatically on every draft.
---

# Rate and refine

The useful part of "rate your own work" is not the number. It is a concrete
list of what would make the draft better, followed by a rewrite that does
exactly that. A self-given score out of 100 is unreliable (models tend to give
themselves around 85 regardless), and "make it 100/100" tends to make drafts
longer and fancier rather than better. So this skill judges the draft against
the real goal and fixes specific gaps.

## When to use it

- The user asks: "rate it", "make it 100", "make it better", "refine this",
  "critique this", "what's wrong with this?", "how can this be improved?"
- It works on drafts Claude wrote and on text the user pastes in.
- Do not run it unasked on every draft. At most, after an important piece,
  offer it in one line ("Want me to rate and refine this?").

## How to run it

1. **Pin down the yardstick.** Take the goal from the conversation: who the
   draft is for (audience), what it must achieve (objective), the context and
   the tone. If an interview happened (see `reverse-prompting`), use those
   answers. If the goal is unclear and the draft isn't yours, ask one short
   question about who it's for and what it should achieve, then continue.

2. **Critique against the yardstick.** List the gaps, most important first.
   Each gap is specific and actionable, and quotes or points to the exact
   part of the draft:
   - Does it achieve the objective? Is the ask or the main point clear and early?
   - Does it fit the audience: what they know, what they care about, their time?
   - Is the tone right?
   - Is anything missing, wrong, vague or unsupported?
   - What can be cut? Repetition, filler, hedging, throat-clearing.
   - Structure and flow: is the order the one the reader needs?

   Keep it to the gaps that matter, usually 3 to 6. Leave out nitpicks that
   would not change how the reader responds.

3. **Give a verdict instead of a score.** One line: "Ready to send", "Close:
   a few fixes", or "Needs rework". If the draft is already strong, say so
   plainly and list only the small fixes, or none. Never invent problems to
   justify a rewrite.

4. **Rewrite, fixing only the gaps.** Unless the user only wanted the critique:
   - Change what the gaps call for and keep what already works, including
     the user's own voice and phrases.
   - Keep it as short as it can be. A refined draft is usually the same
     length or shorter, not longer.
   - Don't add flourishes, extra sections or buzzwords to look improved.

5. **Show what changed.** After the rewrite, add 2 to 4 short bullets naming
   the main changes, so the user can judge them quickly.

If the user says "again" or "rate it again", repeat on the new version. When
the remaining changes would be marginal, say so and stop, rather than
polishing forever.

## Example

> **User:** Make this 100: "Hi Sam, hope you're well! I wanted to reach out
> to see if maybe there's any chance we could possibly look at moving the
> launch, as we've been having some issues. Let me know your thoughts!"
>
> **Claude:** Verdict: needs rework, mainly because the ask is unclear.
>
> Gaps:
> 1. The ask is vague: "look at moving the launch" gives no new date.
> 2. "Some issues" gives Sam nothing to judge the request by.
> 3. Four hedges ("maybe", "any chance", "possibly", "see if") make it sound
>    unsure.
> 4. No deadline for a reply.
>
> Refined:
> "Hi Sam, I'd like to move the launch from 3 March to 17 March. Payment
> testing found two bugs that need a week to fix and a week to retest.
> Could you confirm by Friday whether the new date works for marketing?"
>
> Changes: specific dates, the reason in one line, hedges removed, a clear
> reply-by date.
