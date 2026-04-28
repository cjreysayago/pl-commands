---
description: Interactive "what next?" — pick an actionable todo and hand off to /pl-work-on.
argument-hint: (no arguments)
allowed-tools: [Bash, Read, AskUserQuestion]
---

## Context

- Current user: !`basecamp me --jq '.data | {id, name}'`
- Open assigned todos: !`basecamp reports assigned --json --jq '.data'`
- Overdue: !`basecamp reports overdue --json --jq '.data'`
- pl-pick available: !`test -f ~/.claude/lib/pl/pl-pick.mjs && test -d ~/.claude/lib/pl/node_modules && echo yes || echo no`

## Task

Help the user choose one todo to start working on right now.

1. Build an **actionable list**: open assigned todos, filtered to remove:
   - Titles starting with `👀 ` (awaiting review — not my court).
   - Todos with a blocker signal in the first-line description (e.g., starts with `blocked by`, `waiting on`) unless they're overdue.
2. Sort: overdue first, then by due date ascending, then by project name.

**Selection:**

- If pl-pick is available → call:
  ```bash
  node ~/.claude/lib/pl/pl-pick.mjs "$(cat <<'JSON'
  {
    "mode": "select",
    "message": "Which todo should I work on?",
    "items": [
      {"value": "<todo-id>", "label": "<title>", "hint": "<project> · <due or 'no due'>"}
    ]
  }
  JSON
  )"
  ```
  Parse stdout JSON; if `ok:false`, stop silently (user cancelled).
- Else → fall back to AskUserQuestion with the top 4 items, noting in the question preview that the full list was truncated and suggesting `cd ~/.claude/lib/pl && npm install` to enable the richer picker.

**Hand off:**

Once a todo is picked, **do not mutate state here**. Tell the user:

> Picked **<title>** (`<id>`). Run `/pl-work-on <id>` next to create a branch (if needed) and mark the todo as started.

…and print the direct `basecamp` URL to the todo so they can double-check.

See @~/.claude/skills/basecamp/SKILL.md for flag details.
