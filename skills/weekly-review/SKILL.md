---
name: weekly-review
description: Runs a weekly sprint-planning and backlog-refinement ritual. Scans every task board, sets the week's top priorities, clears the capture inbox, cuts and promotes backlog cards, then pulls the right cards forward into the sprint and ranks them. Shares a learning playbook with todo-review and has a card-by-card train mode to seed it. Use once a week. Triggers on "weekly review", "plan my week", "sprint planning", "plan my sprint", "groom the backlog", "refine the backlog", "sunday review", "weekly planning".
---

# Weekly Review (sprint planning and backlog refinement)

## Purpose

The heavy, all-board pass that the daily `todo-review` deliberately skips. Once a week the backlog gets looked at, refined, and mined for what should come forward. Without this, the backlog rots and the daily list fills with whatever arrived last.

Think agile: **groom rarely, plan weekly, execute daily.**

## How this fits

```
WEEKLY (this skill)             backlog boards  --refine + PULL-->  sprint (stocked for the week)
DAILY (todo-review, daily-checkin)   sprint only: execute, capture to inbox, re-rank, set Top 3
```

- A card gets **groomed once, at the door**, when a new capture is routed. It is not re-groomed in bulk.
- The boards already encode "groomed": the **ready list** is refined and ready to pull. The **backlog list** is raw and someday.
- **Backlog cards come forward ONLY here.** Stocking the sprint is this ritual's whole job.

## When to use

- Once a week, on the day before the work week starts.
- When the user asks to plan the week or refine the backlog.
- With `train`, when the playbook is new and needs seeding.

## Setup

Fill this in once. If a value is still a placeholder, ask the user. Never guess a board or list.

| Setting | Your value |
|---|---|
| Owned task board tool | `<TASK_BOARD_TOOL>` |
| Sprint board and lists | board `<SPRINT_BOARD>`, lists `<TODO_LIST>`, `<IN_PROGRESS_LIST>`, `<TOP_3_LIST>` |
| Backlog boards | `<BACKLOG_BOARD_1>`, `<BACKLOG_BOARD_2>`, ... each with lists `<READY_LIST>`, `<WAITING_LIST>`, `<BACKLOG_LIST>` |
| Boards deliberately out of scope | `<EXCLUDED_BOARDS>` or none |
| Capture inbox | `<CAPTURE_INBOX>` |
| Team tracker (optional) | `<TEAM_TRACKER_TOOL>`, filtered to tasks assigned to you |
| Week starts on | `<DAY>` |
| Weekly priorities file | `<WEEKLY_PRIORITIES_FILE>` (default `context/weekly-priorities.md`) |
| Standing priorities file | `<PRIORITIES_FILE>` (default `context/current-priorities.md`) |
| Goals file | `<GOALS_FILE>` (default `context/goals.md`) |
| Triage playbook | `<PLAYBOOK_FILE>` (default `context/triage-patterns.md`, one workspace file shared by `daily-checkin`, `todo-review`, and `weekly-review`. The `references/triage-patterns-template.md` file in `todo-review` and `weekly-review` is a starting template to copy there) |
| Board automations | `<AUTOMATIONS>`: any rule that edits cards on its own |

## The closed loop (shared with the daily ritual)

Same playbook as `todo-review`. **Read all of it in Phase 0**, before any decision, so learned overrides shape every call. **Capture new learnings last**, dated, only with the user's OK. Clean runs write nothing. A rule taught here is live in the daily ritual the next morning.

## Arguments

- *(none)*: normal weekly pass (set priorities, triage inbox, refine backlog, plan the sprint, capture).
- `train [board]`: teaching mode. Walks ONE board card by card to learn the user's reasoning. See "Train mode".

## Card spec and automation write order

Same as `todo-review`. A good card has a verb-plus-specific title, a one-line why, one area tag, and the right list. If the board has automations that rewrite titles when labels change, **add labels first and set the final title last** as a separate cleanup pass, then re-read to verify.

## Procedure

### Phase 0: Fetch the whole landscape first (one batch, no output yet)

Read the weekly priorities, standing priorities, goals, and the whole playbook.

Fetch in parallel:
- **Every in-scope board**: sprint plus each backlog board, with description, tags, and list for each card.
- **Capture inbox.**
- **Team tracker**: the user's actionable tasks. Leave out recurring meeting placeholders and cancelled items.

### Phase 0.5: Set this week's priorities

Look at the top entry in the weekly priorities file.
- Filled for the current week: confirm it still holds. Tweak if the user wants.
- Missing, blank, or more than 7 days old: ask "Top 3 priorities this week?" Save the answer as a new dated `## Week of YYYY-MM-DD` section at the **top** of the file. Keep prior weeks below for history.

This is the one place priorities get set. The daily ritual reads them.

### Phase 1: Triage and route the capture inbox

