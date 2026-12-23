# Narrative synthesis and framework development

## Daily synthesis shape

Adapt headings to the material. A useful default is:

```markdown
## Daily synthesis

### Today in brief

A compact account of the day's purpose, movement, and outcome.

### How the work unfolded

A coherent narrative by project or theme. Explain pivots and relationships.

### Decisions made

Consequential choices and their reasons.

### What I learned

Specific, non-obvious discoveries.

### Frameworks and connections

Reusable models and cross-project patterns, with provenance.

### Open loops

Only credible unresolved work and its current state.
```

Do not force empty sections. Use prose for the story and bullets for scannable outcomes.

## Context-complete test

An unfamiliar reader should be able to answer:

1. What mattered today?
2. What were the important starting conditions?
3. What actually happened?
4. How did the thinking or implementation change?
5. Which decisions were made and why?
6. What was learned?
7. Did a reusable framework emerge?
8. What exists now?
9. What is genuinely unresolved?

If the original chat is required, add context. Summarize rather than replaying turns.

## Relationship to raw capture

The daily synthesis interprets evidence but does not replace it. Preserve raw capture sections. When evidence is noisy, say so in the synthesis or omit an unverified claim. A later correction should revise the synthesis and mark the earlier conclusion corrected or superseded.

## Framework promotion test

Promote a candidate into `Knowledge/Concepts/` when most of these are true:

- it solves a recurring problem;
- its core idea can be stated clearly;
- it has repeatable components or a decision rule;
- it appears in more than one example, or the user explicitly established it;
- its limitations can be stated honestly;
- a future decision could materially improve by using it.

Do not promote ordinary facts, catchy labels without mechanics, or a source transcript's use of the word "framework".

## Evergreen concept shape

Follow existing vault conventions while extending provenance:

```markdown
---
type: concept
status: emerging
origin: inferred
title: "Check Where the Audience Sees It"
tags: [concept, decision-making]
related: ["[[done-means-verified]]"]
projects: ["[[project-one]]", "[[project-two]]"]
evidence:
  - "[[Daily Notes/2026-09-04]]"
updated: 2026-09-07
---

# Check Where the Audience Sees It

## Problem

## Core idea

## Components

## Evidence and origin

## When to use it

## Limitations

## Evolution

## Connections
```

Use `origin: inferred` unless the user or team deliberately named or endorsed the model. Status maps to maturity: candidate, emerging, established, revised, or retired.

## Cross-project connection test

Shared vocabulary is not enough. A cross-project framework requires the same reasoning relationship in materially different contexts. For example, three unrelated projects might each teach the same lesson: a newsletter looked fine in the editor but arrived with a broken image, a price change was saved in the admin screen but the public shop page still showed the old price, and a meeting was moved on one calendar but the guests' invites never updated. Different tools, same reasoning: do not trust the screen where you made the change, check the result where the audience actually sees it. That shared relationship is what makes it one framework.

Explain the evidence and keep the inference label until the user adopts it.

## Project-state maintenance

Project pages describe the present; daily notes preserve the journey. When updating project state:

- replace obsolete current-state claims rather than stacking new contradictory summaries;
- preserve historical log entries;
- mark decisions superseded when later work changes them;
- remove an item from Open threads when evidence shows completion;
- link to the daily story and, if you keep one, the project work journal for detail.

