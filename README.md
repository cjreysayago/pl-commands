# pl-* commands

Personal Basecamp/git workflow commands for Claude Code. Each `.md` file in this directory is a slash command available as `/pl-<name>`. They wrap the `basecamp` CLI, `git`, `gh`, and `gcalcli` so the day-to-day "pick a todo → work → ship → close" loop happens from inside Claude Code without manual context-switching.

All commands live in `~/.claude/commands/` and are auto-discovered by Claude Code.

## Install

Claude Code looks for user-level slash commands in `~/.claude/commands/`. Drop this repo there and the `/pl-*` commands become available in every session — no registration step.

### Fresh install (recommended)

```bash
git clone git@github.com:cjreysayago/pl-commands.git ~/.claude/commands
```

If `~/.claude/commands` already exists and you don't want to lose it, clone elsewhere and symlink the files in (or merge manually). On Windows with Git Bash the path resolves to `C:\Users\<you>\.claude\commands\`.

Verify:

```bash
ls ~/.claude/commands/pl-*.md        # should list 12 files
claude                               # then type "/pl-" — the commands should autocomplete
```

### Updating

```bash
git -C ~/.claude/commands pull --ff-only
```

### After install — wire up the dependencies

The commands themselves are just Markdown; they only do useful work once the CLIs they shell out to are installed and configured.

1. **Basecamp CLI** (required by every command):
   - Install per `~/.claude/skills/basecamp/SKILL.md`.
   - Authenticate once so `basecamp me` returns your user.
2. **`gh`** — `winget install GitHub.cli` (or your package manager), then `gh auth login`.
3. **`gcalcli`** (optional, for calendar blocking):
   ```bash
   pipx install gcalcli && gcalcli init
   ```
4. **`pl-pick`** (optional, for richer interactive pickers in `/pl-pickup` and `/pl-plan-my-day`):
   ```bash
   cd ~/.claude/lib/pl && npm install
   ```
5. **Per-repo Basecamp project link** — in any repo where you'll use the code-ish commands, add:
   ```json
   // .basecamp/config.json
   { "project_id": "1234567" }
   ```
   Without this the commands have to ask which project each branch belongs to every time.

### Uninstalling

```bash
rm -rf ~/.claude/commands        # or just the pl-*.md files if you have other commands there
```

## Dependencies

- **`basecamp`** CLI — see `~/.claude/skills/basecamp/SKILL.md`. Required by every command.
- **`git`** + **`gh`** — for `/pl-work-on`, `/pl-link-commit`, `/pl-ready-for-review`, `/pl-done`.
- **`gcalcli`** — optional; enables calendar blocking in `/pl-block-time` and `/pl-plan-my-day`. Install with `pipx install gcalcli && gcalcli init`.
- **`pl-pick`** — optional Node helper at `~/.claude/lib/pl/pl-pick.mjs` for richer pickers in `/pl-pickup` and `/pl-plan-my-day`. Install with `cd ~/.claude/lib/pl && npm install`.
- **`.basecamp/config.json`** — per-repo `{ "project_id": "..." }` so the code-ish commands don't have to ask which project a branch belongs to.

## Commands

| Command | What it does |
| --- | --- |
| `/pl-my-work` | Read-only dashboard of my Basecamp assignments (overdue, up next, awaiting review). |
| `/pl-prioritize [scope]` | Analytical ranking of the whole backlog — blockers, staleness, context cost. Advisory only. |
| `/pl-plan-my-day [focus]` | Propose ≤6 todos for today, confirm, optionally block time on Google Calendar. |
| `/pl-pickup` | Interactive "what next?" — pick one actionable todo and hand off to `/pl-work-on`. |
| `/pl-work-on <id>` | Start a todo: create a git branch (if code) and comment "Started" on Basecamp. |
| `/pl-block-time <id>` | Block one calendar slot for a specific todo; posts a "Scheduled …" comment back. |
| `/pl-link-commit [id]` | Post the current HEAD commit (sha + subject + GitHub URL) to a todo. |
| `/pl-ready-for-review [id]` | Code todo ready: prefix title with 👀, post PR URL + commit range. |
| `/pl-ready [id]` | Non-code todo ready: prefix title with 👀, post an informal-review note. |
| `/pl-done [id]` | Complete a todo: strip 👀, warn if the branch isn't merged. |
| `/pl-reflect [date]` | End-of-day reflection: shipped / in-flight / blockers / carried over / lessons. |
| `/pl-plan-milestone [hint]` | Propose a next milestone, then create the lineup marker + todolists + todos. |

## Workflow map

