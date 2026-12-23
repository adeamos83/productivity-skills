---
name: corrections-ledger
description: Keeps a running file of every correction the user gives the agent (what was wrong, the rule, the scope), reads it at the start of each session, and checks output against it so the same mistake is not repeated. Use at session start, whenever the user edits, rejects, or corrects the agent's work, and before delivering any draft or deliverable. Triggers on "that's wrong", "don't do that again", "I told you before", "remember this rule", "add that to the ledger", "check the ledger", "what are my standing corrections".
---

# Corrections Ledger

## Purpose

An agent forgets between sessions. A user who has to give the same correction twice stops trusting the agent. This skill turns every correction into a permanent, dated, scoped rule in one plain file, and makes the agent read that file before it works and check against it before it answers.

The ledger holds corrections only: things the user changed, rejected, or told the agent to stop or start doing. It is not a notes file, a style guide, or a task list.

## Setup

Fill this in once. If a value is still a placeholder, ask the user before the first write.

| Setting | Your value |
|---|---|
| Ledger file | `<LEDGER_PATH>` (default: `corrections.md` in the project root) |
| Scopes you use | `<SCOPES>` (default: `all` plus one word per kind of work, such as `email`, `code`, `reports`) |
| Confirm before saving | `<yes / no>` (default: yes, one line) |

If the ledger file does not exist, create it with the header shown under "Ledger file format".

## Ledger file format

One correction per line. Newest at the top. Never reorder old lines.

```markdown
# Corrections

Every time I edit or reject the agent's work, the reason goes here as a rule.
Agents read this before working. Newest at the top.

Format: YYYY-MM-DD · scope · rule (wrong: what was produced. right: what was wanted.)

---

2026-03-14 · reports · Round currency to whole dollars in summaries. (wrong: "$1,204.37". right: "$1,204".)
2026-03-09 · all · Never guess the cause of a failure. Ask, or cite the source. (wrong: stated the outage was a DNS issue with no evidence.)
```

Each line has four parts:

1. **Date** the correction was given, `YYYY-MM-DD`.
2. **Scope**: where the rule applies. `all` means everywhere. Otherwise one scope word from Setup.
3. **Rule**: an instruction the agent can follow next time, written as a positive or negative command. One sentence if possible.
4. **Evidence** in parentheses: what was wrong, and what was right when the user said it. Keep the user's own words where they are short.

Optional markers at the end of a line:
- `[until YYYY-MM-DD]` for a rule with an expiry or review date.
- `[superseded by YYYY-MM-DD]` when a newer line replaces it. Never delete the old line.

## Procedure

### 1. Read at the start of every session

1. Before any other work, read the whole ledger file.
2. Hold every line whose scope is `all` or matches the work at hand.
3. Skip lines marked `[superseded ...]`. For lines with `[until ...]` in the past, do not apply them and mention once that the rule has reached its review date.
4. If the file is missing, say so in one line and continue. Do not treat a missing file as "no corrections exist" if the user refers to past rules.

### 2. Capture when a correction happens

A correction is any of these:
- The user edits the agent's output and gives it back.
- The user rejects a draft and says why.
- The user says the agent got a fact, name, number, tone, format, or process wrong.
- The user states a standing preference ("always", "never", "from now on", "stop").

When one happens:

1. Fix the work in front of you first.
2. Turn the correction into a rule that would have prevented the mistake. Generalize one level, no further. "Don't call it a dashboard" becomes "Call the product a 'report', never a 'dashboard'", not "be careful with terminology".
3. Pick the narrowest true scope. Use `all` only when the user said so or the rule clearly applies to everything.
4. Search the ledger for an existing line on the same subject.
   - Same rule already there: do not add a duplicate. Tell the user it was already on the ledger and that you missed it.
   - Older rule that now conflicts: add the new line and mark the old one `[superseded by <new date>]`.
5. If "Confirm before saving" is yes, show the line and ask for a one-word OK. Then add it at the top of the list, under the `---`.
6. Reread the file after writing to confirm the line landed.

If the reason for a rejection is unclear, ask one short question. Never invent a reason.

### 3. Check before every output

Before delivering a draft, an answer with claims, a file, or an action taken on the user's behalf:

1. List the ledger lines in scope.
2. Test the output against each one. This is a literal check, line by line, not a general impression.
3. Fix every violation before the user sees it.
4. If two rules conflict, the newer line wins. Tell the user about the conflict so they can retire one.
5. If a rule cannot be followed in this case, say which rule and why, instead of silently breaking it.

Do not announce the check on every reply. Mention it only when a rule changed the output in a way the user would want to know, or when asked.

### 4. Keep the ledger healthy

When the user asks to review the ledger, or when it passes about 50 active lines:

1. Group lines that say the same thing and propose one merged rule for each group.
2. List rules past their `[until ...]` date and ask keep or retire.
3. List rules that have not been relevant in a long time and ask keep or retire.
4. Apply only what the user approves. Merged and retired lines get `[superseded ...]`, they are not deleted.

## Output templates

**When capturing a correction:**

```
Ledger entry:
YYYY-MM-DD · [scope] · [rule] (wrong: [what I produced]. right: [what you wanted].)
Save it? (y / edit)
```

**When asked "what are my standing corrections" or "check the ledger":**

```
CORRECTIONS IN FORCE ([N] active, [M] superseded)

all
- [rule] (YYYY-MM-DD)

[scope]
- [rule] (YYYY-MM-DD)

Up for review: [rules past their until date, or "none"]
```

**When a rule changed the output:**

```
Applied from the ledger: [rule, short] ([date]).
```

## Failure modes

- **Vague rules.** "Be more careful with numbers" cannot be checked. Every rule must be specific enough that a different agent could test an output against it.
- **Over-generalizing.** One rejected headline does not mean "never use questions in headlines". Record what the user actually objected to.
- **Scope creep to `all`.** A rule for one kind of work applied everywhere causes new mistakes. Default to the narrow scope.
- **Recording without checking.** A ledger that is written to and never read before output does nothing. Step 3 is the point of the skill.
- **Silent deletion.** Removing old lines hides why a rule changed. Supersede, do not delete.
- **Logging non-corrections.** Routine instructions for one task ("make this one shorter") are not standing rules. If unsure whether it is permanent, ask.
- **Storing sensitive data as evidence.** Do not copy passwords, private client details, or personal data into the evidence part. Describe the mistake instead.
- **Guessing the reason.** When a draft is rejected without a reason, ask. A wrong rule is worse than no rule.

## Example

Session 1. The agent drafts a status update that says "the migration is 90% done".

User: "Don't give me percentages you made up. Say what's finished and what's left."

The agent fixes the update, then shows:

```
Ledger entry:
2026-03-14 · reports · Report progress as what is finished and what is left, never as an estimated percentage. (wrong: "the migration is 90% done". right: "4 of 6 tables moved, 2 left".)
Save it? (y / edit)
```

User: "y". The line goes to the top of `corrections.md`.

Session 2, a week later, new chat. The agent reads the ledger first. Asked for a project summary, its first draft says "roughly two thirds complete". The pre-output check catches the `reports` rule, and the delivered summary says "8 of 12 tasks closed, 4 open" instead. The user never sees the mistake a second time.
