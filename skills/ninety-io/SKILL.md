---
name: ninety-io
description: Helps the user find their way around and enter data into Ninety (app.ninety.io), software used to run a company on EOS. Maps each task to the right tool (Vision, Accountability Chart, Rocks, Scorecard, Meetings, Issues, To-Dos, Headlines, Process, 1-on-1) and walks the entry in a safe, repeatable order. Use when the user mentions Ninety or wants EOS data put into it. Triggers on "in Ninety", "add this Rock to Ninety", "load our scorecard into Ninety", "where is X in Ninety", "set up Ninety", "start a Level 10 in Ninety".
---

# Ninety Platform Skill

## Purpose

Help the user navigate and populate Ninety, a cloud app that teams use to run EOS. This skill covers "how do I do it in the app". The companion `eos-traction` skill covers what the content should be.

Software changes. Treat the labels below as a map to orient by, then **read the screen that is actually in front of you** and follow it when it differs.

## When to use this skill or eos-traction

| User intent | Which skill |
|---|---|
| "What are Rocks in EOS?" | eos-traction |
| "How do I create a Rock in Ninety?" | **this skill** |
| "Help me fill out my V/TO" | both: eos-traction for content, this skill for entry |
| "What's the IDS process?" | eos-traction |
| "How do I add an Issue in Ninety during a meeting?" | **this skill** |
| "Set up our Scorecard with these KPIs" | both |

## Setup

Fill this in once. If a value is still a placeholder, ask the user. Never guess a team or a person.

| Setting | Your value |
|---|---|
| Company name in Ninety | `<COMPANY>` |
| Teams | `<TEAM_NAMES>` (for example Leadership, Sales, Operations) |
| Default team for new items | `<DEFAULT_TEAM>` |
| Your role in Ninety | `<ROLE>` (as shown in your Ninety settings, for example Owner, Admin, or Manager) |
| How the agent reaches the app | `<ACCESS>` (a browser tool the user is signed in to, or the user clicks while the agent guides) |
| Source documents for bulk entry | `<SOURCE_DOCS>` (where Rocks, KPIs, or the V/TO are drafted) |

The agent never types a password or a sign-in code. The user signs in.

## Platform map

Labels, roles and integrations change and differ by plan. Treat this as a rough map and read the live screen before acting.

Ninety is organized around a **left navigation menu**. Each tool maps to a part of EOS.

| Left nav label | What it holds | EOS component |
|---|---|---|
| My 90 | Personal dashboard: your Rocks, To-Dos, numbers | Home |
| Vision | The V/TO | Vision |
| Accountability Chart | Seats, roles, and who holds them | People |
| Rocks | Company, team, and individual Rocks, with Milestones | Traction |
| Meetings | Level 10 and other meetings, agendas, ratings | Traction |
| Scorecard | Weekly Measurables and goals | Data |
| To-Dos | 7-day action items | Traction |
| Issues | Short-term and long-term Issues Lists | Issues |
| Headlines | Customer and employee news, cascading messages | Communication |
| Process | Documented core processes | Process |
| Knowledge | Internal reference and training material | Process |
| 1-on-1 | Quarterly conversations and feedback | People |
| Directory | People and their teams | People |
| Assessments | Organizational and people assessments | People |
| Insights | Charts of Rock completion, meeting ratings, and trends | Data |

## Navigation basics

- **Team dropdown.** Most tools have one at the top. Always confirm the correct team before changing anything. An item saved to the wrong team is the most common mistake.
- **Context menu.** In list tools (Rocks, Issues, To-Dos), an item's menu offers shortcuts such as creating a To-Do or an Issue from it, or moving it to another team.
- **Filters bar.** Most lists can be filtered by owner, status, and date range.
- **Export.** List views offer print to PDF, and many offer a spreadsheet export.
- **Company settings.** Reached from the user menu at the bottom of the left navigation. Owners and Admins set tool names, meeting agendas, permissions, and branding there. If the company renamed a tool (for example "Rocks" to "Priorities"), use their name.

## Roles and permissions

Ninety has tiered roles. They may include, from more access to less: **Owner** (typically everything, including billing), **Admin** (typically most settings), **Coach** (works across client companies), **Manager** (manages assigned teams), **Team Member** (uses tools, completes items, joins meetings), and **Observer** (view only). Check the role names and what each can do in the company's own settings. If an action is missing from the screen, the user's role is the first thing to check.

## Procedure: entering data into Ninety

Use this for any request to add or load Rocks, Measurables, V/TO sections, seats, Issues, or To-Dos.

