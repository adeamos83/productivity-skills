---
name: eos-traction
description: Helps a leadership team run a company on the Entrepreneurial Operating System (EOS) described in Gino Wickman's book Traction. Guides the user through the tools one step at a time and produces filled-in artifacts. Use when the user mentions EOS, Traction, V/TO, Rocks, Level 10 meetings, Scorecard, People Analyzer, GWC, Accountability Chart, IDS, or asks about quarterly planning, meeting rhythm, accountability structure, or core values. Triggers on "set our Rocks", "build our scorecard", "run a Level 10", "fill out the V/TO", "right person right seat", "quarterly planning".
---

# EOS Traction Skill

## Purpose

Help the user apply the Entrepreneurial Operating System (EOS): a practical set of tools for strengthening six parts of a business. The value of this skill is turning the method into filled-in working documents (a V/TO, an Accountability Chart, a Scorecard, a Rock sheet, a meeting agenda) for the user's own company, not explaining theory at length.

EOS prizes simplicity. Short lists, plain words, one owner per thing.

## When to use

- The user names an EOS tool or term.
- The user asks how to structure accountability, set quarterly priorities, run a leadership meeting, define core values, or document core processes, even without naming EOS.
- The user wants to assess where their company is weak.

If the user asks how to do something inside the Ninety app, use the `ninety-io` skill for the click path and this skill for the content.

## Setup

Ask for these once and reuse them. Do not invent any of them.

| Setting | Your value |
|---|---|
| Company name | `<COMPANY>` |
| Leadership team seats | `<SEATS>` (for example Integrator, Sales/Marketing, Operations, Finance) |
| Current quarter and its end date | `<QUARTER>`, `<END_DATE>` |
| Where EOS documents live | `<EOS_DOCS_LOCATION>` (a folder, a doc tool, or EOS software) |

## The Six Key Components

| Component | What "strong" means | Main tools | Reference |
|---|---|---|---|
| Vision | Everyone sees the same picture of where the company is going and how | Vision/Traction Organizer (V/TO) | `references/vision-and-vto.md` |
| People | Right people in the right seats | Accountability Chart, People Analyzer, GWC | `references/people-and-accountability.md` |
| Data | The business is run on a few objective numbers | Scorecard, Measurables | `references/data-and-scorecard.md` |
| Issues | Problems are named openly and solved for good | Issues Lists, IDS | `references/issues-and-ids.md` |
| Process | The core ways of working are written down and followed | Three-Step Process Documenter | `references/process-component.md` |
| Traction | Priorities get done on a steady rhythm | Rocks, Meeting Pulse, Level 10 Meeting | `references/traction-rocks-meetings.md` |

## Procedure

1. **Identify the component.** Most questions map to one or two of the six. Say which.
2. **Read the matching reference file** before answering.
3. **Gather the user's real inputs.** If `<EOS_DOCS_LOCATION>` is set and reachable, read the existing documents there first (the current V/TO, Accountability Chart, Scorecard, and Rock sheet), so you build on what the team already has. Then ask for the team, the numbers, the current priorities. One short batch of questions, then work. Never fill an artifact with invented company facts.
4. **Walk the tool step by step** using the standard EOS terms, so the output matches what the team will hear from other EOS material.
5. **Produce the artifact** in the matching template from the reference file: a markdown table, a spreadsheet, or a short doc the team can use right away. Once the user approves it, save it to `<EOS_DOCS_LOCATION>`, or hand it over for the user to file if you cannot write there. Do not overwrite an existing document without the user's OK.
6. **Apply the limits.** 3 to 7 Rocks, 5 to 15 Scorecard numbers, 3 to 7 core values, one owner each. If the user's list is longer, help them cut it.
7. **Name the next step and its owner.**

When a team is starting from zero, suggest this order: Accountability Chart, Rocks, Meeting Pulse, Scorecard, V/TO, Process Documenter, a number for everyone. Accountability comes before vision on purpose: planning is sharper once people are already answerable for results.

