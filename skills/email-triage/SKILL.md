---
name: email-triage
description: "Triages an email inbox down to what needs you. Sorts recent mail into five labels (Follow-Up, Awaiting Response, Bills, To Read, and To Delete), archives the rest, applies the labels, and reports a short summary that leads with what needs action. Read-and-label only: never sends and never deletes. Learns from corrections through a patterns playbook it reads first and updates last. Use when the user wants their inbox sorted. Triggers on 'triage my inbox', 'go through my email', 'check my email', 'clean up my inbox', 'inbox zero'."
---

# Email Triage

## Purpose

Sort an inbox into five intent-based labels (Follow-Up, Awaiting Response, Bills, To Read, and To Delete), archive the rest, and report back with action items first and everything else as counts. This is a **closed loop**: read the learned patterns before classifying, capture new learnings after. Each run gets a little more accurate for this user.

## When to use

- The user asks to triage, check, or clean up their email.
- Another skill (`daily-checkin`, `todo-review`) calls for the triage step.

## Setup

Fill this in once. If any value is still a placeholder, ask the user. **Never guess a label ID or an account.**

| Setting | Your value |
|---|---|
| Mail tool | `<MAIL_TOOL>` (a mail connector, an MCP server, or a local script) |
| Accounts | `<ACCOUNT_1>` (default), `<ACCOUNT_2>`, ... with a short nickname for each |
| Which accounts get a Bills label | `<ACCOUNTS_WITH_BILLS>` (usually personal ones) |
| Label IDs per account | Follow-Up `<ID>`, Awaiting Response `<ID>`, Bills `<ID>`, To Read `<ID>`, To Delete `<ID>` |
| VIP list per account | `<VIPS>`: senders that are never archived (clients, leads, employer, family) |
| Lookback window | `<WINDOW>` (default 7 days) |
| Patterns playbook | `<PLAYBOOK_FILE>` (default `references/email-triage-patterns.md`, start from the template in this skill's `references/`) |

## The labels

Everything triaged LEAVES the inbox. The user works from the labels.

- **Follow-Up**: the user owes a reply or action. Someone asked them something.
- **Awaiting Response**: the user sent the last message and is waiting on a reply.
- **Bills**: a payment is due, late, or owed.
- **To Read**: useful information, newsletters, how-tos. No action.
- **To Delete**: a safety-net delete queue. The user empties it by hand. Never auto-trash.
- Everything else: archived with no label.

**Exception, stays in the inbox with no label:** unaccepted calendar invitations, upcoming appointment reminders, upcoming reservations, parcel pickup notices, and the user's own automated daily reports. The user handles those directly. A thank-you or receipt for a *past* appointment, or a "delivered" notice, goes to To Delete.

## Rules (read first)

- Never send, delete, or forward. Labeling, archiving low-value mail, and saving drafts are allowed.
- Never archive mail from a VIP.
- Be conservative with personal inboxes. Bills and money mail are never archived.
- When unsure, leave it in the inbox or lean Follow-Up. Surfacing beats hiding.

## Procedure

1. **Read the playbook first**, then the Setup values for the account. The playbook's learned overrides win over the default signals below.

2. **Pick the account.** If the user names one, triage that one. Otherwise run every account in turn, label each independently, and report per account.

3. **Pull recent inbox mail** for the lookback window.
   - **Only triage untriaged mail.** After fetching, drop any message that already carries one of this account's triage label IDs. This is what stops labeled items from resurfacing every run.
   - Filter by **label ID in code**, not in the search query. Label names with brackets, spaces, or emoji often do not match a provider's search syntax, and an exclusion that matches nothing fails silently.

4. **Classify each message** in this priority order: VIP, Bills, Follow-Up, Awaiting Response, To Read, To Delete, Archive.
   - **Follow-Up**: a VIP, client, or lead with an ask, a direct question, a request, or a security alert to verify.
   - **Awaiting Response**: a thread where the user sent the last message. Hard to detect from inbox mail alone, so it is mostly applied when the user says so.
   - **Bills**: a payment due, late, or owed. Check the sender type and the body, not only the subject. A receipt or proof of payment is NOT a bill. Archive it.
   - **To Read**: newsletters, how-tos, reports, reference.
   - **To Delete**: mail with no further use once seen: a thank-you or receipt for a past appointment, a "delivered" notice, an expired offer, a notice about an event that has passed. Add the label and remove it from the inbox. Never trash it. The user empties the queue by hand. Never put VIP, Bills, or Follow-Up mail here. If you are unsure whether the user would want it kept, Archive it instead.
   - **Archive (no label)**: purchase receipts and proof of payment worth keeping as a record, FYI and CC mail with no action, routine confirmations, noise.

5. **Apply labels** with the IDs from Setup.

   | Class | Label | Inbox | Read state |
   |---|---|---|---|
   | Follow-Up | add | remove | leave unread |
   | Bills | add | remove | leave unread |
   | Awaiting Response | add | remove | leave as is |
   | To Read | add | remove | leave unread |
   | To Delete | add | remove | mark read |
   | Archive | none | remove | mark read |
   | Stay-in-inbox exceptions | none | keep | leave as is |

   Log each result and verify the label landed by reading the message back.

6. **Report back** using the output template.

7. **Offer the next step.** Ask if the user wants draft replies for any Follow-Up items. Save them as drafts. Never send.

8. **Capture learnings (close the loop).** Last step, every run.
   - Candidate learnings are: the user corrected a label ("that's a receipt, not a bill"), stated a rule ("anything from the accountant goes to Follow-Up"), or confirmed a judgment call on a new edge case.
   - If at least one came up, show a short "here's what I learned this run, save these?" list. **Only on the user's OK**, append the durable ones to the playbook, dated.
   - If nothing new came up, write nothing. Never pad the playbook.

## Output template

```
EMAIL TRIAGE: [account nickname] ([N] scanned)

Follow-Up ([N])
1. [who] → [what's needed]
2. [who] → [what's needed]

Bills ([N])
1. [who] → [amount] due [date]

Awaiting Response: [N] ([one-line theme])
To Read: [N] ([one-line theme])
To Delete: [N]
Archived: [N]
Left in inbox: [N] (invites, upcoming appointments)

Want drafts for any of the Follow-Up items?
```

When several accounts are triaged, lead with the combined Follow-Up and Bills lists across accounts, then the per-account counts.

## Failure modes

- **Guessed label IDs.** A wrong ID applies the wrong label or fails silently. If Setup is incomplete, stop and ask.
- **Query-string exclusions that match nothing.** Excluding already-labeled mail by label name can silently do nothing. Filter by ID after fetching.
- **Receipts filed as bills.** Read the body. "Payment received" is a receipt.
- **Re-proposing the stay-in-inbox items.** Invitations and upcoming reminders have no label, so they appear untriaged every run. Recognize them and leave them. They clear when the user handles them.
- **Auto-deleting.** To Delete is a manual queue. This skill never moves anything to trash.
- **Unverified writes.** Tool output can be garbled or truncated. Read the message back to confirm the label landed before reporting a count.
- **Expired login.** If a mail account fails authentication, tell the user which account needs to be reconnected, then continue with the others.
- **Padding the playbook.** A learning the user did not confirm does not get saved.

## Example

```
EMAIL TRIAGE: work (31 scanned)

Follow-Up (3)
1. Dana at the print shop → wants final artwork by Thursday
2. New lead via the contact form → asked for pricing on a redesign
3. Bank security alert → confirm the new device sign-in

Awaiting Response: 2 (both proposal follow-ups)
To Read: 6 (industry newsletters, one platform changelog)
To Delete: 4
Archived: 14
Left in inbox: 2 (one invite, one dentist reminder for Friday)

Want drafts for any of the Follow-Up items?
```

After the run the user says "newsletters from the trade association are noise, archive them." The agent shows that as a learning, the user approves, and the playbook gets one dated override row.

---

Label structure adapted from Chris Blattman's public triage materials.
