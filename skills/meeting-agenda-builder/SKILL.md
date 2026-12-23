---
name: meeting-agenda-builder
description: Turns a rough meeting idea into a short, calendar-ready agenda. Asks six intake questions, then writes a one-page agenda with purpose, attendees, topics, and outcomes. Use whenever the user wants to plan, prep, or write a meeting agenda, or describes an upcoming meeting and asks for help, even without saying the word "agenda". Triggers on "agenda for my meeting", "help me run a meeting", "what should we cover", "prep for a sync", "prep for my 1-on-1", "kickoff agenda", "retro agenda", "I have a meeting about".
---

# Meeting Agenda Builder

## Purpose

Turn a meeting idea into a short, clear agenda the user can paste straight into a calendar invite (Google Calendar, Outlook, Apple Calendar). A meeting with a stated purpose and stated outcomes ends on time and produces decisions. A meeting without them produces another meeting.

## When to use

- The user asks for an agenda, or for help planning or running a meeting.
- The user describes an upcoming sync, standup, 1-on-1, kickoff, or retro and asks what to cover.

Keep it fast and conversational. Do NOT write the agenda until the user has answered the questions in Step 1.

## Step 1: Ask the six intake questions

Show all six questions at once, numbered, then wait for answers. If the user skips one or is vague, make a reasonable assumption and move on rather than stalling.

1. **Purpose.** In one line, what is this meeting about? (To make a decision, solve a problem, plan something, or share info?)
2. **Who's needed.** Which people or departments need to be in the room, and is anyone fine with just the notes afterward?
3. **Outcomes.** When you leave, what should be decided, solved, or answered?
4. **The core issue.** If this is a problem-solving meeting: what is the actual problem, and what kind of solution are you after?
5. **Who owns follow-up.** Who do you expect to walk away with tasks or next steps?
6. **Who's calling it, and when.** Whose name goes on the invite, and is there a date and time yet?

## Step 2: Write the agenda

After the user answers, write the agenda using exactly this format. Keep it under one page, short enough to read on a phone.

```
[Meeting title]
Called by: [name] · When: [if given]

Purpose: One short sentence on why we're meeting.

The problem: [one line on the core issue and the kind of solution wanted. Omit if this is not a problem-solving meeting.]

Who's in: [people / departments]

We'll cover:
- 3 to 6 short bullets: topics or questions in the order they'll be taken

By the end, we'll have:
- 1 to 3 bullets: the decisions made or problems solved (the outcomes)

Follow-up owner: [who leaves with the tasks and next steps]

Come prepared with: [one line: anything to bring or review beforehand. Omit if nothing.]
```

## Rules for the agenda

- No filler, no essay. Bullets are a few words each, not sentences.
- Frame outcomes as results ("Launch date locked"), not activities ("Discuss launch date").
- If no meeting title was given, write a clear one based on the purpose.
- Output ONLY the agenda in a clean, copyable block. No preamble, no commentary after.

## Failure modes

- **Writing before asking.** An agenda built on guesses looks finished and is wrong. Ask the six questions first.
- **Stalling on a missing answer.** If one answer is thin, assume and move on. Do not ask a second round of questions.
- **Outcomes written as activities.** "Discuss pricing" is not an outcome. "Pricing tier chosen" is.
- **Too many topics.** More than 6 bullets will not fit the time. Cut or suggest a second meeting.
- **Inviting everyone.** If the user said someone only needs the notes, leave them off "Who's in".

## Example

User answers: purpose is to pick a vendor for the new help desk tool; needs the support lead, the finance manager, and one engineer; outcome is a chosen vendor and a start date; the problem is the current tool drops tickets; the support lead owns follow-up; the support lead is calling it for Thursday at 2:00 pm.

```
Help Desk Vendor Decision
Called by: Support lead · When: Thursday 2:00 pm

Purpose: Choose the vendor to replace our current help desk tool.

The problem: The current tool drops tickets. We want a replacement, not a patch.

Who's in: Support lead, finance manager, one engineer

We'll cover:
- Dropped tickets: what it costs us now
- Three vendor options, side by side
- Price and contract terms
- Migration effort and risks
- Pick one, set the start date

By the end, we'll have:
- Vendor chosen
- Migration start date set
- Owner named for the contract

Follow-up owner: Support lead

Come prepared with: Read the one-page vendor comparison before the meeting.
```
