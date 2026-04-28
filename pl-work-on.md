---
description: Start work on a Basecamp todo — create branch (if code) and comment "Started".
argument-hint: <todo-id-or-url> [--no-branch] [--branch-name <name>] [--note "<text>"]
allowed-tools: [Bash, Read, AskUserQuestion]
---

## Context

- Arguments: $ARGUMENTS
- Current user: !`basecamp me --jq '.data | {id, name}'`
- Current branch: !`git branch --show-current 2>/dev/null || echo "(not a git repo)"`
- Working tree clean: !`git diff --quiet && git diff --cached --quiet && echo yes || echo "no — uncommitted changes"`
- Repo default branch (origin): !`git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null || echo "(unknown — will fall back to main)"`
- Per-repo basecamp config: !`cat .basecamp/config.json 2>/dev/null || echo "(none)"`

## Task

Begin work on a Basecamp todo. Two paths: **code** (create a git branch) or **non-code** (just signal "started" in Basecamp).

### 1. Resolve the todo

Parse `$ARGUMENTS`:

- First positional arg = todo ID or URL.
- Flags: `--no-branch` (skip git), `--branch-name <name>` (use as-is), `--note "<text>"` (optional note to include in the "Started" comment).

Resolve:

- If the positional looks like a URL → `basecamp url parse "<url>" --json` to extract `recording_id` and `project_id`.
- Else → read project from `.basecamp/config.json` (if present) or use `--in` from the user's config. If no project is resolvable, use AskUserQuestion to list the user's projects via `basecamp projects list --jq '[.data[] | {value: .id | tostring, label: .name}]'` and ask which one owns the todo.
- Fetch details: `basecamp todos show <id> --in <project> --json`.

Abort with a clear message if the ID doesn't resolve to a todo.

### 2. Branch decision

Skip this entire section if `--no-branch` was passed.

Classify the todo:

- **Code-ish** if the title contains any of: `feat`, `fix`, `bug`, `implement`, `refactor`, `chore`, `ship`, `build`, `add `, `wire `, `migrate`, or references a filename (`.ts`, `.tsx`, `.cs`, `.py`, `.md`, `.sql`).
- **Non-code-ish** if the title contains any of: `review`, `reply`, `document`, `meeting`, `respond`, `support`, `follow up`, `followup`, `onboarding`, `reach out`, `answer`, `email`.
- If `--branch-name` is set → skip classification, use the provided name.

Unless `--branch-name` was set, ask the user via **AskUserQuestion** with two options — preselecting the classified default and including the classified reason in the option description:

- "Create branch (code work)"
- "No branch (personal / docs / support)"

### 3. Branch creation (if chosen)

- Abort if the working tree isn't clean (see context). Print which files are dirty and stop — do not commit or stash.
- Determine branch type: `feat` (default), `fix` (title has bug/fix), `docs` (title has doc/readme), `chore` (title has chore/bump/infra), `refactor` (title has refactor/cleanup).
- Slugify the title: lowercase, replace non-alphanum with `-`, collapse repeats, trim to 40 chars, trim trailing `-`.
- Name: `${type}/${todo-id}-${slug}` (unless `--branch-name` was provided).
- Base branch: use the `origin/HEAD` detected in context (strip the `origin/` prefix). If unknown, use `main`.
- Create: `git fetch origin && git switch -c "<name>" "origin/<base>"`.
- Post Basecamp comment: ``Started on branch `<name>`.`` (append `--note` text on a new line if provided).
  ```bash
  basecamp comment <todo-id> "Started on branch \`<name>\`.<newline-if-note><note>" --in <project>
  ```

### 4. No-branch path

- Post comment: `Started — <note>` (default note: `Working on this now.`).

### 5. Output

Print a short confirmation:

- The todo title + URL (`app_url` from the show response).
- The branch name (or "no branch") and the commit being branched from (if applicable).
- A one-line hint: `Next: /pl-ready-for-review <id>` (code path) or `Next: /pl-ready <id> --note "<what you did>"` (non-code path).

See @~/.claude/skills/basecamp/SKILL.md for flag details.
