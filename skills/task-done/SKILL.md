---
name: task-done
description: "Captures a work session before it ends. Pulls out the decisions, open questions, follow-ups, and files touched, then writes them where they belong: real decisions into a decision log, a session entry into a session log, and a short handoff note for next time. Use at the end of a working session or when the user is about to stop. Triggers on 'done', 'wrap up', 'capture this session', 'we're done', 'close out', 'log this session'."
---

# Session Capture (task-done)

## Purpose

When a session ends, the decisions made in it are easy to lose. This skill extracts the facts of the session into fixed slots and writes them to three files, so the next session starts from where this one stopped.

This is a low-judgment, templated skill. Extract facts into slots and write. Do not re-analyze the session.

## When to use

- The user says they are done, wrapping up, or closing out.
- A long session is about to end and real decisions were made.

It only needs file access. No connectors are required.

## Setup

Fill this in once. Defaults work if the files live in the project root.

| Setting | Your value |
|---|---|
| Decision log | `<DECISION_LOG>` (default `decisions/log.md`) |
| Session log | `<SESSION_LOG>` (default `session-log.md`) |
| Handoff note | `<HANDOFF_FILE>` (default `HANDOFF.md`) |
| Project folder to match against | `<PROJECTS_DIR>` (default `projects/`) |
| Where standing preferences are saved | `<MEMORY_LOCATION>` (your agent's memory, or a `corrections-ledger` file) |

## Arguments

- *(none)*: full capture (decisions, questions, follow-ups, context, handoff)
- `quick`: decisions and follow-ups only. Skip the context summary.
- `decisions-only`: only append to the decision log. Nothing else.

## Procedure

### 1. Scope the session

- **Topic(s):** a 1 to 2 line summary of what was worked on.
- **Project(s) touched:** match against the project folder names, or "General".
- **Length:** one of the three below. If Brief and no argument was given, apply `quick`.
  - Brief: under 10 exchanges.
  - Medium: 10 to 30 exchanges on one topic.
  - Extended: more than 30 exchanges, or work that covered several topics or projects.

### 2. Extract

- **Decisions:** real calls the user made (policy or config changes, approach picks, commitments). These go in the decision log.
- **Open questions:** unresolved, deferred, or blocked items.
- **Follow-ups:** concrete next steps.
- **Artifacts:** files created or modified this session.
- **Preferences learned:** anything the user said about how they want things done.

### 3. Log real decisions to the decision log

For each genuine decision, append one line in this format. The log is append-only. Never edit old entries.

```
[YYYY-MM-DD] DECISION: ... | REASONING: ... | CONTEXT: ...
```

Use today's date. Log only meaningful calls, not routine task completion. If there were none, skip this step.

### 4. Write the session entry to the session log

Add a block at the top (newest first):

```markdown
---

## [YYYY-MM-DD HH:MM] [Topic]
**Projects:** [names or General]  ·  **Length:** [Brief/Medium/Extended]

### What got done
- ...

### Decisions
- ... (mirror what went to the decision log)

### Open items / next steps
- [ ] ...

### Artifacts
- [Created/Modified] `path`: what changed
```

If the session log does not exist, create it with a `# Session Log` header. In `quick` mode, skip the "What got done" detail.

### 5. Memory check

If the user stated a durable preference or correction this session ("always do X", "stop doing Y"), save it to the memory location from Setup, one fact per entry. Skip this step if nothing durable came up.

### 6. Write the handoff note (overwrite)

Write a note of 25 lines or fewer so the next session picks up cleanly:

```markdown
# Handoff: [YYYY-MM-DD]

## Where we left off
[1 to 2 lines]

## Active decisions (constrain next session)
- ...

## Next steps
- [ ] [most important first]

## Key files
- `path/to/file`: why it matters
```

Overwrite the previous handoff. It is a pointer, not a log. The session log keeps the history.

### 7. Confirm

```
--------------------
SESSION CAPTURED
--------------------
Topic: [summary]
Decisions logged: [N]  ·  Follow-ups: [N]  ·  Files: [N]
Logged to: [decision log], [session log]
Handoff: [handoff file] written
Open questions: [N] (pick up next time)
Next time: [most important follow-up]
--------------------
```

Omit the "Open questions" line when there are none.

## Failure modes

- **Fabricated decisions.** If the session was exploration only, say so and skip the decision log. Do not invent decisions to fill it.
- **Logging routine work as decisions.** "Fixed the typo" is not a decision. A decision changes what future sessions must respect.
- **Editing old log entries.** The decision log is append-only. A reversed decision gets a new line that says so.
- **A handoff that grows forever.** The handoff is overwritten each time and stays under 25 lines. History belongs in the session log.
- **Re-analyzing the session.** This skill records what happened. It does not offer new opinions on it.
- **Secrets in logs.** Never copy passwords, keys, or private personal data into any of the three files.

## Example

A medium session spent choosing how to store uploaded files for a small web app.

Decision log line:

```
[2026-03-03] DECISION: Store uploads in object storage, not the database | REASONING: Files will reach several GB and database backups would slow down | CONTEXT: Upload feature for the client portal
```

Confirmation:

```
--------------------
SESSION CAPTURED
--------------------
Topic: Chose storage approach for portal uploads, wrote the upload endpoint
Decisions logged: 1  ·  Follow-ups: 2  ·  Files: 3
Logged to: decisions/log.md, session-log.md
Handoff: HANDOFF.md written
Open questions: 1 (pick up next time)
Next time: Add the file size limit and its error message
--------------------
```

---

Structure adapted from Chris Blattman's public `done` skill.
