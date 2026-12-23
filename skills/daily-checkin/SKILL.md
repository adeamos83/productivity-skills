---
name: daily-checkin
description: Runs a daily chief-of-staff check-in. Pulls today's calendar, triages the inbox, pulls tasks from the user's task board and team tracker, then hands back a short ranked plan for the day with realistic time estimates. Time-aware (morning, afternoon, evening). Use when the user wants to know what to work on today or tomorrow. Triggers on "check in", "plan my day", "what's my day look like", "what should I work on", "daily check-in", "preview tomorrow".
---

# Daily Check-In

## Purpose

Answer one question well: **what should I do today, in what order, and how long will each thing take?** The check-in gathers calendar, email, and tasks, then returns a short, skimmable, ranked plan. Lead with the plan. Keep everything else to counts.

This is the morning bookend. `todo-review` is the evening bookend that grooms the board and sets tomorrow. `weekly-review` stocks the week.

## When to use

- The start of a work day, or any time the user asks what to work on.
- Mid-day, to re-plan the rest of the day.
- The evening before, with `tomorrow`, to preview the next day.

## Setup

Fill this in once, in this file or in a config file the agent can read. If a value is still a placeholder, ask the user. Never guess an account, calendar, or board.

| Setting | Your value |
|---|---|
| Calendars that are yours | `<MY_CALENDARS>` (work, personal, any shared team calendars you attend) |
| Calendars to ignore | `<IGNORED_CALENDARS>` (other people's schedules you only subscribe to, public holidays) |
| Time zone and working hours | `<TIMEZONE>`, `<START>` to `<END>` |
| Primary inbox | `<PRIMARY_INBOX>` |
| Inboxes to peek at for bills only | `<SECONDARY_INBOXES>` or none |
| Owned task board | `<TASK_BOARD_TOOL>`: board `<BOARD_NAME>`, lists `<TOP_3_LIST>` and `<IN_PROGRESS_LIST>` |
| Team tracker (optional) | `<TEAM_TRACKER_TOOL>`, filtered to tasks assigned to you |
| Weekly priorities file | `<WEEKLY_PRIORITIES_FILE>` (default `context/weekly-priorities.md`, written by `weekly-review`) |
| Standing priorities file | `<PRIORITIES_FILE>` (default `context/current-priorities.md`) |
| Goals file | `<GOALS_FILE>` (default `context/goals.md`) |
| Triage playbook (optional here) | `<PLAYBOOK_FILE>` (default `context/triage-patterns.md`, one workspace file shared by `daily-checkin`, `todo-review`, and `weekly-review`. The `references/triage-patterns-template.md` file in `todo-review` and `weekly-review` is a starting template to copy there) |
| State file (optional) | `<STATE_FILE>` (default `state/checkin-state.json`) |

"Owned task board" means the place you decide what matters (a kanban board, a to-do app, a markdown file). "Team tracker" means a project tool where work is prioritized by a team and assigned to you.

## Arguments

- *(none)*: full check-in (status, triage, priorities)
- `quick`: status and priorities only. Skip running triage.
- `tomorrow`: preview tomorrow instead of today.

## Procedure

### 1. Fetch everything first (one batch, no output yet)

Read the weekly priorities file (the top `## Week of` entry), the standing priorities file, the goals file, and the triage playbook if it exists. If the weekly priorities file is missing or its top entry is more than 7 days old, say so in one line and rank by the standing priorities. The check-in does not set weekly priorities. That is `weekly-review`'s job. The playbook is read-only here. The check-in never writes learnings. That is the evening job.

Fetch in parallel:

- **Calendar:** today's events (or tomorrow's with `tomorrow`). On the last work day of the week, also look ahead to the weekend.
  - Include every calendar listed as yours. Exclude the ignored calendars. A subscribed calendar that shows someone else's focus blocks or 1-on-1s is not the user's meeting load.
  - Include all-day events (errands, reminders). Show them on an "All day" line.
  - Convert every start time to the user's time zone before display. Some calendar feeds return UTC, and showing the raw value puts meetings hours off.
  - Dedupe by title plus start time. The same meeting often appears on several subscribed calendars.
- **Primary inbox:** unread mail in the inbox from the last 2 days.
- **Bills peek:** in the secondary inboxes, a quick scan for due or past-due bills only. Do not fully triage them here.
- **Team tracker:** tasks assigned to the user that are due today or overdue.
- **Owned task board:** the cards in the top-3 list and the in-progress list. Note any card past its due date.

