# Email Triage Patterns (template)

Copy this file to the playbook path in the skill's Setup and keep it there. The `email-triage` skill reads it first on every run and appends to it last, only with your OK.

## Section A: Standing rules

Rules you set up front. Edit freely.

| Sender or signal | Goes to | Note |
|---|---|---|
| `<VIP sender or domain>` | Follow-Up | Never archive |
| `<Newsletter you actually read>` | To Read | |
| `<Receipts from a store>` | Archive | Receipt, not a bill |
| `<Utility company>` | Bills | Check the due date in the body |

## Section B: Learned overrides

Added by the skill after a run, one dated row per learning. These win over Section A and over the skill's default signals.

| Date | Sender or signal | Correct label | What was wrong |
|---|---|---|---|
| YYYY-MM-DD | `<example: trade association newsletter>` | Archive | Was filed To Read, user said it is noise |

## Section C: Run log

One dated line per run that produced a learning. Clean runs write nothing.

- YYYY-MM-DD: `<account>`, `<N>` scanned, learned: `<one line>`
