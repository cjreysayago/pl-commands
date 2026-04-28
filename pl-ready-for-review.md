---
description: Mark a code todo ready for review — prefix title with 👀, post PR URL + commit range.
argument-hint: [todo-id-or-url] [--pr <url>]
allowed-tools: [Bash, Read, AskUserQuestion]
---

## Context

- Arguments: $ARGUMENTS
- Current branch: !`git branch --show-current 2>/dev/null || echo "(not a git repo)"`
- gh PR for this branch: !`gh pr view --json url,headRefName,baseRefName,commits 2>/dev/null || echo "(none or gh not available)"`
- Per-repo basecamp config: !`cat .basecamp/config.json 2>/dev/null || echo "(none)"`

## Task

Signal that a code todo is ready for review: idempotently prefix its title with `👀 ` and post a comment containing the PR URL + commit range.

### 1. Resolve the todo

- If first positional argument looks like a URL → `basecamp url parse "<url>" --json`.
- If it's a numeric ID → use it + project from `.basecamp/config.json` or AskUserQuestion from `basecamp projects list`.
- If omitted → infer from current branch name (`<type>/<todo-id>-<slug>`). If the shape doesn't match, abort and ask the user for an explicit ID.

Fetch full todo: `basecamp todos show <id> --in <project> --json`.

### 2. Resolve the PR

- If `--pr <url>` was passed → use that. Extract the host/owner/repo/number.
- Else → use the `gh pr view --json url,headRefName,baseRefName,commits` output in Context.
  - If it's `(none or gh not available)`, **stop and tell the user to open a PR first** (`gh pr create`). Do **not** guess or create one.
  - `commits` is an array; take `commits[0].oid` (short via slice) and `commits[-1].oid` for the range. The full JSON gives the oid; use the first 7 chars for display.

### 3. Update the title (idempotent)

- Read current title from the show response.
- If it **already starts with** `👀 ` → skip the update, note "title already marked".
- Else → `basecamp todos update <todo-id> --title "👀 <old title>" --in <project>`.

### 4. Post the review comment

Body (Markdown):

```
Ready for review — <pr-url>

Commits: `<base-sha>..<head-sha>` (<N> commits)
```

Use:

```bash
basecamp comment <todo-id> "<body>" --in <project>
```

### 5. Output

Print:

- The todo title (with 👀) + app URL.
- The PR URL.
- The commit range and count.
- A one-line reminder: `When merged, run /pl-done <id> to close the todo.`

See @~/.claude/skills/basecamp/SKILL.md for flag details.
