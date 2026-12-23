---
name: todo-review
description: Runs an end-of-day to-do review. Clears the capture inbox and email, grooms task cards (enough detail, right tag, right list), re-ranks everything against this week's priorities and long-term goals, reorders the board, and returns a ranked plan for tomorrow. Learns the user's routing and ranking rules through a playbook it reads first and updates last. Use in the evening or when planning the next day. Triggers on "todo review", "review my todos", "groom my board", "set tomorrow", "plan tomorrow", "what should I do tomorrow".
---

# To-Do Review

## Purpose

The **evening** ritual. `daily-checkin` answers "what do I do today". This skill grooms the board and sets tomorrow. They are bookends: review at night, check in the next morning and execute the plan. Keep output short and skimmable. Lead with the plan.

> **Daily is sprint-only.** This ritual touches only the active sprint list, new captures, the team tracker, and email. Backlog boards are reviewed weekly by `weekly-review`, which refines them and pulls cards forward. Never scan or rank the backlog here. Cards get **groomed once, at the door**, when a new capture is routed, not in a nightly bulk pass.

## When to use

- End of the work day, to close loops and set the next day.
- Any time the user asks to groom the board or plan tomorrow.

## Setup

Fill this in once. If a value is still a placeholder, ask the user. Never guess a board, list, or account.

| Setting | Your value |
|---|---|
| Owned task board tool | `<TASK_BOARD_TOOL>` (kanban app, to-do app, or markdown files) |
| Sprint board and lists | board `<SPRINT_BOARD>`, lists `<TODO_LIST>`, `<IN_PROGRESS_LIST>`, `<TOP_3_LIST>` |
| Capture inbox | `<CAPTURE_INBOX>` (where raw quick-captures land) |
| Backlog boards (not scanned here) | `<BACKLOG_BOARDS>`, each with a `<READY_LIST>` for on-deck work |
| Area tags | `<AREA_TAGS>` (for example Sales, Marketing, Operations, Finance, Learning) |
| Entity tags (optional) | `<ENTITY_TAGS>` (for example each company or life area you track) |
| Team tracker (optional) | `<TEAM_TRACKER_TOOL>`, filtered to tasks assigned to you |
| Primary inbox | `<PRIMARY_INBOX>`, triaged with the `email-triage` skill |
| Calendars (optional) | `<MY_CALENDARS>`: the calendars that are yours, plus your `<TIMEZONE>`. Used only for tomorrow's meeting times |
| Inboxes to peek at for bills (optional) | `<BILLS_INBOXES>` or none |
| Weekly priorities file | `<WEEKLY_PRIORITIES_FILE>` (default `context/weekly-priorities.md`) |
| Standing priorities file | `<PRIORITIES_FILE>` (default `context/current-priorities.md`) |
| Goals file | `<GOALS_FILE>` (default `context/goals.md`) |
| Triage playbook | `<PLAYBOOK_FILE>` (default `context/triage-patterns.md`, one workspace file shared by `daily-checkin`, `todo-review`, and `weekly-review`. The `references/triage-patterns-template.md` file in `todo-review` and `weekly-review` is a starting template to copy there) |
| Board automations | `<AUTOMATIONS>`: any rule that edits cards on its own, such as one that adds a label name to the title |

## Three buckets, one cockpit (the core model)

The user has **three sources** of action items. The review shows each as its **own labeled bucket** so all three are seen in full. Never blend them into one list where one source disappears.

- **Email**: reactive and incoming (leads, replies, bills). Quick to action means the user just does it, no card. Needs real work means create a card so it does not rot in the inbox.
- **Owned board**: the command center and home of record. Every task the user personally owns lives here. New commitments become cards here.
- **Team tracker**: delivery work prioritized by a team. **Surface it daily for awareness, but leave it tracked there. Do not copy it onto the owned board.** Copies drift and double the work. Exception: if the user says "card that one", mirror that single task.

The review itself is the single cockpit. It pulls all three into one ranked view without merging the systems. Only route *new ownership* (email actions, new commitments) onto the board.

## The closed loop

This ritual learns. It **reads the playbook first** so past corrections shape today's calls, and **captures new learnings last**, dated, only with the user's OK. The loop learns four things:

- **route**: which board a card belongs on
- **tag**: which area it belongs to
- **keep / cut / defer**: whether it belongs on the list at all
- **rank**: how the user orders work

Each correction lands in the playbook, and the next run is sharper.

## Arguments

