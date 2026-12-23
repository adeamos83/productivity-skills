# Vault schema (template)

This file is the agent's map of your vault. The layout below is a working default. Replace it with what your vault actually looks like, and keep it current. The agent verifies paths before writing, because vaults change.

## Top-level organization

This default organizes by life or work domain first, then by PARA (Projects, Areas, Resources, Archive) inside each domain. PARA and the term 'second brain' come from Tiago Forte's work. This skill is independent and not affiliated.

The default top-level folders:

- `Personal/`
- `Work/` (one folder per business or job, if you have several)
- `Knowledge/` (evergreen concepts and frameworks)
- `Sources/` (raw material: clippings, transcripts, imports)
- `Daily Notes/` (one note per day, named `YYYY-MM-DD.md`)
- `Projects/` (one note per active project)
- `_Archive/`
- a root schema file such as `CLAUDE.md` or `README.md` that states your rules

Each domain can hold `Projects/`, `Areas/`, `Resources/`, a `_context/` folder of durable facts, and an `_index.md` dashboard.

## Ownership boundaries

List any folders that another tool also writes to (a capture device, a meeting recorder, an assistant integration). The agent may read and link to them, and append or patch within their existing format, but must not rename, move, or restructure them without your explicit permission.

Example:

- `Daily Notes/`: also written by my voice-capture tool. Raw capture lives under `## Capture`.
- `Projects/`: also written by my assistant integration.

## Source layers

Say what each layer is for, so the agent keeps them distinct:

- Daily notes hold raw capture sections plus the daily synthesis.
- Project notes hold current state and a compact log that links to daily notes.
- A project work journal outside the vault, if you keep one, holds detailed implementation history.
- `Sources/` holds raw material.
- `_context/` holds durable facts meant for reuse.
- `Knowledge/Concepts/` holds distilled concepts and frameworks.

## Source of truth

Write down any place where something outside the vault outranks it. For example: "For brand facts, the website repository wins over the vault's short context summary."

Raw captures often mix unrelated topics and contain transcription errors. They are evidence for synthesis, not verified facts.

## Note conventions

Common frontmatter types: `dashboard`, `context`, `note`, `project`, `person`, `source`, `concept`. A concept note might use:

```yaml
type: concept
status: developing
title: "Context Engineering"
tags: [concept, context-engineering]
related: ["[[another-concept]]"]
sources: ["[[source-note]]"]
```

Use absolute ISO dates in stored notes. Preserve wikilinks. Reuse a small tag vocabulary. Update the relevant `_index.md` when adding durable material.

## Connector notes

Record anything you learn about how your Obsidian connector behaves. For example, if "recent changes" or "periodic note" helpers time out, tell the agent to list the folder and read dated files directly.
