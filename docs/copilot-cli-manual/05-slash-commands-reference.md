# Chapter 5: Complete Slash Commands Reference

Slash commands control Copilot CLI behavior during an interactive session. Type
`/` at the prompt to enter command mode — a fuzzy-searchable picker appears.
You can also type the full command directly.

> 📋 This reference reflects features through **v1.0.65** (verified through
> changelog v1.0.65, 2026-06-24). Run `/help` or `/changelog` to verify
> availability in your installed version.

## Quick Reference: All Commands

| Command | Aliases | Category | Since |
|---------|---------|----------|-------|
| `/add-dir` | — | Permission | — |
| `/after` | `/loop` | Other | v1.0.49 experimental |
| `/agent` | — | Agent Environment | — |
| `/app` | — | Other | v1.0.62 |
| `/allow-all` | `/yolo` | Permission | v0.0.399 |
| `/ask` | — | Information | v1.0.27 |
| `/autopilot` | `/goal` | Other | v1.0.45 / v1.0.55 |
| `/changelog` | — | Help & Feedback | v0.0.406 |
| `/chronicle` | — | Information | v0.0.419 |
| `/clear` | — | Session | — |
| `/compact` | — | Session | v0.0.374 |
| `/context` | — | Session | v0.0.372 |
| `/copy` | — | Session | v0.0.422 |
| `/cwd` | `/cd` | Permission | — |
| `/delegate` | — | Other | v0.0.353 |
| `/diagnose` | — | Help & Feedback | v1.0.64 |
| `/diff` | — | Code | v0.0.389 |
| `/env` | — | Information | v1.0.25 |
| `/every` | — | Other | v1.0.49 experimental |
| `/exit` | — | Other | — |
| `/extensions` | — | Agent Environment | v1.0.5 |
| `/experimental` | — | Help & Feedback | v0.0.396 |
| `/feedback` | — | Help & Feedback | — |
| `/fleet` | — | Models & Subagents | v0.0.411 |
| `/fork` | `/branch` | Code | v1.0.45 / v1.0.64 |
| `/help` | — | Help & Feedback | — |
| `/ide` | — | Code | v0.0.409 |
| `/init` | — | Agent Environment | v0.0.396 |
| `/instructions` | — | Help & Feedback | v0.0.407 |
| `/keep-alive` | — | Session | v1.0.36 |
| `/list-dirs` | — | Permission | — |
| `/login` | — | Other | — |
| `/logout` | — | Other | — |
| `/memory` | — | Session | v1.0.49 |
| `/lsp` | — | Code | — |
| `/mcp` | — | Agent Environment | — |
| `/model` | `/models` | Models & Subagents | v0.0.329 |
| `/new` | — | Session | v1.0.13 |
| `/plan` | — | Other | — |
| `/plugin` | — | Agent Environment | v0.0.392 |
| `/pr` | — | Code | v1.0.5 |
| `/rename` | — | Session | v0.0.392 |
| `/research` | — | Information | v0.0.417 |
| `/rubber-duck` | — | Code | v1.0.49 |
| `/reset-allowed-tools` | — | Permission | — |
| `/restart` | — | Other | v1.0.3 |
| `/resume` | — | Session | v0.0.386 |
| `/review` | — | Code | v0.0.388 |
| `/security-review` | — | Code | v1.0.51 |
| `/rewind` | `/undo` | Session | v1.0.13 |
| `/session` | — | Session | — |
| `/settings` | — | Help & Feedback | v1.0.61 |
| `/share` | — | Session | v0.0.359 |
| `/sidekicks` | — | Models & Subagents | rolled out |
| `/subagents` | `/agents` | Models & Subagents | v1.0.62 |
| `/skills` | — | Agent Environment | — |
| `/statusline` | `/footer` | Help & Feedback | v1.0.30 |
| `/streamer-mode` | — | Help & Feedback | v0.0.408 |
| `/tasks` | — | Models & Subagents | v0.0.404 |
| `/terminal-setup` | — | Code | — |
| `/theme` | — | Help & Feedback | v0.0.400 |
| `/update` | `/upgrade` | Help & Feedback | v0.0.412 |
| `/usage` | — | Session | v0.0.333 |
| `/user` | — | Other | — |
| `/version` | — | Help & Feedback | v1.0.5 |
| `/worktree` | `/move` | Code | v1.0.61 |

> 💡 `/quit` was added as an alias for `/exit` in v1.0.13 but was removed
> in a later release. `/exit` is the only current command (typing bare
> `exit` without `/` also works since v1.0.2).

---

## Agent Environment Commands

### `/init`

**Initialize Copilot instructions for a repository.** *(since v0.0.396)*

