---
description: Block one Google Calendar slot for a Basecamp todo.
argument-hint: <todo-id-or-url> [--when "<natural or ISO>"] [--duration <minutes>] [--calendar "<name>"]
allowed-tools: [Bash, Read, AskUserQuestion]
---

## Context

- Arguments: $ARGUMENTS
- Today: !`date +%Y-%m-%d`
- Timezone: !`date +%z`
- gcalcli available: !`command -v gcalcli >/dev/null && echo yes || echo no`
- Per-repo basecamp config: !`cat .basecamp/config.json 2>/dev/null || echo "(none)"`

## Task

Create a single Google Calendar event for a Basecamp todo, then post a "Scheduled …" comment back on the todo.

### 0. Check gcalcli

If context shows `gcalcli available: no`, **stop immediately** and print:

```
gcalcli is not on PATH. Install it once with:
  pipx install gcalcli && gcalcli init
Then re-run this command.
```

Do not create a Basecamp comment or touch anything else.

### 1. Resolve the todo

- First positional = URL or ID (required).
- URL → `basecamp url parse "<url>" --json`.
- ID → project from `.basecamp/config.json` or AskUserQuestion from `basecamp projects list`.
- Fetch: `basecamp todos show <id> --in <project> --json`.

### 2. Resolve when / duration / calendar

- `--when "<value>"` → use as-is; gcalcli accepts natural language (`now`, `tomorrow 09:00`, `2026-04-29 14:00`).
- No `--when` → AskUserQuestion with 4 options: `now`, `next hour (in 60min)`, `this afternoon 14:00`, `tomorrow 09:00`. User-selected "Other" means re-prompt via AskUserQuestion with `header: "When"` and a single option labeled "Enter your own time" asking them to reply with the text.
- `--duration <N>` → minutes (accept 15, 30, 45, 60, 90, 120). Default 60.
- `--calendar "<name>"` → passed through. Default: `primary`.

### 3. Pick an emoji from the todo title

Heuristic (same as `/pl-plan-my-day`):

- `🔨` — code: `feat`, `fix`, `bug`, `implement`, `refactor`, `build`, `ship`, `.ts/.tsx/.cs/.py/.sql`
- `📝` — docs: `doc`, `readme`, `writeup`, `notes`, `spec`
- `💬` — support / reply: `reply`, `respond`, `support`, `answer`, `email`, `follow up`
- `🗓️` — meeting / review: `meeting`, `sync`, `review`, `call`, `interview`
- `👤` — personal (fallback): anything else

### 4. Create the event

```bash
gcalcli add \
  --calendar "<calendar>" \
  --title "<emoji> <todo-title-without-existing-emoji> (BC <todo-id>)" \
  --when "<when>" \
  --duration <minutes> \
  --description "<todo-app-url>

<first line of todo description, if any>"
```

Parse gcalcli's output. If the command exits non-zero, print gcalcli's stderr and stop without posting to Basecamp.

### 5. Post the Basecamp comment

```bash
basecamp comment <todo-id> "Scheduled <start> – <end> on <calendar> calendar." --in <project>
```

Use the resolved start time + start + duration for the end. Format human-friendly: `Tue Apr 28 14:00–15:00 GMT-3`.

### 6. Output

- Todo title + app URL.
- The calendar event title + the scheduled window.
- A note: `Run /pl-plan-my-day to schedule multiple at once.`

See @~/.claude/skills/basecamp/SKILL.md for flag details.