```
                 /pl-plan-milestone        (weekly/monthly — seed the backlog)
                        │
                        ▼
  /pl-my-work ──▶ /pl-prioritize ──▶ /pl-plan-my-day
                                          │
                                          ▼
                                    /pl-pickup ──▶ /pl-work-on ──▶ (code) ──▶ /pl-link-commit
                                                        │                           │
                                                        ▼                           ▼
                                                  /pl-block-time        /pl-ready-for-review (or /pl-ready)
                                                                                    │
                                                                                    ▼
                                                                                /pl-done
                                          ┌───────────────────────────────────────┘
                                          ▼
                                    /pl-reflect             (EOD)
```

## Day in the life

### A normal morning (code day)

```
09:00  /pl-my-work
       → scan overdue + what's awaiting review (👀) vs. what's mine to push on.

09:05  /pl-plan-my-day "ship payments webhook"
       → Claude proposes 5 todos biased toward the focus hint. Confirm 4.
       → Block time: 09:30–11:00, 11:15–12:30, 14:00–15:30, 16:00–17:00.
       → gcalcli events get created; each todo gets a "Scheduled …" comment.

09:30  /pl-pickup
       → pick the first todo for the 09:30 slot.
       → Claude prints: "Picked FastSpring webhook verification (12345). Run /pl-work-on 12345 next."

09:31  /pl-work-on 12345
       → Working tree is clean → creates feat/12345-fastspring-webhook-verification
         from origin/main, posts "Started on branch …" on Basecamp.

10:45  git commit -m "feat: verify FastSpring webhook signatures (BC 12345)"
       /pl-link-commit
       → Infers todo 12345 from the branch name, posts the sha + GitHub URL.

11:00  gh pr create ...
       /pl-ready-for-review
       → Title becomes "👀 FastSpring webhook verification".
       → Comment posted: PR URL + commit range.

… reviewer approves, PR merges …

15:00  /pl-done
       → Strips the 👀 prefix, checks that origin/main contains HEAD (✓), marks complete.
       → Suggests: git switch main && git branch -d feat/12345-…

17:30  /pl-reflect
       → Markdown summary of what shipped, what's in flight, what slipped.
```

### A non-code day (support / docs / meetings)

```
09:00  /pl-my-work
09:05  /pl-plan-my-day "answer customer threads, update onboarding doc"

09:15  /pl-pickup
       → picks "Reply to Acme about SSO rollout"
09:16  /pl-work-on 17788 --no-branch
       → no branch needed, just posts "Started — Working on this now." on Basecamp.

10:00  (draft reply, share internally for a sanity check)
       /pl-ready 17788 --note "Draft in the shared doc — feedback by EOD please."
       → Title prefixed with 👀, informal-review comment posted.

… feedback comes in, edits applied, reply sent …

11:30  /pl-done 17788 --note "Sent. Acme confirmed receipt."

13:00  /pl-block-time 18002 --when "14:00" --duration 90 --calendar "primary"
       → Dedicates an afternoon block to the onboarding-doc rewrite.

17:30  /pl-reflect
```

### Weekly planning (milestone kickoff)

```
Monday, start of a new chunk of work:

10:00  /pl-prioritize this-sprint
       → Analytical ranking across every assigned todo. Surfaces stale items
         and external blockers ("waiting on Alice's schema decision from …").

10:30  /pl-plan-milestone "payments MVP"
       → Reads CLAUDE.md + linked docs (vision, open-questions).
       → Proposes 3 candidate milestones with scope + target date.
       → You pick one; Claude generates 3 todolists × 5 todos with staggered due dates.
       → Dry-run preview printed. Confirm → creates the lineup marker + todolists + todos in Basecamp.

10:50  /pl-plan-my-day
       → Now the new todos show up in the "due soon" buckets.
```

### Recovering mid-week

```
Wednesday, behind schedule:

08:45  /pl-my-work
       → three overdue items, two awaiting review.

08:50  /pl-prioritize this-week
       → ranks by overdue + blocker pressure + staleness; flags two parking-lot
         candidates Claude thinks should be trashed or rescoped.

09:00  /pl-plan-my-day "catch up on overdue"
       → aggressively focuses the block on the overdue set.
```

## Conventions

- **`👀 ` title prefix** marks a todo that's awaiting review (PR review, internal feedback, whatever). `/pl-ready` and `/pl-ready-for-review` add it; `/pl-done` strips it. `/pl-my-work` and `/pl-pickup` filter on it so you don't try to re-pick up work that's not in your court.
- **Branch names** follow `<type>/<todo-id>-<slug>` (e.g. `feat/12345-fastspring-webhook-verification`). The numeric `<todo-id>` is what lets `/pl-link-commit`, `/pl-ready-for-review`, and `/pl-done` infer the todo from the current branch.
- **Read-only vs. mutating:** `/pl-my-work`, `/pl-prioritize`, and `/pl-reflect` never write. Every other command mutates Basecamp (comments, title changes, completions) and sometimes git / Google Calendar.
- **Dates are absolute.** All commands normalize "tomorrow" / "last Friday" to `YYYY-MM-DD` before posting anywhere.
