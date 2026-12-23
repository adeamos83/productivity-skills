# Productivity Skills

Eleven skills for Claude Code and other agents that read `SKILL.md` files. Each one fixes a problem I kept hitting while running my own work day.

## Knowledge

| Skill | What it fixes |
|---|---|
| [second-brain](skills/second-brain/SKILL.md) | Notes pile up as disconnected fragments. This keeps an Obsidian vault as a readable story: daily synthesis, current project state, and reusable frameworks, with the raw evidence preserved. |
| [corrections-ledger](skills/corrections-ledger/SKILL.md) | You correct the agent, and next session it makes the same mistake. This writes every correction to one file as a dated, scoped rule, reads it at session start, and checks output against it. |

## Chief of staff

| Skill | What it fixes |
|---|---|
| [daily-checkin](skills/daily-checkin/SKILL.md) | You start the day not knowing what to do first. This pulls calendar, email, and tasks and hands back a ranked plan of 3 to 5 items with time estimates. |
| [email-triage](skills/email-triage/SKILL.md) | The inbox is a mix of asks, bills, and noise. This sorts it into five labels (Follow-Up, Awaiting Response, Bills, To Read, and To Delete), archives the rest, and lists what needs a reply. It never sends or deletes. |
| [todo-review](skills/todo-review/SKILL.md) | The task board drifts out of date by evening. This clears new captures, fixes vague cards, re-ranks against the week's priorities, and sets tomorrow's top 3. |
| [weekly-review](skills/weekly-review/SKILL.md) | The backlog rots because nobody looks at it. This scans every board once a week by the week's themes, cuts stale cards, and pulls the right ones into the sprint. |
| [task-done](skills/task-done/SKILL.md) | Decisions made in a session are gone by the next one. This logs decisions, open questions, and follow-ups, and writes a short handoff note. |

## Running a company

| Skill | What it fixes |
|---|---|
| [eos-traction](skills/eos-traction/SKILL.md) | EOS advice stays abstract. This walks a leadership team through the tools and produces filled-in documents: V/TO, Accountability Chart, Scorecard, Rocks, Level 10 agenda. |
| [ninety-io](skills/ninety-io/SKILL.md) | Loading EOS data into Ninety by hand is slow and lands in the wrong team. This maps each task to the right tool and enters data in a checked, repeatable order. |
| [meeting-agenda-builder](skills/meeting-agenda-builder/SKILL.md) | Meetings start with no stated purpose or outcome. This asks six questions and writes a one-page agenda you can paste into a calendar invite. |

## Personal

| Skill | What it fixes |
|---|---|
| [goal-factoring](skills/goal-factoring/SKILL.md) | You chase a goal without knowing what it is really for. This coaches you one step at a time to the deeper goals and a cheaper route to all of them. |

## Install

Copy the skill folders you want into your skills directory.

```bash
git clone https://github.com/adeamos83/productivity-skills.git
```

```bash
cp -r productivity-skills/skills/daily-checkin ~/.claude/skills/
```

Use `~/.claude/skills/` for every project, or `.claude/skills/` inside one project. Restart your agent session so it picks the skill up.

## Setup

Most of these skills have a **Setup** section near the top of their `SKILL.md` with placeholders like `<TASK_BOARD_TOOL>` or `<PRIMARY_INBOX>`. Fill those in once with your own tools, accounts, and file paths. Until you do, the agent is told to ask instead of guessing.

**Chief of staff set.** The five skills work together: `weekly-review` stocks the week, `daily-checkin` plans the morning, `todo-review` closes the evening, `email-triage` is the inbox step the others call, and `task-done` captures a working session. They need a way to reach your calendar, mail, and task board (connectors, MCP servers, or local scripts). `daily-checkin`, `todo-review`, and `weekly-review` share one ranking and triage playbook in your workspace (default `context/triage-patterns.md`). The `references/triage-patterns-template.md` file in `todo-review` and `weekly-review` is a starting template to copy there. `email-triage` ships its own playbook template in `references/`. The skills add to these files as they learn your rules, only with your OK.

**corrections-ledger.** Needs only file access. It creates `corrections.md` on first use.

**second-brain.** Needs an Obsidian vault and a way for the agent to reach it. Before first use, edit [vault-schema.md](skills/second-brain/references/vault-schema.md) to match your vault.

**eos-traction and ninety-io.** `eos-traction` covers what the content should be. `ninety-io` covers where it goes in the app. Use them together.

## Using them

- "Plan my day" runs `daily-checkin`.
- "Triage my inbox" runs `email-triage`.
- "Plan tomorrow" runs `todo-review`.
- "Plan my week" runs `weekly-review`.
- "Wrap up" runs `task-done`.
- "Check the ledger" runs `corrections-ledger`.
- "Capture this in my second brain" runs `second-brain`.
- "Help me set our Rocks" runs `eos-traction`.
- "Add this Rock to Ninety" runs `ninety-io`.
- "Agenda for my meeting" runs `meeting-agenda-builder`.
- "I'm torn between two options" runs `goal-factoring`.

## Notes

- The chief of staff skills never send email and never delete mail or cards without a per-item OK. Board changes are proposed first, then written in one batch.
- `eos-traction` and `ninety-io` are independent aids. EOS, Entrepreneurial Operating System, Traction, Level 10 Meeting, V/TO, and related names are trademarks of EOS Worldwide, LLC. These skills are not affiliated with or endorsed by EOS Worldwide or Ninety.
- `goal-factoring` uses a technique taught by the Center for Applied Rationality. `daily-checkin`, `task-done`, `todo-review`, and `email-triage` adapt structure from Chris Blattman's claudeblattman project, used under the MIT License. See [NOTICE.md](NOTICE.md).
- `second-brain` never renames, moves, or restructures your vault without asking.

## License

MIT. See [LICENSE](LICENSE).
