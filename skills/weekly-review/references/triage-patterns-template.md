# Task Triage Patterns (template)

Copy this file to the playbook path in Setup (default `context/triage-patterns.md`) and keep it there. One copy serves all three skills. `todo-review` and `weekly-review` read it first on every run and append to it last, only with your OK. `daily-checkin` reads the ranking rules.

## Section A: Standing rules

Rules you set up front. Edit freely.

### Route and tag

| If the card is about | Home board | Area tag |
|---|---|---|
| `<example: paid ads, content, email campaigns>` | `<Company board>` | Marketing |
| `<example: checklists, onboarding, how we do things>` | `<Company board>` | Operations |
| `<example: errands, health, family>` | `<Personal board>` | Personal |

Tag by area, not by activity type.

### Keep, cut, defer

- Cut: `<example: anything already tracked in the team tracker>`
- Defer to backlog: `<example: ideas with no owner and no date>`
- Keep: `<example: anything a customer is waiting on>`

### Prioritization patterns

1. `<example: customer-urgent work first>`
2. `<example: this week's priorities next>`
3. `<example: self-development last>`

### Weekly theme keywords

Used by `weekly-review` to scan boards by theme.

| Theme | Keywords |
|---|---|
| `<example: Hiring>` | hire, interview, job post, candidate, onboarding |
| `<example: Sales>` | proposal, lead, follow up, pricing, demo |

## Section B: Learned overrides

Added by the skills after a run, one dated row per learning. These win over Section A.

| Date | Type (route / tag / keep-cut / rank) | Rule | What was wrong |
|---|---|---|---|
| YYYY-MM-DD | rank | `<example: customer-waiting work outranks internal process work>` | Ranked a checklist above a client reply |

## Section C: Run log

One dated line per run that produced a learning. Clean runs write nothing.

- YYYY-MM-DD: `<daily or weekly>`, learned: `<one line>`