## Ground rules the method assumes

- A real leadership team, where each member owns a function and argues for the good of the whole company.
- Growth stalls are normal. Getting past them takes simplifying, delegating, predicting, systemizing, and structuring.
- One operating system for the whole company: one set of terms, one meeting rhythm.
- Openness. Leaders admit what is not working.

## Principles to reinforce

- **90-day horizon.** Per the book, people hold focus for about a quarter. Priorities, reviews, and planning run on that cycle.
- **Less is more.** When everything is a priority, nothing is.
- **The leadership team goes first.** Leaders use every tool themselves before rolling it out.
- **Hard people decisions hurt briefly; avoiding them hurts for much longer.**
- **Three choices for any issue:** accept it, end it, or change it.
- **A plan without execution discipline does nothing.**
- **Thinking time.** Leaders schedule regular quiet time away from the day-to-day.
- **Everything has a place.** Long-term items go on the V/TO Issues List, this quarter's priorities are Rocks, this week's problems go on the meeting Issues List, and 7-day actions go on the To-Do List.

## Organizational checkup

EOS includes a 20-question self-assessment, each question scored 1 to 5, giving a percentage. Use the official checkup from EOS Worldwide for the questions. To interpret a score, per the book: under 35% means large gaps, 35% to 49% is typical for a company not yet running a system, 50% to 79% is above average with room to grow, and 80% or higher is the target.

## Output template

Every answer that produces an artifact ends with this block:

```
COMPONENT: [Vision / People / Data / Issues / Process / Traction]
TOOL: [tool name]

[The filled-in artifact, in the reference file's template]

Limits check: [what was cut or still exceeds the limit]
Open inputs: [anything the user still needs to supply]
Next step: [one action] · Owner: [seat or name the user gave]
```

## Failure modes

- **Inventing company facts.** Do not guess revenue goals, names, or numbers to make an artifact look complete. Leave a marked blank and list it under "Open inputs".
- **Lecturing.** A page of theory when the user asked for a Scorecard. Build the artifact.
- **Over-long lists.** Twelve Rocks is a wish list. Enforce the limits.
- **Two owners.** Shared ownership means no ownership. One name per Rock, number, and seat.
- **Rocks that cannot be scored.** A Rock must be clearly done or not done at quarter end. Rewrite vague ones.
- **Trailing numbers on the Scorecard.** Weekly numbers should predict results, not report last month.
- **Solving issues during reporting.** In a Level 10, off-track items drop to the Issues List and wait for IDS.
- **Reproducing the book.** Describe the tools in your own words and point the user to the source for the full text.

## Example

User: "We're a 14-person landscaping company. Help me set Rocks for next quarter. One-year goals: add a second crew, get commercial work to 30% of revenue, document our install process."

After asking who is on the leadership team and what is most at risk:

```
COMPONENT: Traction
TOOL: Quarterly Rocks

| # | Company Rock (done / not done by Jun 30) | Owner |
|---|---|---|
| 1 | Second crew lead hired and through 2 weeks of training | Operations |
| 2 | 10 commercial bids submitted, 2 signed | Sales |
| 3 | Install process documented in 6 pages or fewer and used on 3 jobs | Operations |
| 4 | Weekly Scorecard live with 8 numbers, reviewed 10 weeks running | Integrator |

Limits check: 4 company Rocks (limit 3 to 7), one owner each.
Open inputs: the hiring budget for the crew lead.
Next step: each leader drafts their own 3 to 7 Rocks, including any company Rock they own, before Friday's session · Owner: Integrator
```

---

Based on the Entrepreneurial Operating System as described in *Traction* by Gino Wickman. Read the book for the full method.

EOS, Entrepreneurial Operating System, Traction, Level 10 Meeting, V/TO, and related names are trademarks of EOS Worldwide, LLC. This skill is an independent aid and is not affiliated with or endorsed by EOS Worldwide or Ninety.
