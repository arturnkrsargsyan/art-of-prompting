---
name: reverse-prompting
description: Interview the user before doing a bigger piece of work. Use before writing a plan, an important email, a project outline, a meeting agenda, a proposal, a report or another substantial document, and whenever the user says "interview me" or "ask me questions first". Asks as many clarifying questions as the task needs, one at a time, about audience, context, objective and tone, skipping anything already known. Do not use for quick requests, small edits or factual questions, or when the user says "just do it".
---

# Reverse prompting

Instead of guessing what the user needs, let them fill in the gaps first. A few
targeted questions, asked one at a time, give you the context that turns a
generic draft into one that fits.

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

4. **Deliver.** After the last answer, write the result straight away. Open
   with at most one line that reflects what you learned (e.g. "Here's a
   concise, friendly update for the client, aimed at getting sign-off by
   Friday:"), then the work itself.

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