Compute the time context: before noon is morning, noon to 5 pm is afternoon, after 5 pm is evening. Compute free hours as working hours minus meeting time.

### 2. Triage (skip with `quick` or `tomorrow`)

Run the `email-triage` logic on the primary inbox (label and archive per its rules). Capture the counts: scanned, needs action, archived. Use counts from real tool output. Never estimate them.

### 3. Status (display, keep tight)

```
# Check-In: [Day], [Mon Date] ([period], [time] [TZ])

Today: [N] meetings · [X] hrs free ([START] to [END])
Inbox: [N] unread ([M] need action after triage)
Bills: [N] need attention [list any past due]
Team tracker: [N] due today · [N] overdue
Board: [N] in Top 3 · [N] in progress
```

### 4. Tasks (full detail, never truncate)

Show the actual card and task titles so the user has real context. Print full titles exactly as written.

For the team tracker, show only actionable tasks (not started, in progress, in review). Leave out recurring meeting placeholders and cancelled items. Group by timing. Omit any empty group.

```
BOARD
Today's Top 3:
- [full card title]
In progress:
- [full card title]

TEAM TRACKER
Overdue:
- **[full task title]** ([priority]) · [project]
Due today:
- [full task title] ([priority]) · [project]
Later this week:
- [full task title] ([priority]) · [day] · [project]
```

Bold the high-priority and urgent tasks.

### 5. The plan (the point)

Hand back a short ranked list for the rest of the day with realistic time estimates. Rank by the weekly priorities file first, then the standing priorities file, then the goals file, then the playbook's ranking rules if present. Draw from: emails that need action, tasks due, meetings, and the top-3 list.

```
--------------------
TODAY'S PLAN ([period])
--------------------
1. [Highest-priority thing] ([~time]): [why it's #1]
2. [Next] ([~time])
3. [Next] ([~time])
Around your meetings: [times]
Don't forget: [past-due bill, if any]
Best focus block: [time] to [time] ([N] hrs). Put #1 there.
Start here: [the first action].
```

Keep it to 3 to 5 items. End with one clear "start here."

### 6. Save state (optional)

Append one record to the state file: date, period, meeting count, unread count, tasks due, triaged count. Create the file if missing. Drop records older than 30 days. Never block the check-in on this step.

## Rules

- Email is draft-only. Triage never sends and never deletes.
- Counts come from real tool output. If a count cannot be verified, say so.
- If a source is unavailable (expired login, tool not connected), name it in one line and continue with the rest.
- Short lines, no walls of text, lead with the answer.

## Failure modes

- **Wrong time zone.** A feed in UTC shown raw moves every meeting by hours. Always convert, then display.
- **Counting other people's meetings.** Subscribed calendars inflate the meeting count and shrink the free hours. Apply the ignore list.
- **Double-counted meetings.** The same event on three calendars is one meeting. Dedupe.
- **Invented numbers.** A plan built on a guessed unread count or task count misleads the user. Report only what the tools returned.
- **A plan of ten items.** More than five items is a list, not a plan. Cut to what fits the free hours.
- **Truncated titles.** Shortened task titles lose the context the user needs to decide. Print them in full.
- **Stopping on one broken source.** One failed login should not cancel the check-in. Degrade and say what is missing.

## Example

```
# Check-In: Tuesday, Mar 3 (morning, 8:40 am ET)

Today: 3 meetings · 4.5 hrs free (9:00 to 6:00)
Inbox: 14 unread (3 need action after triage)
Bills: 1 needs attention (electric bill, due Friday)
Team tracker: 2 due today · 1 overdue
Board: 3 in Top 3 · 2 in progress

BOARD
Today's Top 3:
- Sales | Send revised proposal to the bakery chain
- Operations | Write onboarding checklist for new project managers
- Finance | Review February invoices
In progress:
- Marketing | Draft the spring newsletter

TEAM TRACKER
Overdue:
- **Approve homepage copy** (high) · Website relaunch
Due today:
- Review keyword report (normal) · Monthly reporting

--------------------
TODAY'S PLAN (morning)
--------------------
1. Send revised proposal to the bakery chain (~45 min): sales is this week's #1 and they asked for it by noon
2. Approve homepage copy (~20 min): overdue and blocking the designer
3. Reply to the 3 action emails (~30 min)
4. Write onboarding checklist (~60 min)
Around your meetings: 10:00, 1:30, 4:00
Don't forget: electric bill due Friday
Best focus block: 2:00 to 4:00 (2 hrs). Put #4 there.
Start here: open the proposal draft.
```

---

Structure adapted from Chris Blattman's public `checkin` skill.