| Syntax | Description |
|--------|-------------|
| `/init` | Scan repo and generate `.github/copilot-instructions.md` |
| `/init suppress` | Suppress per-repo init suggestions *(since v0.0.410)* |

```
> /init
```

> Expected: Copilot detects your tech stack and generates a structured
> instructions file with project conventions.

> 📋 See [Chapter 7](./07-custom-instructions-and-repository-configuration.md) for writing effective instruction files.

---

### `/agent`

**Browse and select available agents.** Opens a fuzzy-search picker listing all
registered agents — specialized configurations combining instructions, tools,
and model settings.

> 📋 See [Chapter 8](./08-agents.md) for creating custom agents.

---

### `/skills`

**Manage skills: add, remove, view.**

| Subcommand | Description |
|------------|-------------|
| `/skills` | List active skills |
| `/skills add [path]` | Add skill from directory containing `SKILL.md` |
| `/skills remove [name]` | Remove a skill |

**Skill discovery locations:**

| Scope | Location | Notes |
|-------|----------|-------|
| Project | `.github/skills/` | Repo-scoped skills |
| User (Copilot) | `~/.copilot/skills/` | Personal skills |
| User (cross-tool) | `~/.agents/skills/` | Shared with VS Code GHCP4A extension *(since v1.0.17)* |
| Built-in | Bundled with the CLI | Ship with Copilot CLI itself *(since v1.0.17)* |

> 💡 Since **v0.0.407**, skill changes take effect immediately.
> Disabled skills no longer appear in the slash-command list *(since v1.0.36)*.

> 📋 See [Chapter 10](./10-skills-and-plugins.md) for creating `SKILL.md` files.

---

### `/mcp`

**Manage MCP server configuration.** MCP servers give Copilot CLI access to
external tools — databases, APIs, and custom services.

| Subcommand | Description | Since |
|------------|-------------|-------|
| `/mcp add` | Register a new MCP server (guided picker against the registry since v1.0.25) | — |
| `/mcp show` | List servers grouped by User/Workspace/Plugins/Built-in | v0.0.415 |
| `/mcp show <name>` | Show details and tools for a server | v0.0.415 |
| `/mcp enable <name>` | Enable a disabled server | — |
| `/mcp disable <name>` | Disable without removing | — |
| `/mcp reload` | Reload all configurations | — |
| `/mcp auth <name>` | Run (or re-run) the OAuth flow for an OAuth-protected MCP server | v1.0.15 |
| `/mcp registry search <query>` | Search the MCP registry from the CLI | v1.0.49 experimental |
| `/mcp registry install <server>` | Install a registry MCP server into configuration | v1.0.64 |

> ⚠️ Disabling preserves configuration — re-enable with `/mcp enable`.

> 💡 `/mcp auth` triggers the OAuth device-code flow (RFC 8628), which works
> in headless and CI contexts as well as interactive terminals. The registry
> flow began as experimental search in v1.0.49 and gained install support in
> v1.0.64.

> 📋 See [Chapter 9](./09-mcp-servers.md) for `.mcp.json` configuration.

---

### `/plugin`

**Manage plugins and marketplaces.** *(since v0.0.392)*

| Subcommand | Description |
|------------|-------------|
| `/plugin install <source>` | Install from GitHub repo, URL, local path, or SSH |
| `/plugin update [name]` | Update one or all plugins |
| `/plugin list` | List installed plugins |
| `/plugin uninstall <name>` | Remove a plugin |
| `/plugin marketplace add` | Register a plugin marketplace |

Supported sources: GitHub repos (`owner/repo`), HTTPS URLs, local paths, SSH URLs.

> 📋 See [Chapter 10](./10-skills-and-plugins.md) for authoring and distributing plugins.

---

## Models & Subagents Commands

### `/model`

**Select the AI model.** *(since v0.0.329, alias `/models` since v0.0.389)*

| Syntax | Description |
|--------|-------------|
| `/model` | Open fuzzy-search picker (two-column layout with multipliers) |
| `/model <name>` | Set model directly: `/model claude-sonnet-4` |

Multipliers shown in the picker indicate PRU consumption rate (1×, 2×, 0.5×).
Model selection persists for the session only — use `--model` on startup for defaults. The default model remains Claude Sonnet 4.5 in this manual revision; Claude Opus 4.8 was added in v1.0.55, general-purpose subagents can use GPT-5.4/5.5 (v1.0.52), and family aliases such as `opus`, `sonnet`, `haiku`, `gpt`, and `gemini` are available since v1.0.64. Run `/model` for your live list.

> 📋 See [Chapter 13](./13-model-selection.md) for model comparison strategies.

---

