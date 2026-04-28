---
description: Show all Basecamp todos assigned to me across projects, overdue first.
argument-hint: (no arguments)
allowed-tools: [Bash, Read]
---

## Context

- Current user: !`basecamp me --jq '.data | {id, name, email_address}'`
- Assignments (priorities + non-priorities): !`basecamp assignments --json --jq '.data'`
- All assigned todos (cross-project): !`basecamp reports assigned --json --jq '.data'`
- Overdue (cross-project): !`basecamp reports overdue --json --jq '.data'`

## Task

Render a single Markdown report of the current user's Basecamp workload.

Rules:

1. Use **only** the data above — do not make additional Basecamp calls unless a field is missing.
2. Merge the three sources by todo ID. `assignments` gives the priority/non-priority split; `reports assigned` gives cross-project breadth; `reports overdue` flags overdue state.
3. Split the output into three Markdown sections, in this order:
   - **Overdue** — items from `reports overdue`.
   - **Up next** — items from `assignments`/`reports assigned` **excluding**:
     - anything in Overdue (already shown).
     - todos whose title starts with `👀 ` (these go in the last section).
   - **Awaiting review (`👀`)** — any todo whose title starts with the eyes emoji, regardless of due state. These are blocked on someone else.
4. Within each section, sort by due date ascending (undated at the bottom), then by project name.
5. Table columns: **Project** · **Todo** · **Due** · **URL**. Each row's URL links to the todo's `app_url`.
6. If a section has no items, print `_None._` under its header.
7. At the end, print a one-line summary: `Total open: N (overdue: X · awaiting review: Y).`

Do **not** perform any writes. This command is purely read-only.

See @~/.claude/skills/basecamp/SKILL.md for flag details.
