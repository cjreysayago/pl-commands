---
description: Mark a non-code todo ready for informal review — prefix title with 👀, post a note.
argument-hint: [todo-id-or-url] [--note "<text>"]
allowed-tools: [Bash, Read, AskUserQuestion]
---

## Context

- Arguments: $ARGUMENTS
- Current branch: !`git branch --show-current 2>/dev/null || echo "(not a git repo)"`
- Per-repo basecamp config: !`cat .basecamp/config.json 2>/dev/null || echo "(none)"`

## Task

Mark a non-code todo as ready for informal review. No PR is involved; this is for docs, support responses, internal writeups, or anything reviewed out-of-band.

### 1. Resolve the todo

- First positional arg is a URL or numeric ID, or omitted.
  - URL → `basecamp url parse "<url>" --json`.
  - ID → project from `.basecamp/config.json` or AskUserQuestion from `basecamp projects list`.
  - Omitted → infer from current branch name if it matches `<type>/<todo-id>-<slug>`. Otherwise stop and ask.
- Fetch: `basecamp todos show <id> --in <project> --json`.

### 2. Extract `--note`

Parse `$ARGUMENTS` for `--note "<text>"`. Default: `Awaiting review.`

### 3. Update the title (idempotent)

- If title already starts with `👀 ` → skip.
- Else → `basecamp todos update <id> --title "👀 <old title>" --in <project>`.

### 4. Post the comment

Body:

```
Ready for review — <note>
```

```bash
basecamp comment <id> "<body>" --in <project>
```

### 5. Output

- Todo title (with 👀) + app URL.
- The note that was posted.
- Reminder: `When done, run /pl-done <id>.`

See @~/.claude/skills/basecamp/SKILL.md for flag details.