### `/fleet`

**Enable fleet mode for parallel subagent execution.** *(since v0.0.411)*

Dispatches multiple subagents that work in parallel on different parts of a
task. An orchestrator validates subagent work and can dispatch more as needed
*(both since v0.0.412)*.

```
> /fleet
```

> ⚠️ Fleet mode increases resource consumption — each subagent uses its own
> context window and consumes PRUs independently. Monitor with `/usage`.

---

### `/tasks`

**View background tasks, subagents, and shell sessions.** *(since v0.0.404)*

Displays a dashboard of running and recently completed work with consistent
icons *(since v0.0.410)*:

| Icon | Status |
|------|--------|
| 🔄 | Running |
| ✅ | Completed |
| ❌ | Failed |
| ⏸️ | Paused |

Shows Recent Activity for background agents *(since v0.0.407)*.

---

### `/sidekicks`

**Inspect parallel sub-agent ("sidekick") activity.**

Lists every sidekick currently spawned by the session — what each one is
working on, which model it is using, how long it has been running, and what
tools it has called. Use this together with `/fleet` to understand what your
parallel sub-agents are doing.

```
> /sidekicks
```

| Column | Meaning |
|--------|---------|
| Name | Sidekick or sub-agent identifier |
| Status | Running / Idle / Completed / Failed |
| Task | The prompt or assignment given to the sidekick |
| Model | Model used by the sidekick (may differ from the parent session) |
| Tokens | Context tokens consumed so far |

> 💡 `/sidekicks` is read-only — to cancel a runaway sidekick, use `/tasks`
> and stop it from there.

---

### `/subagents`

**Configure subagent defaults.** *(since v1.0.62, alias `/agents`)*

Opens a configuration UI for choosing the model, reasoning effort, and context
tier used by subagents. Use it when you want background research, test, or
implementation agents to trade speed, depth, and cost differently from the
main session.

| Setting | Description |
|---------|-------------|
| Model | Pick the model family or exact model a subagent should use |
| Effort | Tune reasoning depth where supported by the selected model |
| Context tier | Choose default or long-context behavior for eligible models |

```
> /subagents
> /agents
```

> 💡 Subagent model availability changes over time. Open `/subagents` and
> `/model` in your installed CLI for the live list before documenting a
> model-specific workflow.

---

## Code Commands

### `/ide`

**Connect to an IDE workspace (VS Code).** *(since v0.0.409)*

Establishes a connection so Copilot CLI can access open files, editor
selections, and diagnostics. Shows a file selection indicator in the status bar.

> 💡 IDE connection enables richer context — Copilot sees your open file,
> cursor position, and active diagnostics.

---

### `/diff`

**Review changes in the current directory.** *(since v0.0.389)*

Full-screen alt-screen diff viewer with syntax highlighting for **17+
languages** and **per-character intra-line highlighting** *(since v1.0.12)* so
you can see exactly which tokens changed within a modified line. Uses your
configured git pager (`delta`, `diff-so-fancy`, etc.).

| Version | Feature |
|---------|---------|
| v0.0.389 | Initial `/diff` command |
| v0.0.395 | Commenting on specific lines |
| v0.0.396 | Shows entire repo changes from subdirectories |
| v0.0.399 | Full-screen alt-screen mode, mouse scroll |
| v1.0.12 | Intra-line per-character highlighting; expanded language coverage |
| v1.0.23 | Available while an agent turn is still running |

**Navigation:** `↑`/`↓` or Vim `j`/`k` scroll line-by-line, `←`/`→` navigate files (carousel, up to 5), `g`/`G` jump to top/bottom, `Ctrl+D`/`Ctrl+U` page down/up, `c` comment on line, `q`/`Esc` exit.

> ⚠️ Since v0.0.396, `/diff` shows changes from the **entire repository**, even
> when launched from a subdirectory.

---

### `/review`

**Run the code review agent.** *(since v0.0.388)* Analyzes changes and reports
only genuine issues — bugs, security, logic errors. Handles up to 100 files;
ignores build artifacts.

> 💡 The review agent is intentionally conservative. No findings = clean changes.

---

### `/security-review`

**Run a security-focused review.** *(since v1.0.51; available to all users since v1.0.64)*

Analyzes the current changes for high-confidence security issues such as
injection, authentication bypasses, secret exposure, unsafe shell execution,
and risky dependency or configuration changes. It complements `/review` by
focusing on exploitability rather than general correctness.

```
> /security-review
```

> Expected: Copilot reports security findings with severity and evidence, or
> explicitly says no high-confidence issues were found.

> 💡 Run `/security-review` before creating a PR that touches authentication,
> authorization, cryptography, CI/CD, or production configuration.

