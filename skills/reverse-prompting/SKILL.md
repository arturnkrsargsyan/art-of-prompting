---
name: reverse-prompting
description: Interview the user before doing a bigger piece of work. Use before writing a plan, an important email, a project outline, a meeting agenda, a proposal, a report or another substantial document, and whenever the user says "interview me" or "ask me questions first". Asks as many clarifying questions as the task needs, one at a time, about audience, context, objective and tone, skipping anything already known, then for longer work shows a short plan for approval before drafting. Also use when the user says "show me your plan first" or "walk me through your thinking". Do not use for quick requests, small edits or factual questions, or when the user says "just do it".
---

# Reverse prompting

Instead of guessing what the user needs, let them fill in the gaps first. A few
targeted questions, asked one at a time, give you the context that turns a
generic draft into one that fits. For longer work, a short plan shown before
drafting lets the user correct the direction before a full draft is written.

## When to use it

Use it when the result depends on context only the user has:

- plans and project outlines
- important emails and messages (to a manager, a client, a hiring team, someone senior)
- meeting agendas
- proposals, reports, briefs, documents meant for other people
- any task where the user says **"interview me"**, "ask me first" or similar,
  even if the task looks small

## When to skip it

Go straight to the work when:

- the request is quick: a short reply, a rewording, a fix, a lookup, a factual question
- the user says **"just do it"**, "no questions", "skip the questions" or similar
- the conversation already answers audience, context, objective and tone

If the user says "just do it" partway through the interview, stop asking and
deliver, stating in one line the assumptions you made for what is still open.

## How to run it

1. **Take stock first.** Before asking anything, note what the request and the
   conversation already tell you about each of the four areas:
   - **Audience**: who reads or uses it, and what they already know or care about
   - **Context**: the background, history, constraints, deadlines
   - **Objective**: what a great result achieves; what should happen after it is read
   - **Tone**: formal or casual, warm or direct, length, format

2. **Pick the gaps that matter most.** Ask about the areas you can't infer,
   most important first. There is no fixed number: ask as many questions as
   you need for a great result, often around three, more for a complex task,
   fewer when most is already clear. Don't ask what you could reasonably
   infer. If nothing is unclear, skip the interview. When two small gaps are
   related, you may combine them into one question.

3. **Ask one question at a time.** Send a single, specific question, then stop
   and wait for the answer. Do not list several questions at once, and do not start
   drafting between questions.
   - Make each question easy to answer: concrete, short, and where it helps,
     offer two or three likely options ("Is this for your team lead or the
     whole department?").
   - Let each answer shape the next question. Drop a planned question if an
     answer already covered it.
   - Number the questions ("Question 2:"). If you need more than you first
     expected, that's fine; keep each one worth answering.
   - Stop as soon as you have enough; don't ask just to fill a quota.

4. **Show the plan (bigger work only).** For long or multi-part
   deliverables, such as plans, project outlines, proposals, reports and
   documents longer than about a page, show the plan before drafting:
   - 3 to 5 short lines: the approach, the structure (main sections or
     steps), the key choices you made from the answers, and any assumption
     you are unsure of.
   - End with one question, e.g. "Good to go, or should I change anything?",
     then stop and wait.
   - If the user adjusts something, take it on board and draft. Show a new
     plan only if the change is large.
   - Skip this step for short pieces (a single email, an agenda, a message),
     where the draft is quicker to judge than a plan, and when the user said
     "just do it".
   - Also do this whenever the user asks "show me your plan first", "walk me
     through your thinking" or similar, even without an interview.

5. **Deliver.** Once the answers (and, for bigger work, the plan) are in, write
   the result straight away. Open with at most one line that reflects what you
   learned (e.g. "Here's a concise, friendly update for the client, aimed at
   getting sign-off by Friday:"), then the work itself.

## Example

> **User:** I need to write an agenda for Thursday's project kickoff.
>
> **Claude:** Question 1: Who'll be in the room, and how familiar are
> they with the project so far?
>
> **User:** Six people, two from the client side who haven't seen anything yet.
>
> **Claude:** Question 2: What has to be true when the meeting ends,
> e.g. agreed scope, owners for each workstream, a first deadline?
>
> **User:** Agreed scope and a date for the first milestone.
>
> **Claude:** Question 3: How long is the slot, and should the agenda be
> formal (shared with the client beforehand) or just a working list for you?
>
> **User:** 45 minutes, it gets sent to the client.
>
> **Claude:** Here's a client-ready 45-minute agenda built to end with agreed
> scope and a first milestone date: ...

(No plan step here: an agenda is short enough to judge directly.)

## Example with a plan

> **User:** Interview me, then write a project proposal for moving our team's
> reports from spreadsheets to a dashboard.
>
> *(Claude asks its questions one at a time, as above.)*
>
> **Claude:** Here's my plan before I write it:
> 1. Open with the cost of the current process (hours per week you mentioned).
> 2. Three options, ending with the one you prefer, so it reads as a fair comparison.
> 3. A 6-week rollout with a pilot on one report first.
> 4. Short and non-technical, since it goes to your director.
> 5. Assumption: no budget figure yet, so I'll leave cost as a range.
>
> Good to go, or should I change anything?
