---
description: Read project context, propose the next milestone, then create it in Basecamp (lineup marker + todolists + todos).
argument-hint: [hint — free text, e.g. "payments MVP" or "post-launch hardening"]
allowed-tools: [Read, Glob, Grep, Bash, AskUserQuestion]
---

## Context

- Arguments: $ARGUMENTS
- Today: !`date +%Y-%m-%d`
- Current user: !`basecamp me --jq '.data | {id, name}'`
- Root CLAUDE.md: @CLAUDE.md
- Repo root: !`pwd`
- Per-repo basecamp config: !`cat .basecamp/config.json 2>/dev/null || echo "(none)"`
- Existing lineup markers (account-wide, for ordering): !`basecamp lineup list --json --jq '.data'`
- Existing todolists in project: !`basecamp todolists list --in "$(cat .basecamp/config.json 2>/dev/null | grep -o '\"project_id\": *\"[^\"]*\"' | cut -d'\"' -f4)" --json --jq '.data' 2>/dev/null || echo "(project not resolved — will prompt)"`

## Task

Guide the user to plan the **next milestone** for the current project and persist it to Basecamp as a lineup marker + a set of todolists + todos. **Dry-run by default: nothing is created until the user explicitly confirms.**

### 1. Load project context

- You already have `CLAUDE.md` in context above. Read it.
- Extract the **explicit doc references** it names (e.g., `01-ROOT/vision.md`, `01-ROOT/tech-stack.md`, `01-ROOT/design.md`, `01-ROOT/open-questions.md`, or whatever this repo's CLAUDE.md points at). Don't preload everything — only follow explicit links. If CLAUDE.md has a "task → required reading" table, prefer its suggestions for milestone-scoped work.
- If the repo has an `open-questions.md` or similar, read it in full — unresolved decisions are high-signal input for milestone scoping.
- If CLAUDE.md is missing or trivially short, fall back to globbing top-level `*.md` files and reading the 3 most obviously relevant (by filename keyword match against the user's hint or "vision" / "roadmap" / "milestones"). Tell the user you did this, so they know context was thin.

### 2. Resolve the Basecamp project

- If `.basecamp/config.json` has `project_id` → use it.
- Else → AskUserQuestion with up to 4 projects from `basecamp projects list --jq '[.data[] | {value: .id | tostring, label: .name}]'`. If there are > 4, prefer ones whose name matches the repo folder name.
- Abort with a friendly error if no project is resolvable.

Also resolve the `todoset_id` for the project: `basecamp todosets list --in <project> --json --jq '.data[0].id'` (most projects have exactly one; use the first).

### 3. Propose 2–3 candidate milestones

Based on the context + `$ARGUMENTS` hint + existing lineup markers + currently-open todolists, propose 2–3 plausible next milestones. For each candidate:

- **Name** (short, noun-phrase, e.g. "Payments MVP", "Jobs Lake ingest hardening", "Onboarding v2").
- **1-line elevator** of what shipping it means.
- **Rough scope** — 3–6 bullet deliverables.
- **Proposed date** — absolute (`YYYY-MM-DD`). Pick a realistic target:
  - If the scope is small (≤ 6 todos) → +2 weeks.
  - Medium (7–15 todos) → +4 weeks.
  - Large (16+ todos) → +6 weeks.
  - Respect existing lineup markers — avoid clustering a new milestone within 3 days of another.
- **Why now** — 1-line rationale grounded in the doc context (e.g., "open-questions.md lists Fraud/Pending Action as unresolved; this milestone closes them").

Present the candidates in a Markdown block, numbered.

### 4. Let the user choose / refine

AskUserQuestion, single-select, header "Milestone", options = candidate names + "Other (describe in your next message)". If the user picks Other, prompt once for a replacement name + scope hint, then continue.

### 5. Generate the full breakdown

For the chosen milestone, generate:

- **Milestone name** + **target date** (locked in).
- **Todolists** — 2–5 groupings that together cover the scope. Each todolist has:
  - A short `name` (e.g., "API: payments endpoints").
  - A one-line `description`.
- **Todos** — 3–8 per todolist. Each todo has:
  - `title` (imperative, Conventional-Commits-friendly: "Add X", "Fix Y", "Document Z").
  - `description` (2–4 lines: goal, notable constraints, acceptance hint).
  - `due` — stagger across the window between today and the milestone date. Earlier todolists finish earlier. Use working-day spacing (skip weekends when possible).

Do **not** assign any todos — the chosen default is "unassigned" so the list stays neutral until someone picks up work with `/pl-work-on`.

### 6. Dry-run preview

Print the full plan as Markdown, e.g.:

```
# Milestone: Payments MVP — 2026-05-26

## Todolists

### 1. API: payments endpoints
> Contract layer for FastSpring integration.

- [ ] Add /subscriptions endpoint (by 2026-05-05) — scaffolds handler + OpenAPI entry…
- [ ] …

### 2. FastSpring webhook verification
> …
```

Include, at the top, a count: `This will create 1 lineup marker + <N> todolists + <M> todos in project "<name>".`

### 7. Confirm before writing anything

AskUserQuestion, single-select, header "Commit?", options:

- "Yes, create everything" (recommended).
- "No, just print the plan" — stop, do nothing.

If the user picks No, print `Plan not persisted. Re-run this command to try again.` and stop.

### 8. Persist in Basecamp

On confirmation, execute in order. **Gather IDs as you go** — a failure at any step should stop the sequence and print what was (and wasn't) created so the user can clean up or retry.

1. **Lineup marker:**
   ```bash
   basecamp lineup create "<milestone name>" "<YYYY-MM-DD>" --json
   ```
   Capture the marker ID.

2. **Todolists (in order):**
   ```bash
   basecamp todolists create "<name>" --description "<description>" --in <project> --todoset <todoset-id> --json
   ```
   Capture each todolist's ID.

3. **Todos (per todolist):**
   ```bash
   basecamp todo "<title>" --description "<description>" --list <todolist-id> --due "<YYYY-MM-DD>" --in <project> --json
   ```

Run todos sequentially per todolist (keeps the order sane in Basecamp). You may run different todolists' todos in parallel via multiple Bash calls if you're confident in the IDs.

### 9. Final output

Print a summary:

- Lineup marker URL (or ID + name + date if the API response lacks a URL).
- Each todolist: name + Basecamp URL.
- Total todo count.
- `Next: /pl-plan-my-day` to start blocking time on these today, or `/pl-pickup` to start one immediately.

If any step failed, print a `### Errors` section listing what failed, with the IDs of what was successfully created above it so cleanup is targeted.

See @~/.claude/skills/basecamp/SKILL.md for flag details.