---

### `/rubber-duck`

**Ask an independent opposite-family model to critique the current plan or answer.** *(since v1.0.49)*

`/rubber-duck` sends the relevant context to a second model from a different
model family for cross-checking. Use it when you want a skeptical critique of
a design, plan, or debugging conclusion before committing to an approach.

```
> /rubber-duck
```

> Expected: Copilot returns an independent critique, calls out assumptions,
> and suggests questions or checks that the main conversation may have missed.

> ⚠️ Treat the critique as another signal, not automatic truth. Resolve
> disagreements by checking code, tests, or primary documentation.

---

### `/fork`

**Fork the current line of work into a branch.** *(since v1.0.45, alias `/branch` since v1.0.64)*

Creates or switches to a branch-oriented workspace for the current task so you
can isolate changes before opening a PR. The `/branch` alias matches the mental
model most Git users expect.

```
> /fork
> /branch feature/add-rate-limits
```

> 💡 Use `/fork` when you start work from `main` and want Copilot to keep the
> task's edits separate from unrelated local changes.

---

### `/worktree`

**Move the session to a git worktree.** *(since v1.0.61, alias `/move`)*

Creates or selects a git worktree and moves the active task there, allowing
parallel branches without overwriting the current working directory.

```
> /worktree
> /move ../my-feature-worktree
```

> Expected: Copilot prepares the worktree, updates the session working
> directory, and continues with the same conversation context.

> ⚠️ Worktrees share the same repository object database. Clean up finished
> worktrees with git once their branches are merged.

---

### `/lsp`

**Manage Language Server Protocol configuration.** Shows configured servers
including plugin-contributed ones, with status and handled file types.

| Subcommand | Description | Since |
|------------|-------------|-------|
| `/lsp` | Show configured language servers and their status | — |
| `/lsp show` | Display detailed LSP configuration | v1.0.57 |
| `/lsp test` | Run a connectivity/diagnostic check for configured servers | v1.0.57 |
| `/lsp reload` | Reload LSP configuration without restarting the CLI | v1.0.57 |

> 📋 See [Chapter 12](./12-language-server-integration.md) for LSP setup and troubleshooting.

---

### `/terminal-setup`

**Configure terminal for multiline input (Shift+Enter).** Detects your terminal
type and provides or applies the appropriate configuration, including VS Code
integrated terminal support.

---

## Permission Commands

### `/allow-all`

**Enable all permissions for the session.** *(since v0.0.399, alias `/yolo`)*

Removes all confirmation prompts for tool execution and file access. Executes
immediately without confirmation *(since v0.0.404)*.

| Subcommand | Description | Since |
|------------|-------------|-------|
| `/allow-all` or `/allow-all on` | Enable all permissions | v0.0.399 |
| `/allow-all off` | Revoke all permissions (restore defaults) | v1.0.12 |
| `/allow-all show` | Display current permission state | v1.0.12 |

Since **v1.0.12**, permissions granted via `/allow-all` (or `/yolo`) persist
after `/clear` — previously, clearing the conversation also reset permissions.

> ⚠️ **Use with caution.** This removes all safety gates. Only use when you
> trust the operations Copilot may perform in a recoverable environment.

---

### `/add-dir`

**Add a directory to the allowed file access list.** Paths can be absolute or
relative (resolved from cwd).

```
> /add-dir /home/user/shared-libs
```

---

### `/list-dirs`

**Display all allowed directories** — the working directory plus any added
with `/add-dir`.

---

### `/cwd`

**Change or show working directory.** *(alias `/cd` since v0.0.384)*

| Syntax | Description |
|--------|-------------|
| `/cwd` or `/cd` | Show current working directory |
| `/cwd <path>` or `/cd <path>` | Change working directory |

> 💡 Tab completion for path arguments since **v0.0.373**.

---

### `/reset-allowed-tools`

**Reset allowed tools list to defaults.** Reverts `/allow-all` and per-tool
grants. Can run during agent execution *(since v0.0.412)*.

---

## Session Commands

### `/resume`

**Switch to a different session.** *(since v0.0.386)*

Opens a session picker — press `/` to search. Supports remote sessions via
GraphQL ID *(since v0.0.376)* for cross-device workflows.

---

### `/rename`

**Rename current session.** *(since v0.0.392, alias for `/session rename`)*

```
> /rename feature-auth-implementation
```

---

### `/context`

**Show context window token usage visualization.** *(since v0.0.372)*

Displays token allocation across conversation history, system instructions,
tool results, and available capacity with percentage bars.

> 💡 When context is nearly full, use `/compact` to reclaim space.

---

### `/usage`

