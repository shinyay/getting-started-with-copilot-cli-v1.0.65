# 🧪 Slash Command Labs — Hands-On Practice for Every Copilot CLI Command

A companion to the 9-level workshop: **one short, hands-on lab for each of the 66
Copilot CLI slash commands**. Where the
[Slash Commands Reference](../../docs/copilot-cli-manual/05-slash-commands-reference.md)
explains *what* each command does, these labs make you *actually use* each one.

> 📋 Verified against **Copilot CLI v1.0.65** (changelog through 2026-06-24). Run
> `/help` or `/changelog` in your CLI to confirm availability in your installed version.

## How to Use These Labs

1. Open a lab file for the command you want to practice.
2. Launch `copilot` in **`workshop/level-1/sample-app/`** (the default playground) — or wherever a lab tells you to.
3. Follow **Try It** step by step and compare against each **Expected** result.
4. Read **Key Concept**, then tick the **✅ Checkpoint**.

Each lab follows the same shape: **Goal → When to Use It → Try It → Key Concept → ✅ Checkpoint → Related**
(see [`_TEMPLATE.md`](./_TEMPLATE.md)).

> 💡 **Type `/` any time** in the CLI to open the fuzzy command picker — it lists every
> command below with a short description. These labs go deeper than that picker.

> ⚠️ A few commands change your environment: `/login` and `/logout` affect
> authentication, `/update` and `/restart` restart the CLI, and `/allow-all` (`/yolo`)
> loosens permissions. Each lab flags these so you can practice safely.

---

## Agent Environment

| Command | Aliases | Status | What you'll practice |
|---------|---------|--------|----------------------|
| [`/agent`](./agent.md) | — | GA | Select and switch the active custom agent |
| [`/extensions`](./extensions.md) | — | GA | List, enable, disable, and reload extensions |
| [`/init`](./init.md) | — | GA | Generate a starter `copilot-instructions.md` |
| [`/mcp`](./mcp.md) | — | GA | Inspect, add, and manage MCP servers |
| [`/plugin`](./plugin.md) | — | GA | Install and manage plugins and marketplaces |
| [`/skills`](./skills.md) | — | GA | List, add, and toggle skills |

## Permission

| Command | Aliases | Status | What you'll practice |
|---------|---------|--------|----------------------|
| [`/add-dir`](./add-dir.md) | — | GA | Grant access to an extra directory |
| [`/allow-all`](./allow-all.md) | `/yolo` | GA | Toggle allow-all (YOLO) permission mode |
| [`/cwd`](./cwd.md) | `/cd` | GA | Show or change the working directory |
| [`/list-dirs`](./list-dirs.md) | — | GA | List directories the agent can access |
| [`/reset-allowed-tools`](./reset-allowed-tools.md) | — | GA | Clear per-session tool approvals |

## Information

| Command | Aliases | Status | What you'll practice |
|---------|---------|--------|----------------------|
| [`/ask`](./ask.md) | — | GA | Ask a side question without touching history |
| [`/chronicle`](./chronicle.md) | — | GA | Browse history: standup, search, cost-tips |
| [`/env`](./env.md) | — | GA | Show loaded instructions, MCP, skills, hooks |
| [`/research`](./research.md) | — | GA | Run deep multi-source research |

## Session

| Command | Aliases | Status | What you'll practice |
|---------|---------|--------|----------------------|
| [`/clear`](./clear.md) | — | GA | Reset the conversation, keep settings |
| [`/compact`](./compact.md) | — | GA | Compress history (with optional focus) |
| [`/context`](./context.md) | — | GA | Visualize context-window consumption |
| [`/copy`](./copy.md) | — | GA | Copy the last response to the clipboard |
| [`/keep-alive`](./keep-alive.md) | — | GA | Prevent sleep during long runs |
| [`/memory`](./memory.md) | — | GA | Enable, disable, or view persistent memory |
| [`/new`](./new.md) | — | GA | Start a fresh conversation |
| [`/rename`](./rename.md) | — | GA | Rename the current session |
| [`/resume`](./resume.md) | — | GA | Resume a previous session |
| [`/rewind`](./rewind.md) | `/undo` | 🧪 Experimental | Roll back Copilot's changes / conversation |
| [`/session`](./session.md) | — | GA | View session info and subcommands |
| [`/share`](./share.md) | — | GA | Export the session (text or HTML) |
| [`/usage`](./usage.md) | — | GA | Show quota, request, and token usage |