Optional: if meeting notes from this week contain action items not yet on the board, add them as cards before triage, and list what you added. Then walk the inbox card by card. For each, apply the playbook and decide in one pass: **home board and tag** (by area, not activity) and **this week (sprint to-do list) or on deck (that board's ready list)**. Dedupe, add a one-line why if thin, fix voice-typing errors. **Goal: the inbox ends empty.**

### Phase 2: Refine the backlog (light: cut and promote)

Across the backlog boards, **do not re-groom healthy ready-list cards.** Do two things only:

- **Cut pass**: flag cards that look stale, already done, or duplicated. Present them as a list. Archive or delete needs the user's explicit per-card OK.
- **Promote pass**: find a few backlog-list cards that are coming up soon, groom them (title, why, tag), and move them to that board's ready list.

```
BACKLOG REFINEMENT
Promote to ready (groom + move):  [card] · [card]
Cut candidates (need your OK):  [card]: looks done / stale / duplicate
Healthy and parked (no action): [board] ready [N] · backlog [N] · waiting [N]
```

### Phase 3: Sprint planning, the priority-theme scan (the key step)

Do not walk every card one by one. **Filter the whole landscape by this week's themes, then bulk-triage:**

1. Take this week's priorities from Phase 0.5.
2. **Scan every board** and surface every card whose tag, title, or description matches a theme. Use the theme keywords in the playbook. Drop obvious false positives. Dedupe cross-listed cards.
3. **Present them grouped by theme, all at once.** One line per card with its board and list, a size estimate, and a star on the ones you recommend pulling in.
4. The user **bulk-triages**: leave or pull in. They can say "all the starred ones".
5. **Pull the approved cards into the sprint to-do list**: move, re-apply tags, size any unsized, clean titles.
6. **Flag the total load** (sum of sizes) honestly, so the sprint is not secretly more hours than the week holds.

Then rank the candidate pool (sprint plus pulled-in cards) in two passes: first against the weekly priorities, then against the goals file. Customer-urgent work on top, this week's themes next, off-theme cards at the bottom. Then:

- Set the initial **Top 3** for the first work day.
- Rank the to-do list most to least important.

**Always propose the plan first** (what is pulled in, the ranked sprint, any cuts), get the user's OK, then write. Re-read and verify.

### Phase 4: Output

Use the output template below. Full titles, never truncated.

### Phase 5: Capture learnings (close the loop)

Last step, every run. If the user corrected a route, a tag, a keep/cut call, or stated a ranking rule, show a short "here's what I learned, save these?" list. Only on the user's OK, append a dated row per learning to Section B of the playbook (with its type) and one dated line to the Section C run log. Nothing new means write nothing.

## Output template

```
# WEEKLY REVIEW: week of [Mon Date]

THIS WEEK'S PRIORITIES
1. [priority]  2. [priority]  3. [priority]

SPRINT, stocked for the week
Top 3 ([first work day]):
- [full card title]
To do this sprint:
- [full card title]
In progress:
- [full card title]
Total load: ~[N] hrs

Pulled forward this week:
- [card] (from [board])

Backlog: [N] promoted · [N] cut · rest parked

TEAM TRACKER (awareness): [N] overdue · [N] due this week
```

## Train mode (`train [board]`)

For initial seeding, when Section B of the playbook is still thin.

- **One board per sitting**, so a sitting stays short. Do one board, then stop.
- **Walk card by card, and ask instead of guessing.** For each card, state your best call (route, tag, keep/cut, rank) AND ask "why does this go here?" The goal is the reasoning, not only the answer. A few cards at a time.
- **Capture aggressively.** Nearly every "because" is a candidate learning. At the end, show the full batch and write the confirmed ones to Section B, dated, with a run-log line noting it was a training sitting. Still ask before writing.
- Skip the heavy sprint-planning writes in train mode unless the user asks.
- Seed the sprint board first, then each backlog board. After a board is seeded, normal runs become mostly confirmations.

## Rules

- Writes (title, description, tag, move, create, reorder) go in **one batch after approval**, never silently. Archive and delete need an explicit per-card OK.
- Do not re-groom healthy ready-list cards. Do not mirror the team tracker onto the board.
- After a cross-board move, re-apply tags and verify, because some tools drop them.
- Pull everything from real tool output. If a source is down, say so and continue.

## Failure modes

- **Walking 50 cards one by one.** The user quits halfway. Use the theme scan and bulk-triage.
- **Overstocking the sprint.** Pulling every matching card produces a week nobody can finish. Report the total load.
- **Re-grooming healthy cards.** It wastes the session and changes nothing.
- **Cutting without consent.** A deleted card cannot be un-forgotten. Per-card OK only.
- **Skipping the priorities question.** The theme scan has nothing to filter by. Phase 0.5 comes first.
- **Tags lost on cross-board moves.** Re-apply and re-read.
- **Writing before proposing.** Show the plan, then write.
- **Padding the playbook.** Only confirmed learnings get saved.

## Example

Priorities set in Phase 0.5: Hiring, Cutting costs, Sales.

```
THEME SCAN (star = recommended)

Hiring
* Write job post for a part-time bookkeeper · Company / ready · 1h
  Draft interview scorecard · Company / backlog · 2h

Cutting costs
* Cancel unused software subscriptions · Company / ready · 1h
* Renegotiate the phone plan · Personal / ready · 30m

Sales
* Follow up on 3 open proposals · Sprint / to do · 1h
  Build a referral program outline · Company / backlog · 3h

Pull in which? (say "all starred" or list them)
```

User: "All starred, and the scorecard."

```
# WEEKLY REVIEW: week of Mar 9

THIS WEEK'S PRIORITIES
1. Hiring  2. Cutting costs  3. Sales

SPRINT, stocked for the week
Top 3 (Monday):
- Sales | Follow up on 3 open proposals
- HR | Write job post for a part-time bookkeeper
- Finance | Cancel unused software subscriptions
To do this sprint:
- HR | Draft interview scorecard
- Finance | Renegotiate the phone plan
Total load: ~5.5 hrs

Pulled forward this week:
- Write job post for a part-time bookkeeper (from Company)
- Draft interview scorecard (from Company)
- Cancel unused software subscriptions (from Company)
- Renegotiate the phone plan (from Personal)

Backlog: 1 promoted · 2 cut · rest parked

TEAM TRACKER (awareness): 1 overdue · 4 due this week
```