**Display session usage metrics.** *(since v0.0.333)*

| Metric | Description |
|--------|-------------|
| PRU consumption | Premium request units used |
| Session duration | Wall-clock time since start |
| Code changes | Lines added, modified, deleted |
| Per-model tokens | Input/output counts by model |
| Sub-agent tokens | Subagent consumption *(since v0.0.399)* |

---

### `/session`

**Session management and info.** Displays ID, name, creation time,
working directory, active model, and workspace config. Improved visual hierarchy
*(since v0.0.389)*.

| Subcommand | Description | Since |
|------------|-------------|-------|
| `/session` | Show session info and workspace summary | — |
| `/session list` | List recent sessions | v1.0.13 |
| `/session rename <name>` | Rename current session | v0.0.392 |
| `/session export` | Export session to file | v1.0.13 |
| `/session delete <id>` | Delete a saved session | v1.0.35 |
| `/session delete-all` | Delete all saved sessions | v1.0.35 |

> 💡 In the session picker, press `x` on a row to delete that session and `s`
> to cycle the sort order (since v1.0.35 / v1.0.37).


---

### `/memory`

**Control cross-session memory.** *(since v1.0.49)*

Lets you turn memory on or off for the current user and inspect what Copilot
can recall.

| Syntax | Description |
|--------|-------------|
| `/memory on` | Enable memory capture/use |
| `/memory off` | Disable memory capture/use |
| `/memory show` | Display stored memories visible to the CLI |

> ⚠️ Only store durable, non-sensitive preferences or project facts. Do not
> use memory for secrets, credentials, or temporary task notes.

---

### `/keep-alive`

**Prevent the session from idling out.** *(GA in v1.0.36)*

Disables the inactivity timeout for the current session so a long-running
investigation, paused review, or background task does not get terminated by
the idle-timeout mechanism (controlled by `--session-idle-timeout`).

```
> /keep-alive
```

> 💡 Useful when you step away from the terminal — combine with `/share html`
> on return to capture what happened.

---

### `/rewind`

**Rewind Copilot changes and/or conversation history.** **(experimental)** *(since v1.0.13, alias `/undo`; reworked in v1.0.63)*

The v1.0.63 rework makes `/rewind` git-free and limits restoration to changes
made by Copilot CLI. You can choose conversation-only rewind or conversation +
files rewind. It no longer depends on git state and will not reset unrelated
manual edits.

```
> /rewind          # Opens the timeline picker
> /undo            # Identical alias
```

> Expected: Copilot shows the timeline of recent turns, asks whether to
> rewind conversation only or conversation + files, previews Copilot-owned file
> changes, and restores only those changes after confirmation.

> 💡 Call `/rewind` again, or pick an earlier point in the picker, to roll
> back further.

> ⚠️ `/rewind` remains **experimental** after the v1.0.63 rework. Review the
> preview carefully, especially if you edited the same files manually during
> the session.