- *(none)*: full run (triage, groom, two-pass re-rank, tomorrow's plan)
- `quick`: skip triage and grooming. Re-rank and plan only.
- `groom`: grooming pass only. No plan.

## The card spec (what "enough detail" means)

1. **Title is verb plus specific.** "Follow up with the supplier on the delivery date", not "Supplier".
2. **One-line why** in the description: the outcome or why it matters.
3. **One area tag**, plus an optional entity tag.
4. **Right list** for its stage.
5. *Optional:* a due date only if truly deadline-driven, and a link to the related email, tracker task, or doc.

Grooming fixes anything missing from 1 to 3.

## Procedure

### Phase 0: Fetch everything first (one batch, no output yet)

Read the weekly priorities, standing priorities, goals, and **the whole playbook**. Load the playbook here, up front, so every learned rule is in context from the first decision. Its learned overrides (Section B) win over its static rules (Section A) and over the default ranking in Phase 5.

Fetch in parallel:
- **Sprint board only:** every card with description, tags, and list.
- **Team tracker:** the user's actionable tasks (not started, in progress, in review). Leave out recurring meeting placeholders and cancelled items.
- **Email** (skip with `quick` or `groom`): items that need action.
- **Tomorrow's calendar** (optional, only if calendars are set in Setup): tomorrow's events on the user's own calendars, converted to the user's time zone and deduped by title plus start time. Used for the "Around your meetings" and "Best focus block" lines.
- **Bills peek** (optional, only if bills inboxes are set in Setup): a quick scan for due or past-due bills. Do not fully triage those inboxes here. Used for the "Money" line.

If the calendar or the bills peek is not configured, or the fetch fails, skip it and leave its lines out of the plan. Never invent a meeting time or a bill.

### Phase 0.5: Weekly priorities, read them, and ask if not set

Read the top entry in the weekly priorities file and use it as the sort key. If it is filled for the current week, use it and do not re-ask. **If it is missing or more than 7 days old, ask: "What's most important this week?"** Save the answer as a new dated `## Week of YYYY-MM-DD` block at the top of the file, then rank against it.

### Phase 1: Triage the inboxes first (skip with `quick` or `groom`)

**1a. Capture inbox.** Optional: if meeting notes from today contain action items not yet on the board, add them as cards before triage, and list what you added. Then walk the capture inbox **card by card with the user**, applying the playbook. For each card decide two things in one pass:

1. **Home board and tag.** Tag by **area, not activity type**.
2. **This week or on deck?** This week goes to the sprint to-do list. Not this week goes to its backlog board's ready list.

Also: **dedupe** (already in the team tracker means delete the card and track it there, already a card means merge), add a one-line why only if the title is thin, and fix voice-typing errors in titles. If a card is genuinely ambiguous, **ask, do not guess.** The goal: **the capture inbox ends empty.**

**1b. Email.** Run the `email-triage` logic on the primary inbox. Read-and-label only. Report the counts.

**1c. Route the action emails, one by one.** For each, decide with the user:
- **Quick reply**: the user handles it now. Offer a draft. Never send. No card.
- **Becomes a task**: create a card. Ask which board, list, and tag if it is not obvious. Put the source in the description ("From email: sender, subject").
- **No action**: already labeled. Leave it.

```
INBOX triaged: [N] scanned · [A] need action · [R] to read · [X] archived

Need action, let's route these:
1. [who] ([what]) → reply now, or card it?
2. [who] ([what]) → quick reply, or card?
```

### Phase 2: Groom the sprint board (skip with `quick`)

An empty description is NOT a problem by itself. If the title already says what and why, leave the card alone. Sort every sprint card into three buckets:

- **A. Clear, skip.** Title conveys what and why, and it is tagged. No edit. Expect most cards here.
- **B. Confident guess, auto-fill.** You can reasonably infer the missing piece (a why, a tag, a list move). Fill it in and put it in the approval table. Do not ask per card.
- **C. Genuinely ambiguous, do not guess.** Too vague to infer (a bare noun, an unknown acronym). Do not fabricate a meaning. Ask one short question per card.

```
GROOMED, confident fills (approve: y / edit #n / skip #n)
# | Card                          | +Why                        | +Tag       | List move
1 | "Create landing page"         | Lead capture for the spring offer | Marketing | none
2 | "Add screenshots to report"   | For the monthly client report     | Operations | none

NEEDS YOU, too vague to guess:
- "misc notes": what is this one?
- "follow up": with who, on what?
```

After the user answers, write everything in one batch. **Never archive or delete a card without an explicit per-card OK.**

**Automation write order.** If the board has an automation that rewrites titles when a label is added (see Setup), then: add labels FIRST, wait, re-read the cards, and set the final title LAST as a separate pass. Automations run asynchronously, so a rename sent right after a label can be overwritten and leave doubled prefixes. Do not type a prefix the automation will add for you. Always re-read cards after writing to verify titles.

### Phase 3: Re-rank pass 1, this week

Take all open work (groomed sprint cards, team tracker tasks, action emails) and sort against the weekly priorities, backed by the standing priorities. Top of the list is whatever moves this week's #1.

### Phase 4: Re-rank pass 2, goals

Second pass against the goals file. Break ties, raise anything that moves a long-term goal, and demote busywork.

### Phase 5: Reorder the board (the key step)

Do not just display the ranking. **Write the new order back**, so the board opens already prioritized.

- **Top 3 list**: the 3 highest-priority must-dos for tomorrow. Reset it each run. Move anything no longer top 3 back to the to-do list.
- **In progress**: what the user is actively working. Do not auto-add. Ask before moving cards in or out.
- **To-do list**: every card ranked most to least important.

**Always propose the reorder first**, get the user's OK (they will tweak it), then write. Then re-read and verify.

### Phase 6: Output

Use the output template below. Print full titles exactly as written.

### Phase 7: Capture learnings (close the loop)

Last step, every run.

- Candidate learnings: the user corrected a route, corrected a tag, overruled a keep/cut call, or stated a ranking rule.
- If any came up, show a short "here's what I learned this run, save these?" list. **Only on the user's OK**, append one dated row per learning to Section B of the playbook with its type (route / tag / keep-cut / rank), and one dated line to the Section C run log.
- If nothing new came up, write nothing.

## Output template

```
# TO-DO REVIEW: [Day], [Mon Date] (setting up [next day])

EMAIL (needs action only)
- [who] → [what's needed]   [carded / quick reply]

BOARD (your sprint)
Top 3:
- [full card title]
In progress:
- [full card title]
To do this sprint:
- [full card title]

TEAM TRACKER (team-prioritized)
Overdue:
- [full title] ([priority]) · [project]
Due now / soon:
- [full title] ([priority]) · [project]

--------------------
TOMORROW'S PLAN: [Day], [Mon Date]
--------------------
1. [Board]   [full title] ([~time]): [why it's #1]
2. [Email]   [who → what] ([~time])
3. [Board]   [full title] ([~time])
4. [Tracker] [full title] ([~time]) · [project]
Around your meetings: [times]
Money: [bill] (due [date])
Best focus block: [time] to [time]. Put #1 there.
Start here: [the #1 thing].
```

Omit the "Around your meetings" and "Best focus block" lines when tomorrow's calendar was not fetched. Omit the "Money" line when the bills peek was not run or found nothing due.

All three buckets get equal, full visibility. List every actionable tracker task on its own line. Each plan item carries its source tag. Keep the plan to 3 to 5 items and end with one "start here".

## Rules

- Writes (title, description, tag, move, create) go in **one batch after approval**, never silently. Archive and delete need an explicit per-card OK.
- The owned board is the home of record. Do not mirror the team tracker onto it.
- The team tracker is team-prioritized. Surface it, do not re-rank it.
- Email is draft-only. Never send or delete.
- Pull everything from real tool output. If a source is down, say so and continue.

## Failure modes

- **Blending the three sources.** One merged list hides the board. Keep three labeled buckets.
- **Flagging every card with an empty description.** That creates busywork. Groom only the unclear ones.
- **Guessing at vague cards.** A wrong guess on the board is worse than a question. Bucket C gets asked.
- **Silent board writes.** Reordering without showing the proposal first breaks trust. Propose, confirm, write, verify.
- **Losing a race with board automations.** Renames sent right after label changes get overwritten. Labels first, titles last, then re-read.
- **Scanning the backlog nightly.** That is the weekly job. Doing it daily makes the ritual too heavy to keep.
- **Copying tracker tasks to the board.** The copies drift. Surface only.
- **Padding the playbook.** Only confirmed learnings get saved.
- **Skipping the weekly-priorities question.** With no current priorities the ranking is arbitrary. Ask.

## Example

```
# TO-DO REVIEW: Tuesday, Mar 3 (setting up Wednesday)

EMAIL (needs action only)
- Print shop → final artwork by Thursday   [carded]
- New lead → pricing on a redesign         [quick reply drafted]

BOARD (your sprint)
Top 3:
- Sales | Send pricing to the new redesign lead
- Marketing | Finish final artwork for the print shop
- Operations | Write onboarding checklist for new project managers
In progress:
- Marketing | Draft the spring newsletter
To do this sprint:
- Finance | Review February invoices
- Learning | Finish the analytics course module

TEAM TRACKER (team-prioritized)
Overdue:
- Approve homepage copy (high) · Website relaunch

--------------------
TOMORROW'S PLAN: Wednesday, Mar 4
--------------------
1. [Board]   Send pricing to the new redesign lead (~30 min): sales is this week's #1
2. [Tracker] Approve homepage copy (~20 min) · Website relaunch
3. [Board]   Finish final artwork for the print shop (~90 min)
4. [Board]   Write onboarding checklist (~60 min)
Around your meetings: 11:00, 3:00
Best focus block: 1:00 to 3:00. Put #3 there.
Start here: open the pricing sheet.
```

Learning captured (with OK): `2026-03-03 | rank | Anything a customer is waiting on outranks internal process work.`

---

Structure adapted from Chris Blattman's public `todo-review` skill.
