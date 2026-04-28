---
description: Analytical prioritization across the full backlog — blockers, staleness, context cost.
argument-hint: [scope — e.g. this-week, this-sprint, "<project name>", free text]
allowed-tools: [Bash, Read]
---

## Context

- Today: !`date +%Y-%m-%d`
- Current user: !`basecamp me --jq '.data | {id, name}'`
- Assignments (priorities + non-priorities): !`basecamp assignments --json --jq '.data'`
- Cross-project assigned todos: !`basecamp reports assigned --json --jq '.data'`
- Overdue: !`basecamp reports overdue --json --jq '.data'`
- Notifications (signals items waiting on the user): !`basecamp notifications --json --jq '.data'`

## Task

Produce an analytical prioritization of the user's backlog. **No mutations — advisory only.**

This command is distinct from `/pl-plan-my-day`: plan-my-day scopes to today and biases toward "what's due soon"; `/pl-prioritize` looks at the whole backlog and ranks on multiple axes.

Scope from `$ARGUMENTS`:

- `this-week` → filter to todos due ≤ 7 days OR unscheduled with recent activity.
- `this-sprint` → filter to todos due ≤ 14 days OR unscheduled with recent activity.
- `"<project name>"` → filter to todos whose project name matches.
- Free text or empty → include everything; use the text as a topical hint to explain relevance in the output.

### 1. Build the candidate set

Merge `assignments`, `reports assigned`, and `reports overdue` by todo ID. Deduplicate. Apply the scope filter.

Pick the top ~15 candidates for deep analysis (sorted by a coarse "how fresh / how urgent" score: overdue > due soon > priority-flagged > other).

For each of those 15, pull the detail (in parallel when possible):

```bash
basecamp todos show <id> --in <project> --json
```

This gives description + recent comments, needed for blocker detection.

### 2. Score on these axes

- **Due proximity** — overdue > due today > due this week > undated.
- **Blocker pressure** — does the todo description or most recent comment mention `waiting on`, `blocked by`, `pending review`, `need <someone>`, or is the latest comment from someone else asking the user a question that hasn't been answered (based on `creator.id != me.id`)?
- **Downstream risk** — does this todo's project have other todos that reference it by ID or title keywords?
- **Staleness** — in-progress todo (started but not done) with no comment/update in > 7 days.
- **Context cost** — prefer grouping todos in the same project, even if it slightly reorders by raw priority, to reduce switching.
- **Already-in-review** — titles starting with `👀 ` go to a separate section; do not rank them in "Work on next."

### 3. Output (Markdown)

Three sections:

**🎯 Work on next (top 5)**

Numbered list. For each:

- **1. <title>** — <project> · due <date or "undated">
  - *Why:* <1 line summarizing which axes weighed in>.
  - *Blockers:* <if any, concrete — "waiting on Alice's schema decision from YYYY-MM-DD"; else omit the line>
  - *Link:* <app_url>

**👀 Monitor / nudge**

Todos awaiting someone else (titles with `👀 `) + todos with an external blocker the user could ping. Short table: **Todo** · **Project** · **Who** · **Last update**.

**🪑 Parking lot**

Stale or low-signal todos that probably should be trashed or rescoped. For each, suggest a concrete action:

- `Stale since YYYY-MM-DD — consider basecamp recordings trash <id> or post a status comment.`

Do **not** execute any of the suggestions. The command prints advice; the user decides.

End with a one-line total: `Analyzed N todos across M projects.`

See @~/.claude/skills/basecamp/SKILL.md for flag details.
