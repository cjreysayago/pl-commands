---
description: Complete a Basecamp todo — strip 👀 prefix if present, warn on unmerged branch.
argument-hint: [todo-id-or-url] [--note "<final note>"]
allowed-tools: [Bash, Read, AskUserQuestion]
---

## Context

- Arguments: $ARGUMENTS
- Current branch: !`git branch --show-current 2>/dev/null || echo "(not a git repo)"`
- Branches containing HEAD (merge check): !`git branch -r --contains HEAD 2>/dev/null | head -5 || echo "(n/a)"`
- Per-repo basecamp config: !`cat .basecamp/config.json 2>/dev/null || echo "(none)"`

## Task

Close out a todo: strip the `👀 ` review prefix (if present) so the record reads cleanly, then mark it complete.

### 1. Resolve the todo

Same inference rules as `/pl-ready`:

- URL → `basecamp url parse`.
- Numeric ID → project from `.basecamp/config.json` or AskUserQuestion.
- Omitted → infer from current branch name. Stop and ask if it doesn't match.

Fetch: `basecamp todos show <id> --in <project> --json`.

### 2. Strip the 👀 prefix (if present)

If the title starts with `👀 ` (U+1F440 + space), update it back to the clean form:

```bash
basecamp todos update <id> --title "<title-without-prefix>" --in <project>
```

If it doesn't start with `👀 `, skip this step.

### 3. Optional final note

If `$ARGUMENTS` contains `--note "<text>"`, post it as a comment before completing:

```bash
basecamp comment <id> "<note>" --in <project>
```

### 4. Merge-warning check (advisory)

If the current branch name matches the todo (same `<todo-id>` segment):

- Check whether `origin/<default-branch>` contains HEAD using the context above.
- If **not** contained → print a warning line: `⚠ Current branch <name> doesn't look merged into origin/<default>. Completing the todo anyway.`
- Do **not** block — this is a warning, not an error.

### 5. Complete the todo

```bash
basecamp done <id>
```

### 6. Output

- `✓ Completed: <title>` (without the 👀 prefix).
- Todo app URL.
- If a warning was emitted, reprint it at the bottom so it's visible.
- Suggest: `Branch cleanup (if merged): git switch <default> && git branch -d <branch>.`

See @~/.claude/skills/basecamp/SKILL.md for flag details.