1. **Name the tool.** Map the request to one left nav tool using the platform map.
2. **Resolve team and owners.** Match every team and person in the source to an existing entry in Ninety's Directory. If a name does not match exactly, stop and ask. Do not create a new user or team to make it fit.
3. **Read the source fully.** Copy titles and descriptions word for word. Do not reword the user's Rocks or goals during entry.
4. **Show a preview table** of exactly what will be created (see the output template) and get the user's OK.
5. **Check for duplicates.** Filter the tool by owner and quarter. If an item with the same title exists, flag it instead of creating a second one.
6. **Enter one item at a time.** Confirm the team dropdown, create the item, fill the fields, save. Some screens save on their own and others need an explicit save. Confirm the item appears in the list before starting the next.
7. **Verify.** Re-open the list filtered to the owner and compare it against the preview.
8. **Report** what was created, what was skipped, and why.

### Field conventions

- **Rock:** title is the outcome in one line. Description holds the "done" definition. Owner is one person. Due date is the quarter end. Mark company Rocks as company-level so they show on the V/TO.
- **Milestone:** a dated step inside a Rock. Each has its own owner and due date.
- **Measurable:** name, owner, weekly goal with a rule (at least, at most, equal to, or a range), and unit. Use the same cadence for the whole Scorecard unless the user says otherwise.
- **Issue:** one-line title, short-term or long-term list, the team it belongs to.
- **To-Do:** one action, one owner, due in 7 days by default.

### Recommended order for a new company

1. User profile
2. Accountability Chart (seats first, people second)
3. Vision (V/TO)
4. Rocks for the current quarter
5. Scorecard with Measurables
6. First Level 10 Meeting scheduled
7. Users invited and assigned to teams and seats

## Working through a browser tool

- Identify the tool first, then open it from the left navigation.
- Confirm the team dropdown before every write.
- Find fields by their on-screen labels, not by remembered positions.
- Deleting or archiving an item, changing a role, inviting a user, and changing company settings each need the user's explicit OK first.

## Useful features

- **Meetings:** attendees can flag when a discussion drifts off topic, and everyone rates the meeting at the end. A recap is available afterward.
- **Archive:** past V/TO versions, meeting notes, and completed Rocks are kept and can be reviewed.
- **Integrations:** these may include calendar sync for meetings, single sign-on, multi-factor authentication, automation through third-party connectors, and mobile apps for day-to-day items. Check the current Ninety documentation for what your plan includes.

## Output template

Before writing anything:

```
READY TO ENTER: [tool] · Team: [team] · [N] items

| # | Title (as written) | Owner | Due / Goal | Notes |
|---|---|---|---|---|
| 1 | ... | ... | ... | ... |

Unmatched names: [list, or "none"]
Possible duplicates: [list, or "none"]
Proceed? (y / edit #n / skip #n)
```

After writing:

```
ENTERED IN NINETY: [tool] · Team: [team]
Created: [N] · Skipped: [N] ([reason])
Verified in list view: [yes / no, with what differs]
Still needs you: [anything left]
```

## Failure modes

- **Wrong team.** Saving before checking the team dropdown files the item where nobody looks. Check it every time.
- **Guessing a person.** A near-match name assigned without asking puts a Rock on the wrong owner. Ask.
- **Rewording the source.** The team agreed on specific words. Enter them as written.
- **Duplicates on a second run.** Running a load twice doubles everything. Check the list first.
- **Assuming a save.** Navigating away from a screen that needs an explicit save loses the entry. Confirm the item is in the list.
- **Trusting remembered layouts.** Labels and positions change between releases and can be renamed per company. Read the live screen.
- **Acting beyond the request.** Do not invite users, change roles, or delete items as a side effect of a data load.

## Example

User: "Load the three Q2 Rocks from my planning doc into Ninety for the Operations team."

```
READY TO ENTER: Rocks · Team: Operations · 3 items

| # | Title (as written) | Owner | Due / Goal | Notes |
|---|---|---|---|---|
| 1 | Second crew lead hired and trained | J. Rivera | Jun 30 | Company Rock |
| 2 | Install process documented and used on 3 jobs | J. Rivera | Jun 30 | 3 Milestones |
| 3 | Fleet maintenance schedule live | "Sam" | Jun 30 | |

Unmatched names: "Sam" (the Directory has Sam Okafor and Samira Lund)
Possible duplicates: none
Proceed? (y / edit #n / skip #n)
```

User: "Sam Okafor. Go."

```
ENTERED IN NINETY: Rocks · Team: Operations
Created: 3 · Skipped: 0
Verified in list view: yes
Still needs you: add Milestone dates for Rock 2 once the job schedule is set
```

---

EOS, Entrepreneurial Operating System, Traction, Level 10 Meeting, V/TO, and related names are trademarks of EOS Worldwide, LLC. This skill is an independent aid and is not affiliated with or endorsed by EOS Worldwide or Ninety.
