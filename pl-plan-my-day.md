---
description: Propose today's top todos, confirm picks, optionally block time on Google Calendar.
argument-hint: [focus — free-text hint, e.g. "billing week" or "ship Jobs Lake demo"]
allowed-tools: [Bash, Read, AskUserQuestion]
---

## Context

- Arguments: $ARGUMENTS
- Today: !`date +%Y-%m-%d`
- Timezone: !`date +%z`
- Assignments (priorities + non-priorities): !`basecamp assignments --json --jq '.data'`
- Overdue: !`basecamp assignments due overdue --json --jq '.data'`
- Due today: !`basecamp assignments due due_today --json --jq '.data'`
- Due tomorrow: !`basecamp assignments due due_tomorrow --json --jq '.data'`
- Due later this week: !`basecamp assignments due due_later_this_week --json --jq '.data'`
- gcalcli available: !`command -v gcalcli >/dev/null && echo yes || echo no`
- pl-pick available: !`test -f ~/.claude/lib/pl/pl-pick.mjs && test -d ~/.claude/lib/pl/node_modules && echo yes || echo no`

## Task

Plan today. Advisory for the ranking; can mutate **only** Google Calendar (and post a per-event Basecamp comment) if the user opts in.

### 1. Propose ≤6 todos

Merge all the "due" buckets + priorities. Remove any todo whose title starts with `👀 ` (awaiting review — not my court).

Rank within this union:

- Overdue first, by days-overdue descending.
- Then due today, then due tomorrow, then later this week.
- Then priority-flagged non-due items.
- Break ties by project grouping (keep same-project items adjacent) and by the `$ARGUMENTS` focus hint (boost items whose title/description/project matches keywords in the hint).

Cap at 6. If `$ARGUMENTS` names a topic and fewer than 6 match, still cap at the 6 overall best — the hint is a bias, not a hard filter.

Emit the proposal as a numbered Markdown list, each line:

```
N. <title>  — <project> · due <date or "undated">
    Why: <1 line on which axis weighed in>
```

### 2. Confirm picks

If pl-pick is available → call multiselect, seeded with all 6 pre-checked but allowing extras from a longer candidate pool (top 15 overall):

```bash
node ~/.claude/lib/pl/pl-pick.mjs "$(cat <<'JSON'
{
  "mode": "multiselect",
  "message": "Confirm today's picks (space to toggle, enter to confirm):",
  "items": [
    {"value": "<id>", "label": "<title>", "hint": "<project> · <due>", "selected": true}
  ]
}
JSON
)"
```

If pl-pick is **not** available → AskUserQuestion with the top 4 asking "Which of these should stay in the plan?" (multi-select). Note the limitation in the response.

If the user cancels (`ok:false`), abort silently.

### 3. Ask about calendar blocking

AskUserQuestion (single, yes/no) — header "Block time", options:

- "Yes, block time on Google Calendar" (recommended)
- "No, just keep the ranking"

If No → skip to step 6.

If Yes and `gcalcli available: no` → print the install hint (same wording as `/pl-block-time`), skip to step 6. **Do not abort the command**; the ranking is still useful.

### 4. Define slots

If pl-pick is available → call slots mode:

```bash
node ~/.claude/lib/pl/pl-pick.mjs '{"mode":"slots","message":"Enter today's time slots (e.g. 09:00-10:30, 11:00-12:30, 14:00-15:30):"}'
```

The helper returns `{ok:true, slots:[{start,end}, ...]}`.

If pl-pick is not available → AskUserQuestion asking the user to type slots as free text in one option's note; then parse server-side with the same regex the helper uses (`HH:MM` with optional am/pm, `-` or `–` separator).

### 5. Assign todos to slots

If pl-pick is available → call assign mode, passing the confirmed todo list + parsed slots:

```bash
node ~/.claude/lib/pl/pl-pick.mjs "$(cat <<'JSON'
{
  "mode": "assign",
  "items": [{"value":"<id>","label":"<title>","hint":"<project>"}],
  "slots": [{"start":"09:00","end":"10:30"}]
}
JSON
)"
```

Returns `{ok:true, assignments:[{item,slot}], unassigned:[...]}`.

Fallback without pl-pick: pair them in order — first todo → first slot, etc. Warn the user this was auto-matched.

### 6. Create calendar events

For each `{item, slot}`:

- Compute duration in minutes: `slot.end - slot.start`.
- Pick emoji (same heuristic as `/pl-block-time`):
  - `🔨` code · `📝` docs · `💬` support/reply · `🗓️` meeting/review · `👤` personal.
- Call:

  ```bash
  gcalcli add \
    --calendar "primary" \
    --title "<emoji> <title-without-existing-emoji> (BC <todo-id>)" \
    --when "<YYYY-MM-DD> <HH:MM>" \
    --duration <minutes> \
    --description "<app-url>

  <first line of todo description>"
  ```

- On success, post to Basecamp:

  ```bash
  basecamp comment <todo-id> "Scheduled <start>–<end> (primary calendar)." --in <project>
  ```

- On gcalcli error, skip that item, collect the error, continue with the rest.

### 7. Output

Final report (Markdown):

- **Today's plan** — ordered list of `N. <title> — <start>–<end>` lines.
- **Unassigned** — any todos the user picked but didn't slot.
- **Errors** — any gcalcli failures, one per line with the todo title + error.
- Footer: `Run /pl-reflect at end of day to review what shipped.`

See @~/.claude/skills/basecamp/SKILL.md for flag details.