> 📋 See [Chapter 4](./04-modes-of-operation.md#the-rewind-command-since-v1013) for
> how `/rewind` interacts with different modes and how it differs from `Esc Esc`.

---

### `/new`

**Start a fresh session while keeping the current one in the background.**
*(since v1.0.13)*

Starts a brand-new conversation but, unlike `/clear`, **does not abandon** the
current session — it remains available in the session picker so you can
`/resume` it later. Working directory, model, and permission grants from the
launching environment carry over to the new session.

```
> /new
```

> 💡 Use `/new` when you want to context-switch to an unrelated task without
> losing the work-in-progress in the current session. Use `/clear` when you
> want to discard the current session entirely.

---

### `/compact`

**Summarize conversation history.** *(since v0.0.374)*

Compresses history into a concise summary, freeing context window tokens.
Compaction is **automatically triggered** as the session approaches the active
model's context limit (around 95%); the manual command lets you compact
proactively. Compaction status and the resulting compacted summary are visible
in `/context`.

| Version | Behavior |
|---------|----------|
| v0.0.374 | Initial support |
| v0.0.385 | Cancellable with `Esc` |
| v0.0.389 | Messages during compaction auto-queued |
| v1.0.32+ | Auto-trigger near context limit; usage warnings at 50/75/90/95% |

> ⚠️ Compaction is **lossy** — detailed history is replaced with a summary.
> Key decisions are retained but specific phrasing may be lost.

---

### `/share`

**Share session to markdown, HTML, or GitHub gist.** *(since v0.0.359)*

| Variant | Output | Since |
|---------|--------|-------|
| `/share` | Copy session as markdown to clipboard | v0.0.359 |
| `/share gist` | Create a GitHub gist with session content | v0.0.359 |
| `/share html` | Export the session as a self-contained HTML file | v1.0.15 |

> ⚠️ `/share gist` is **blocked** for EMU accounts and GHE Cloud orgs with
> data residency requirements. Use `/share` (clipboard) or `/share html`
> instead.

> 💡 The HTML export is fully self-contained (no external CSS/JS) — convenient
> for archiving a session or attaching to an issue.

---

### `/copy`

**Copy last response to clipboard.** *(since v0.0.422)*

Copies the most recent Copilot response in its original markdown format.

---

## Help & Feedback Commands

### `/help`

**Show help for interactive commands.** Displays a categorized list of all
available slash commands with brief descriptions.

---

### `/changelog`

**Display changelog for CLI versions.** *(since v0.0.406)* Shows release notes
with version numbers, dates, and categorized changes.

| Subcommand | Description |
|------------|-------------|
| `/changelog` | Show the most recent entries |
| `/changelog last <N>` | Show the last `N` releases |
| `/changelog since <version>` | Show changes since the specified version (e.g. `/changelog since 1.0.30`) |
| `/changelog summarize` | Have Copilot summarize what changed since you last upgraded |

---

### `/feedback`

**Provide feedback** — survey, bug report, or feature request. Opens an
interactive menu with feedback categories.

---

### `/theme`

**View or configure terminal theme.** *(since v0.0.400)* Without arguments shows
the current theme; with a name switches to it.

---

### `/update`

**Update CLI to latest version.** *(since v0.0.412)* Checks for updates,
downloads the latest version, and prompts for restart.

---

### `/experimental`

**Show/toggle experimental features.** *(since v0.0.396)*

Displays experimental features with their enabled/disabled state.

> 💡 Disable all experimental features at startup with `--no-experimental`
> *(since v0.0.406)*:
>
> ```bash
> copilot-cli --no-experimental
> ```


---

### `/diagnose`

**Analyze session logs and environment diagnostics.** *(since v1.0.64)*

Collects and summarizes local session logs, configuration state, and common
failure indicators so you can debug misbehaving sessions without manually
trawling log files.

```
> /diagnose
```

> Expected: Copilot reports likely causes, relevant log snippets, and suggested
> next checks. Use this before filing a bug or escalating to support.

---

### `/settings`

**Open the interactive settings dialog.** *(since v1.0.61)*

Provides a single TUI for editing user settings stored in
`~/.copilot/settings.json`, including display, permissions, status line, and
other preferences that previously required manual JSON edits.

```
> /settings
```

> 💡 Use `/settings` when teaching configuration: learners can safely explore
> available settings without memorizing camelCase JSON keys.

---

### `/clear`

**Abandon the current session and start fresh.** *(behavior changed in v1.0.11)*

Since v1.0.11, `/clear` **abandons** the current session entirely — the
conversation is discarded and a brand-new session is started in its place.
Use `/new` instead if you want to start a fresh session while keeping the
current one available in the background.

| Aspect | Behavior |
|--------|----------|
| Conversation history | Abandoned |
| Working directory | Preserved |
| Mode (Plan / Autopilot) | Preserved *(since v0.0.412)* |
| `/yolo` / `--allow-all` grants | Preserved *(since v1.0.12)* |
| Model selection | Preserved |

---

### `/instructions`

**View and toggle custom instruction files.** *(since v0.0.407)*

Shows detected instruction files with source, active/inactive status, and token
count. Full-screen alt-screen view when enabled *(since v0.0.412)*.

Since **v1.0.13**, the toggle supports individual file control — you can enable
or disable specific instruction files without affecting others:

| Syntax | Description | Since |
|--------|-------------|-------|
| `/instructions` | List all instruction files with status | v0.0.407 |
| `/instructions toggle` | Toggle all instructions on/off | v0.0.407 |
| `/instructions toggle <path>` | Toggle a specific instruction file | v1.0.13 |
| `/instructions show <path>` | Display contents of an instruction file | v1.0.13 |

> ⚠️ **All loaded instruction files COMBINE** into the system prompt — there
> is **no priority-fallback hierarchy**. `CLAUDE.md`, `GEMINI.md`, `AGENTS.md`,
> `.github/copilot-instructions.md`, `.github/instructions/**/*.instructions.md`,
> `~/.copilot/copilot-instructions.md`, and any directories listed in
> `$COPILOT_CUSTOM_INSTRUCTIONS_DIRS` are all merged. Use the `applyTo:`
> frontmatter on `.instructions.md` files to scope them to specific paths.

---

### `/streamer-mode`

**Toggle streamer mode.** *(since v0.0.408)* Hides sensitive information (file
paths, environment variables, preview model names, quota indicators) — useful
when screen-sharing, recording demos, or live-streaming.

---

### `/statusline`

**Configure the persistent status line.** *(since v1.0.30, alias `/footer`)*

The status line is the single line of metadata Copilot CLI renders at the
bottom of the TUI (current model, mode, working directory, agent name, token
usage, etc.). `/statusline` opens a configurator where you can toggle which
fields are shown and in what order.

| Subcommand | Description |
|------------|-------------|
| `/statusline` | Open the status line configurator |
| `/statusline show` | Display the current configuration |
| `/statusline reset` | Restore defaults |
| `/footer` | Identical alias |

The selected configuration is stored as `statusLine` in
`~/.copilot/settings.json` and applies to all future sessions.

---

## Information Commands

### `/ask`

**Ask a free-form question without changing files or session state.**
*(since v1.0.27)*

Use `/ask` for quick side questions where you want a Copilot answer but don't
want the exchange to clutter conversation history or trigger any file/tool
operations. Replies render with full markdown formatting *(since v1.0.37)*.

```
> /ask What does the `--mode` flag accept?
> /ask Explain RFC 8628 device-code flow in two sentences
```

| Property | Behavior |
|----------|----------|
| Adds to history | No |
| Calls tools | No |
| Edits files | No |
| Counts against context | Minimal |

> 💡 `/ask` is the right choice for "I just want to look something up"
> moments. For investigations that need file reads or web sources, use
> `/research` instead.

---

### `/env`

**Show environment visible to the session.** *(since v1.0.25)*

Lists the runtime environment Copilot CLI has loaded for the current session:
detected instruction files, MCP servers (user / workspace / plugin /
built-in), skills, agents, plugins, LSP servers, and active extensions, along
with which ones are enabled vs. disabled.

```
> /env
```

> 💡 `/env` replaced the older `--list-env` command-line flag (removed in
> v1.0.30). Run it whenever you want to confirm "what does Copilot actually
> see right now?" — particularly useful when debugging instruction-file
> resolution or MCP discovery.

---

### `/research`

**Deep research with GitHub search and web sources.** *(since v0.0.417)*

Performs a multi-step investigation on a topic: searches GitHub
(repositories, issues, PRs, code), fetches web pages, cross-checks findings,
and produces an exportable structured report with citations. Progress is
shown live in the TUI; you can steer mid-investigation.

```
> /research What's the current state of OAuth 2.1 adoption in popular API gateways?
```

> 💡 `/research` is heavier than `/ask` — it consumes more tokens and time
> in exchange for citation-backed depth. Use it for genuine investigations,
> not quick lookups.

---

### `/chronicle`

**Session timeline, standup summaries, search, and cost tips.** *(since v0.0.419)*

| Subcommand | Description | Since |
|------------|-------------|-------|
| `/chronicle` | Show the timeline of activity in the current session | v0.0.419 |
| `/chronicle standup` | Generate a standup summary from session history | v1.0.49 |
| `/chronicle search <query>` | Search prior session activity | v1.0.51 |
| `/chronicle cost-tips` | Suggest ways to reduce token/PRU cost | v1.0.63 |
| `/chronicle tips` | Personalized tips based on your usage patterns | — |
| `/chronicle improve` | Suggestions for improving your Copilot workflow | — |

> 💡 `/chronicle` (no subcommand) renders a chronological timeline of every
> turn, tool call, and notable event in the session — handy at the end of a
> long working day.

---

## Other Commands


### `/app`

**Open the GitHub app/browser experience for the current context.** *(since v1.0.62)*

Launches the relevant GitHub web or app surface for the repository, issue, PR,
or session context currently in focus.

```
> /app
```

> 💡 Use `/app` when a terminal summary is not enough and you want the full
> browser UI for reviewing GitHub context.

---

### `/exit`

**Exit the CLI.** Typing bare `exit` (without `/`) also works *(since v1.0.2)*.

> 💡 `/quit` was briefly available as an alias (added in v1.0.13) but has
> since been removed — `/exit` is the only current command name.

---

### `/restart`

**Restart the CLI session.** *(since v1.0.3)* Reloads configuration and
restarts the agent without exiting the process. Useful after changing
custom instructions or MCP server configuration.

---

### `/extensions`

**Manage CLI extensions.** *(since v1.0.5)* Browse, install, enable, disable,
and reload extensions that add new capabilities to Copilot CLI.

**Extension locations:**

| Scope | Path |
|-------|------|
| Personal | `~/.copilot/extensions/<name>/extension.mjs` |
| Project | `.github/extensions/<name>/extension.mjs` |

Extensions are authored as **ES modules** (`extension.mjs`) and use the
`joinSession()` API from `@github/copilot-sdk/extension` to register tools,
hooks, and slash commands. Use `/extensions reload` to apply changes without
restarting the CLI.

> 📋 See [Chapter 14](./14-extensions.md) for the extension authoring guide.

---

### `/pr`

**Create, view, and repair pull requests.** *(since v1.0.5)* Integrates with
the GitHub MCP server for full PR context.

| Subcommand | Description |
|------------|-------------|
| `/pr` | Create a pull request from the current branch |
| `/pr view` | Show the PR for the current branch in the terminal |
| `/pr view local` | Render the PR locally in the TUI |
| `/pr view web` | Open the PR in your browser |
| `/pr fix` | Diagnose and repair failing CI checks on the current PR |

> 💡 `/pr fix` reads the failing job logs, proposes a fix, and (with your
> approval) applies and pushes it — useful for green-bar iteration on
> long-running CI.

---

### `/version`

**Display the current CLI version.** *(since v1.0.5)* Shows the installed
version and checks if a newer version is available.

---

### `/login` / `/logout`

**Manage GitHub authentication.** `/login` initiates OAuth device flow;
`/logout` revokes the current token.

---

### `/plan`

**Create an implementation plan before coding.** Switches to planning mode —
subsequent prompts generate structured plans for review before execution.

---

### `/autopilot`

**Toggle or focus Autopilot mode.** *(since v1.0.45; alias `/goal` since v1.0.55)*

Switches the session into goal-oriented Autopilot behavior, where Copilot can
continue planning, editing, running commands, and verifying until the goal is
complete or limits are reached.

| Syntax | Description |
|--------|-------------|
| `/autopilot` | Toggle Autopilot mode |
| `/autopilot <goal>` | Start/focus Autopilot on a specific goal |
| `/goal <goal>` | Alias for goal-focused Autopilot |

> ⚠️ Autopilot can perform more actions than interactive mode. Keep review
> prompts enabled unless you are in a disposable branch or worktree.


---

### `/user`

**Manage GitHub user list.**

| Subcommand | Description |
|------------|-------------|
| `/user list` | Show all authenticated users |
| `/user show` | Display current user details |
| `/user switch` | Switch to a different account |

---

### `/delegate`

**Delegate task to the Copilot coding agent.** *(since v0.0.353)* Creates a
branch, implements changes, and opens a PR in the background.

| Version | Enhancement |
|---------|-------------|
| v0.0.353 | Initial support |
| v0.0.394 | Inline prompt, GHE Cloud support |
| v0.0.422 | Prompts for target remote in multi-remote repos |

> ⚠️ Runs on GitHub's infrastructure, not locally. Review the resulting PR.


---

### `/every`

**Schedule a recurring prompt.** **(experimental)** *(since v1.0.49)*

Runs a prompt on a schedule. Since **v1.0.61**, schedules can be expressed in
natural language; since **v1.0.62**, scheduled prompts can include slash
commands.

```
> /every weekday at 9am /chronicle standup
> /every 30 minutes check whether the test run has completed
```

> ⚠️ `/every` is **experimental**. Confirm scheduled work is still relevant
> before letting it run unattended.

---

### `/after`

**Schedule a one-shot delayed prompt.** **(experimental)** *(since v1.0.49, alias `/loop`)*

Queues a prompt to run after a delay or natural-language time expression. Use
it for reminders, follow-up checks, or delayed slash commands.

```
> /after 15 minutes /diagnose
> /loop after CI finishes, summarize the failures
```

> 💡 `/after` is for one-time delayed work; `/every` is for recurring work.
> Both are experimental scheduling commands.

---

### `/models`

**Alias for `/model`.** *(since v0.0.389)* Opens the model selection picker.

---

## Command Cheat Sheet

**Starting a session:**

| Step | Command |
|------|---------|
| Set the model | `/model claude-sonnet-4` |
| Grant permissions | `/allow-all` |
| Check instructions | `/instructions` |

**During development:**

| Action | Command |
|--------|---------|
| Review your changes | `/diff` |
| Get a code review | `/review` |
| Plan before coding | `/plan` |
| Check context usage | `/context` |

**Managing long sessions:**

| Action | Command |
|--------|---------|
| Free context space | `/compact` |
| Check usage | `/usage` |
| Rename session | `/rename my-feature-work` |
| Share session | `/share gist` |

**Getting help:**

| Action | Command |
|--------|---------|
| See all commands | `/help` |
| Check what's new | `/changelog` |
| Report a bug | `/feedback` |
| Update CLI | `/update` |

---

Next: [Chapter 6: Context Management & Prompt Engineering](./06-context-management-and-prompt-engineering.md)