## Code

| Command | Aliases | Status | What you'll practice |
|---------|---------|--------|----------------------|
| [`/diff`](./diff.md) | — | GA | Review changes: search, tree, inline comments |
| [`/fork`](./fork.md) | `/branch` | GA | Fork the current session into a new one |
| [`/ide`](./ide.md) | — | GA | Connect to a running IDE |
| [`/lsp`](./lsp.md) | — | GA | Inspect and reload language-server config |
| [`/pr`](./pr.md) | — | GA | Create, view, and fix pull requests |
| [`/review`](./review.md) | — | GA | Request an AI code review |
| [`/rubber-duck`](./rubber-duck.md) | — | GA | Get an independent cross-model critique |
| [`/security-review`](./security-review.md) | — | GA | Scan changes for security issues |
| [`/terminal-setup`](./terminal-setup.md) | — | GA | Configure terminal keybindings |
| [`/worktree`](./worktree.md) | `/move` | GA | Create a git worktree and switch into it |

## Help & Feedback

| Command | Aliases | Status | What you'll practice |
|---------|---------|--------|----------------------|
| [`/changelog`](./changelog.md) | — | GA | Show what changed in recent releases |
| [`/diagnose`](./diagnose.md) | — | GA | Analyze session logs for troubleshooting |
| [`/experimental`](./experimental.md) | — | GA | Toggle experimental features |
| [`/feedback`](./feedback.md) | — | GA | Send feedback to the Copilot team |
| [`/help`](./help.md) | — | GA | Show commands, shortcuts, instruction paths |
| [`/instructions`](./instructions.md) | — | GA | View and toggle loaded instruction files |
| [`/settings`](./settings.md) | — | GA | Browse and edit all settings in one dialog |
| [`/statusline`](./statusline.md) | `/footer` | GA | Customize the terminal status line |
| [`/streamer-mode`](./streamer-mode.md) | — | GA | Hide sensitive info for screen-sharing |
| [`/theme`](./theme.md) | — | GA | Switch the CLI color theme |
| [`/update`](./update.md) | `/upgrade` | GA | Update the CLI (or fetch a prerelease) |
| [`/version`](./version.md) | — | GA | Show the installed version |

## Models & Subagents

| Command | Aliases | Status | What you'll practice |
|---------|---------|--------|----------------------|
| [`/fleet`](./fleet.md) | — | GA | Enable parallel sub-agent (fleet) execution |
| [`/model`](./model.md) | `/models` | GA | View and switch the active AI model |
| [`/sidekicks`](./sidekicks.md) | — | GA | View running parallel sub-agents |
| [`/subagents`](./subagents.md) | `/agents` | GA | Configure subagent model / effort / tier |
| [`/tasks`](./tasks.md) | — | GA | Manage background tasks and agents |

## Other & Modes

| Command | Aliases | Status | What you'll practice |
|---------|---------|--------|----------------------|
| [`/after`](./after.md) | `/loop` | 🧪 Experimental | Schedule a one-shot delayed prompt |
| [`/app`](./app.md) | — | GA | Open the GitHub app or browser fallback |
| [`/autopilot`](./autopilot.md) | `/goal` | GA | Toggle and focus autopilot mode |
| [`/delegate`](./delegate.md) | — | GA | Delegate work to a sub-agent |
| [`/every`](./every.md) | — | 🧪 Experimental | Schedule a recurring prompt |
| [`/exit`](./exit.md) | — | GA | Exit the CLI |
| [`/login`](./login.md) | — | GA | Authenticate to GitHub |
| [`/logout`](./logout.md) | — | GA | Sign out |
| [`/plan`](./plan.md) | — | GA | Enter Plan mode to design before acting |
| [`/restart`](./restart.md) | — | GA | Hot-restart, preserving the session |
| [`/user`](./user.md) | — | GA | Switch between multiple GitHub accounts |

---

> 📋 **Related:** [Main workshop](../README.md) · [Slash Commands Reference (manual ch.5)](../../docs/copilot-cli-manual/05-slash-commands-reference.md) · [Level 1 Cheat Sheet](../level-1/CHEATSHEET.md)
