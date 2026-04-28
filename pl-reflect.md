---
description: End-of-day reflection — shipped, in-flight, blockers, carried over, lessons.
argument-hint: [date — default "today"; also accepts "yesterday", "2026-04-28", "last-friday"]
allowed-tools: [Bash, Read, AskUserQuestion]
---

## Context

- Arguments: $ARGUMENTS
- Now: !`date +"%Y-%m-%d %H:%M %z"`
- Current user: !`basecamp me --jq '.data | {id, name, email_address}'`
- Git user email: !`git config user.email 2>/dev/null || echo "(not set)"`
- gcalcli available: !`command -v gcalcli >/dev/null && echo yes || echo no`

## Task

Produce an end-of-day reflection. Read-only by default; optionally post as a Basecamp message if the user wants to share it with a project.

### 1. Resolve the target date

- `today` (default) → `date +%Y-%m-%d`.
- `yesterday` → `date -d "yesterday" +%Y-%m-%d` (or `date -v -1d +%Y-%m-%d` on BSD / macOS — prefer `date -d` on this Windows Git-Bash).
- `last-friday`, `last-monday`, etc. → `date -d "last friday" +%Y-%m-%d`.
- ISO date → use verbatim.

Compute window: `<date>T00:00:00<tz>` to `<date>T23:59:59<tz>` in the user's local timezone (from context).

### 2. Gather data (read-only)

Run these in parallel where possible. Use `--jq` to trim down:

- **Activity:** `basecamp timeline me --all --json --jq '.data'` — then filter client-side to entries whose `created_at` falls in the target window.
- **Completed todos:** `basecamp assignments completed --json --jq '.data'` — filter to items whose `completed_at` (or `updated_at` fallback) is in window.
- **Still open:** `basecamp reports assigned --json --jq '.data'` — for "carried over" analysis.
- **Local commits:** `git log --author="<git email from context>" --since="<date>T00:00" --until="<date>T23:59" --format="%h|%s|%ai"` in the current repo only. Note: this is the current repo's scope; mention this in the output.
- **Calendar (if gcalcli):** `gcalcli agenda "<date> 00:00" "<date+1> 00:00"` to compare planned blocks vs. what actually shipped.

### 3. Analyze

For each completed todo, check whether any of today's commits reference it:

- Match commit subject against the todo's short title (first 3–4 words, case-insensitive).
- Match against the todo ID (e.g., `(BC 12345)` or `#12345` in the subject).

Detect blockers in the day's activity:

- Comments the user posted containing `waiting on`, `blocked by`, `need <person>`.
- Calendar blocks (if available) with no corresponding commit / comment / completion in the same slot → surface as "slot got eaten".

### 4. Output (Markdown)

```
# Reflection — <date> (<day-of-week>)

## ✅ Shipped today
- **<title>** — <project>
  - Commits: `<sha>` <subject>
  - Todo: <app-url>

## 🛫 In flight
- **<title>** — <project> · last activity <hh:mm>
  - <optional: awaiting review (👀)>

## 🚧 Blockers hit
- <todo title>: waiting on <person / external thing> since <date> — <action to unblock>
- <todo title>: calendar slot <09:00–10:30> had no commit/comment follow-up.

## ⤵ Carried over
- <planned but not completed todo>
  - Why: <inference — blocker? underestimated? interrupted?>

## 💡 Lessons & patterns
- <2–4 short observations — recurring blockers, project concentration, estimation drift>
```

If a section is empty, print `_None._` under it.

### 5. Optional: post as Basecamp message

AskUserQuestion, single, header "Share":

- "Keep private (just print above)"  (default / recommended)
- "Post as Basecamp message to a project"

If post is chosen:

- Build the project list from `basecamp projects list --jq '[.data[] | {value: .id | tostring, label: .name}]'`, then AskUserQuestion — or pl-pick select if many projects. Prefer the project that had the most activity today.
- Post:

  ```bash
  basecamp message "Daily — <date>" "<body-markdown>" --in <chosen-project-id> --no-subscribe
  ```

  The `--no-subscribe` is important — don't ping teammates just because a daily was posted.

### 6. Closing line

Print: `Tomorrow: run /pl-plan-my-day to set up the next block.`

See @~/.claude/skills/basecamp/SKILL.md for flag details.
