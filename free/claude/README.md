# 7 Claude Code commands most people never type

From The Deploy Lab reel "7 Claude Code commands". Free. Type them at the Claude Code prompt. Descriptions follow the official commands reference (checked 3 Dec 2026, Claude Code 2.1.302).

| # | Command | What it does | When to use it |
|---|---|---|---|
| 1 | `/init` | Initializes the project with a `CLAUDE.md` guide | First session in a repo, so every later session starts knowing your code |
| 2 | `/context` | Shows current context usage as a colored grid (`/context all` expands it) | When answers get worse in a long session: see what is filling the window |
| 3 | `/compact` | Frees up context by summarizing the conversation so far (you can add focus instructions) | Before the context fills up, keeping what matters |
| 4 | `/btw` | Asks a side question about the session without adding it to the conversation | Quick "what does this flag mean?" without derailing the task |
| 5 | `/rewind` | Rewinds the conversation and/or code to an earlier point | After a wrong turn, instead of undoing edits by hand |
| 6 | `/diff` | Reviews the changes in your working tree, including Claude's edits | Before you commit |
| 7 | `/recap` | Generates a one-line summary of the current session | Stand-ups, commit messages, handing off |

## Bonus

- `/clear` starts a new conversation with empty context (aliases `/reset`, `/new`).
- `claude -c` continues your most recent conversation from the terminal.

## Learn more (official docs)

- Commands reference: https://code.claude.com/docs/en/commands

Follow @thedeployailab on Instagram and The Deploy Lab on YouTube for one DevOps idea a day.
