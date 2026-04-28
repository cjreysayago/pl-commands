---
description: Post the current HEAD commit (sha + subject + GitHub URL) as a comment on a Basecamp todo.
argument-hint: [todo-id-or-url]
allowed-tools: [Bash, Read]
---

## Context

- Arguments: $ARGUMENTS
- Current branch: !`git branch --show-current 2>/dev/null || echo "(not a git repo)"`
- HEAD sha (short): !`git rev-parse --short HEAD 2>/dev/null || echo "(no commit)"`
- HEAD subject: !`git log -1 --format=%s 2>/dev/null || echo "(no commit)"`
- Origin URL: !`git config --get remote.origin.url 2>/dev/null || echo "(no origin)"`
- Per-repo basecamp config: !`cat .basecamp/config.json 2>/dev/null || echo "(none)"`

## Task

Attach the current HEAD commit to a Basecamp todo as a comment.

### 1. Resolve the todo

- If `$ARGUMENTS` is provided:
  - If it looks like a URL → `basecamp url parse "<url>" --json`.
  - Else treat it as a todo ID (project resolved from `.basecamp/config.json` or prompted via AskUserQuestion from `basecamp projects list`).
- Else (no argument) → infer from the current branch name. Expected shape: `<type>/<todo-id>-<slug>`. Extract the numeric `<todo-id>` segment. If the branch name doesn't match, stop and tell the user to pass an explicit todo ID.

### 2. Build the GitHub URL (if possible)

- Parse origin URL:
  - `git@github.com:<owner>/<repo>.git` → `https://github.com/<owner>/<repo>/commit/<sha>`.
  - `https://github.com/<owner>/<repo>.git` → same.
  - Anything else → skip the URL and note `(not a GitHub remote — commit URL omitted)`.

### 3. Post the comment

Comment body (Markdown):

```
Commit `<short-sha>`: <subject>

<github-url-if-any>
```

Use:

```bash
basecamp comment <todo-id> "<body>" --in <project>
```

### 4. Output

Print:

- Short sha + subject.
- Todo title + app URL.
- If a GitHub URL was built, print it too.

See @~/.claude/skills/basecamp/SKILL.md for flag details.
