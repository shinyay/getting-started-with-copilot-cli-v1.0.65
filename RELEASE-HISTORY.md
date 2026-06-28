# GitHub Copilot CLI — Release History

> Last updated: 2026-06-28 — verified through changelog **v1.0.65** (2026-06-24); latest CLI is **v1.0.65**.
> Source: [github/copilot-cli/changelog.md](https://github.com/github/copilot-cli/blob/main/changelog.md)

---

## Timeline at a Glance

| Period | Versions | Milestone |
|--------|----------|-----------|
| Sep 2025 | 0.0.328 – 0.0.330 | Public Preview launch, Sonnet 4.5 default |
| Oct 2025 | 0.0.331 – 0.0.354 | Streaming, parallel tools, custom agents, GitHub Universe |
| Nov 2025 | 0.0.355 – 0.0.364 | GPT-5.1 family, ripgrep bundling, image support |
| Dec 2025 | 0.0.365 – 0.0.373 | GPT-5.2, auto-compaction, sub-agents, web_fetch |
| Jan 2026 | 0.0.374 – 0.0.400 | Plan mode, /review, /diff, memory, plugins, autopilot (exp.) |
| Feb 2026 | 0.0.401 – 0.0.420 | GA release 🎉, alt-screen, Claude Opus 4.6, /research |
| Mar 2026 | 0.0.421 – 0.0.423, **1.0.2** – **1.0.13** | Major version bump, Extensions, /pr, /rewind, personal skills, MCP sampling |
| Apr 2026 | **1.0.14 – 1.0.39** | Autopilot GA (1.0.23), Claude Opus 4.7 (1.0.29), `auto` model (1.0.32), settings split (1.0.35), double-Esc cancel (1.0.36), `Ctrl+X→B` background task (1.0.39); workspace MCP narrowed to `.mcp.json` only (1.0.22); `gpt-5.1-codex*` removed (1.0.15) |
| May 2026 | **1.0.40 – 1.0.56** | `/fork`, `/rubber-duck`, `/security-review`, `/memory`, Alpine support, Claude Opus 4.8 (1.0.55), `/chronicle search`, settings atomic writes |
| Jun 2026 | **1.0.57 – 1.0.65** | HTTP/1.1 default (1.0.57), `/settings` dialog + `.github/mcp.json` autoload + `/worktree` (1.0.61), `/subagents` + `/app` + session-scoped extensions + `Ctrl+S` stash (1.0.60) + shell process-spawn (1.0.62), `/diff` search & `/rewind` rework (1.0.63), `/diagnose` + `/branch` + `/mcp registry` + GitHub TUI default (1.0.64), `/cd` persists cwd (1.0.65) |

---

## 2026

### 1.0.65 — 2026-06-24

**Highlights:** Persistent /cd and skill management

- `/cd` now persists the working directory so resumed sessions return to it and discover custom agents in the new directory
- Resume open canvases automatically after restarting the CLI
- Add `copilot skill` subcommand and `/skill` alias for `/skills` to list, add, and remove skills from a file, URL, or directory
- Add opt-in status bar item for current-branch CI check status
- Include `userPromptSubmitted` hook `additionalContext` in the model-facing prompt
- Keep Windows paths intact when adding stdio MCP servers
- Save custom status line commands in `/settings`
- Parse `/every` schedules on the session's main model
- Up/down history and Ctrl+R reverse search now include past shell commands in normal mode
- Improve MCP OAuth refresh, Windows hook execution, tmux inline images, timeline anchoring, and restart shutdown behavior

### 1.0.64 — 2026-06-23

**Highlights:** Diagnostics, MCP registry, GitHub TUI

- Add `/diagnose` command to analyze session logs
- Add `/branch` as an alias for `/fork`
- Add `/mcp registry` installation for browsing and installing MCP servers
- GitHub TUI experience is now the default: GitHub theme, home tabs, and prompt frame are enabled for all users
- Make `/security-review` available to all users without `--experimental`
- Support static OAuth client overrides, including client secrets, for MCP server authentication
- Discover MCP servers provided by installed plugins and show installed plugin MCP servers in `mcp` commands
- `/diff` shows a session diff of Copilot's changes in non-git folders, wraps long lines, and supports click-to-jump in the file tree
- Add an option to bypass the sandbox for shell commands
- Add setting support for HTTP(S) proxy, hidden conversation scrollbar, model family aliases, and tab completion for `/agent` names
- Autopilot now auto-handles elicitation, ask_user, sampling, and permission prompts, then returns to interactive mode after `task_complete`
- Add inline image rendering, preserve attached images/PDFs across resume, and preserve open canvas instances across reconnects and restarts
- Apply MCP org policy when sessions create or reload MCP servers; load workspace MCP servers in trusted server-mode sessions
- Add experimental `--worktree [name]` (`-w`) flag to create or reuse a git worktree under `<repo>.worktrees/` **(experimental)**
- …plus broad stability, rendering, session-resume, content-exclusion, and Windows/Linux package fixes

### 1.0.63 — 2026-06-15

**Highlights:** Reworked rewind and diff whitespace

- `/rewind` no longer requires git and restores only files Copilot changed, leaving user edits intact **(experimental)**
- `/rewind` offers conversation-only or conversation + files restore choices
- Press `w` in `/diff` to hide whitespace-only changes
- Add `deferTools` option to MCP server config so selected server tools stay always available even when tool search is enabled
- Honor `PostToolUse` hook matchers such as `Edit|Write` instead of silently dropping them
- Include recent local sessions in `/chronicle standup`
- Show fork-based pull requests in `/pr` and the branch PR badge
- Agent mode is tracked per session rather than carrying across create, clear, or switch operations
- Show spill file path when `read_bash` output is too large
- Improve OpenAI, Anthropic, Azure OpenAI, WebSocket, auth retry, and remote-session reliability

### 1.0.62 — 2026-06-13

**Highlights:** Subagents, app command, process-spawn shell

- Add `/subagents` command, also available as `/agents`, to configure subagent model, reasoning effort, and context tier
- Add `/app` slash command to open the GitHub app or a browser fallback
- Shell commands now use lightweight process spawning instead of a pseudo-terminal; interactive `write_bash` input is no longer supported
- Add session-scoped extensions and canvases
- Plugins can now ship extensions for installation through plugin marketplaces
- Add content search, match highlighting, `n`/`N` navigation, file tree sidebar, and inline comment editor to `/diff`
- View tool prompts now state the correct 20KB truncation limit instead of 50KB
- Add `/every` and `/after` support for scheduling slash commands
- Add corporate forward-proxy authentication via Kerberos/Negotiate (SPNEGO)
- Custom agents in nested `.github/agents` and `.claude/agents` directories are discovered from repository subdirectories
- Claude-format plugin `preToolUse` and `permissionRequest` hooks fire correctly for matchers such as `Bash`, `Read`, and `*`
- Shells promoted to background from `/tasks` keep running after the turn ends
- Press `/` on Issues or Pull Requests tabs to search GitHub with server-side filtering
- …plus MCP OAuth, content-policy recovery, diff, color, Windows editor, and BYOK provider fixes

### 1.0.61 — 2026-06-09

**Highlights:** Settings dialog and workspace MCP autoload

- Add `/settings` interactive dialog to browse and edit all user settings in one place
- Auto-load MCP servers from `.github/mcp.json` workspace config files
- Add `/worktree` command, aliased as `/move`, to create a new git worktree and switch into it while moving uncommitted changes
- Add support for Claude Fable 5 model
- Add `beepOnSchedule` setting to disable completion beeps for scheduled `/every` and `/after` runs
- Add full-screen scrollbar
- Use natural language with `/every` and `/after` to schedule tasks using cron expressions, calendar times, or relative durations
- Configure home tab visibility, order, and hidden tabs via the `tabs` setting in `settings.json`
- `/sessions` now navigates to the Sessions tab instead of opening an overlay
- `/env` hides internal hooks and shows full file paths for hook sources
- Grep searches in large monorepos use an indexed search engine for faster results
- Add mTLS and private-CA support for OTLP telemetry export over HTTPS
- Improve `/agents` picker, Create New Agent wizard, WSL/tmux colors, UTF-8 handling, and prompt-mode model-load errors

### 1.0.60 — 2026-06-05

**Highlights:** Ctrl+S prompt stash and worktree UX

- Repurpose Ctrl+S to stash and pop the current prompt; open the slash-command picker by typing `/`
- Add max reasoning effort for Anthropic models and make all effort levels available on every plan
- Add `billing` help topic explaining AI credit usage features
- Add vim-style navigation (`g`, `G`, Ctrl+D, Ctrl+U) to `/diff`
- Create a git worktree for a pull request directly from the pull requests screen
- Add `-r` shorthand for `--resume`
- Add `builtInAgents.rubberDuckAutoInvoke` setting; automatic rubber-duck invocation remains disabled by default
- `/context` separates Custom Instructions from the system prompt and cross-references MCP tool token costs with `/mcp`
- Rewind picker shows working-tree diff stats at each checkpoint
- `/env` shows hook counts and source provenance for active hooks
- Auto-link bare `#number` issue and PR references to the current git repository
- Custom agent instructions are no longer duplicated each turn, reducing context usage
- Enforce bypass-permissions policy for allow-all flags and prompt before dynamic-loader or git-config environment commands
- MCP tools added or removed mid-turn are available immediately in the same turn
- …plus terminal rendering, worktree trust, sandbox, OAuth, LSP, ACP, and Windows security fixes

### 1.0.58 — 2026-06-02

**Highlights:** Rubber Duck default and scheduling experiments

- Rubber Duck is now enabled by default
- Remote JSON RPC is now enabled by default
- Add scheduled prompts with `/every` and `/after` **(experimental)**
- Add new GitHub TUI theme **(experimental)**
- Add new UI with easy access to issues, pull requests, and gists **(experimental)**

### 1.0.57 — 2026-06-01

**Highlights:** HTTP/1.1 default and LSP fixes

- Default networking transport is now HTTP/1.1 for reliability; opt into HTTP/2 with `COPILOT_ENABLE_HTTP2=1`
- `preToolUse` hook errors now deny the tool call instead of silently allowing execution
- `/lsp show`, `/lsp test`, and `/lsp reload` discover project LSP config when launched from subdirectories
- Canceling shell commands now terminates the full process tree, including sandboxed and background-promoted shells
- `/diff` defaults to branch diff when there are no unstaged changes and supports mouse line selection
- GitHub MCP server exposes only `web_search` in Azure DevOps-only repositories
- Add `showTipsOnStartup` setting
- Plugin slash commands show immediate progress feedback
- Grep handles `tsx` and `jsx` file type filters
- `COPILOT_HOME` is honored for the server discovery registry directory
- Improve session resume after crashes, prompt paste rendering, tmux key handling, MCP policy matching, and SDK auth-token error messages

### 1.0.56 — 2026-05-29

**Highlights:** Atomic settings writes and diff redesign

- Config and settings files are written atomically to avoid data loss when multiple CLI processes run concurrently
- Free and Student users can select models other than Auto in the model picker
- Add `builtInAgents.rubberDuck` setting to enable or disable the rubber duck agent via `copilot config`
- Model picker shows accurate context-window size per pricing tier
- Diff view uses continuous scrolling with sticky file and hunk headers, full terminal width, and theme-aware colors
- `web_fetch` prefers Markdown content when available through HTTP content negotiation
- GitHub MCP server omits redundant gh-replaceable tools by default when `gh` is on PATH
- Code review agent now uses the same model as the current session
- MCP tools that return both text and `structuredContent` surface both to the agent with duplicate JSON deduped
- Context window tier selection persists in session events and survives SDK-only resumes
- Reasoning effort picker hides options unsupported by the current model
- Improve BYOK ACP config, `/context` formatting, `/env` path formatting, timeline rendering, and trusted-folder messaging

### 1.0.55 — 2026-05-28

**Highlights:** Claude Opus 4.8 and focused autopilot

- Add support for Claude Opus 4.8
- Add `/autopilot <objective>` to keep autopilot focused, with `/goal` as an alias
- Custom agents and skills are now discovered recursively in subdirectories
- Add `permissions.disableBypassPermissionsMode` setting to prevent enabling allow-all/yolo mode
- Hook progress streaming shows real-time status messages from long-running hooks in the timeline
- Show per-MCP-server token usage in `/mcp` and MCP tool tokens in `/context`
- Extension log files are captured per extension and surfaced in `extensions_manage`
- Project extensions in `.github/extensions` are discovered in non-git workspaces
- Allow `/statusline` and `/theme` while the agent is executing
- MCP configuration opens in a dedicated screen with scrollable server and tool lists
- `pluginDirectories` on `session.create` and `session.resume` lets SDK clients mount Open Plugins-format directories per session
- Report Claude reasoning tokens in session usage summaries
- `--plugin-dir` skills take precedence over personal-home skills with the same name
- Terminal bell no longer sounds on turn completion unless explicitly enabled
- …plus extension, model-selection, Wayland clipboard, tmux progress, memory voting, and SEA launch fixes

### 1.0.54 — 2026-05-24

**Highlights:** Fixes and changes

- Official changelog lists this release as fixes and changes
- Treat as a maintenance release between v1.0.53 and v1.0.55

### 1.0.53 — 2026-05-24

**Highlights:** Prompt and shell stability

- Multiline prompts display fully without clipping or selection-offset issues
- `/skills` picker honors `--config-dir` when saving skill preferences
- Bash shell sessions no longer hang when `PS0` or `PROMPT_COMMAND` is set

### 1.0.52 — 2026-05-23

**Highlights:** Saved cwd resume and compact focus

- Sessions now resume in their saved working directory; pass `-C <dir>` to override
- Add `-C <directory>`-aware handling for relative flag values such as `--attachment` and `--log-dir`
- Add `/security-review-adjacent` for neighboring security-focused review workflows
- `/compact` accepts optional focus instructions to shape the compaction summary
- General-purpose subagents use GPT-5.4 or GPT-5.5 when available
- Add vertical scrollbar with mouse drag support to the main conversation view
- Context window tier selection is enforced end-to-end for compaction, truncation, and token display
- Custom agents support opt-in deferred tool loading via `deferred-tool-loading` frontmatter
- `/usage` shows quota progress bars for session and weekly limits
- `/restart` and `/update` preserve the current session ID after restarting
- MCP OAuth migration preserves `oauthClientId`, `auth.redirectPort`, and redirect-port behavior
- Status line command supports plain shell commands as well as script paths
- Non-interactive subcommands no longer consume stdin
- AI credits display and error messages are clearer, including a Manage budget link
- Improve Autopilot switching, HTTP/1.1 retry on upload stalls, Windows resume, and terminal rendering

### 1.0.51 — 2026-05-20

**Highlights:** Security review and status line

- Add `/security-review` slash command to review code changes for security vulnerabilities
- Add `preMcpToolCall` hook for controlling outgoing MCP request metadata
- Add `/chronicle cost-tips` for personalized token usage and cost-reduction recommendations
- Add `terminalProgress` setting to enable or disable OSC 9;4 terminal progress indicators
- Secret scanning now covers commit messages and PR descriptions, redacting secrets before publishing
- Add customizable status line in the terminal footer for model, context window, git branch, and more
- `--session-id=<id>` resumes known sessions or tasks, or starts a new session with a specific UUID
- `/memory show` displays documentation links for learning about and managing Copilot Memory
- `postToolUse` hooks can inject `additionalContext` into successful tool results
- MCP tool loading at startup is faster for users with many HTTP-based MCP servers
- GitHub MCP web search is available immediately without requiring tool search
- Improve `/remote` policy errors, editor keystroke handling, prompt input growth, usage token formatting, and login warnings

### 1.0.49 — 2026-05-18

**Highlights:** Rubber Duck, memory controls, Alpine

- Add `/rubber-duck` to get an independent critique of the agent's current work **(experimental)**
- Add `/memory on|off|show` to persistently enable, disable, or view memory status
- Add `/chronicle search` to search all session content by keyword or topic
- Add support for Alpine Linux (musl libc)
- Add `/exit print` option to print the session before exiting
- Add `/session id` to display the current session ID and copy it to the clipboard
- Add `/mcp search` to search and install MCP servers from a registry **(experimental)**
- Add tool search with deferred loading for MCP and external tools **(experimental)**
- Add `auth.redirectPort` config option for MCP servers to pin OAuth callback port
- Add `copilot plugin update --all` to update all installed plugins
- Add `None` reasoning effort option to disable model reasoning
- Hooks (`preToolUse`, `postToolUse`, `subagentStart`, `subagentStop`) now fire for sub-agent tool calls
- Memory permission prompts name the storage scope: user or repository collaborators
- Prompt mode loads workspace MCP and repo hooks behind opt-in security gates when trusted
- …plus OAuth, plugin-dir, Windows rendering, CJK input, content-filter, and PowerShell command fixes

### 1.0.48 — 2026-05-14

**Highlights:** Pricing display and token limits

- Model picker displays actual token prices for token-based billing users
- `/context` shows correct token limits for all models instead of always showing 128k
- Instruction files with unquoted glob patterns in `applyTo` frontmatter apply correctly
- Skill content injected to the model no longer includes YAML frontmatter metadata
- ACP clients receive updated config options when the active model changes
- Auto-disable built-in GitHub MCP server in Azure DevOps-only workspaces when running in prompt/headless mode
- Improve CJK/emoji input rendering, cursor placement, and `/ask` dialog behavior

### 1.0.47 — 2026-05-13

**Highlights:** Named forks and diff navigation

- `/fork` accepts an optional name
- Forked sessions display their origin in the sessions dialog
- Copilot Max subscribers see the correct models for their subscription tier
- Support `j`/`k` keys for up/down navigation in `/diff`
- `--resume` supports Copilot cloud agent sessions before the agent has pushed changes to its branch

### 1.0.46 — 2026-05-12

**Highlights:** Read-only gh auto-approval

- Read-only `gh` CLI commands such as list, view, status, and diff are auto-approved without prompting
- Display a warning when the CLI version is deprecated and premium model access may be lost
- Long lines in `/diff` wrap at terminal width instead of truncating
- PowerShell starts correctly when `pwsh` is installed as a .NET global tool shim
- Sessions no longer crash mid-turn with `ERR_HTTP2_INVALID_SESSION`

### 1.0.45 — 2026-05-11

**Highlights:** Autopilot toggle and session fork

- Add `/autopilot` slash command to toggle between interactive and autopilot modes
- Add `/fork` command to fork the current session into a new independent session
- `agentStop` hook now fires when the agent stops via `task_complete`
- Sessions with extension permission prompts can be resumed without corruption errors
- OpenTelemetry output aligns MCP tool calls and tool duration with GenAI semantic conventions
- Fall back to Windows PowerShell when PowerShell 7+ is unavailable
- Improve startup speed on terminals with limited OSC color-query support

### 1.0.44 — 2026-05-08

**Highlights:** Direct prompt hooks and slash improvements

- `userPromptSubmitted` hooks can handle requests directly, bypassing the LLM and returning a response without a model call
- Slash commands can appear mid-input, and multiple skills can be invoked in one message
- Add optional `prerelease` argument to `copilot update` and `/update`
- Shell commands via `!` work correctly with shell aliases and rc-file settings
- Tool permissions granted in autopilot mode are preserved after `/clear`
- Faster `/user list` and `/user switch` for multi-account users
- Timeline shows the resolved model for rubber-duck subagents
- Improve quota display, effort switching, Ctrl+C on permission prompts, URL setting validation, and slash-command picker behavior

### 1.0.43 — 2026-05-06

**Highlights:** Statusline username and model routing

- Add username toggle to `/statusline` picker for displaying the active account in the footer
- Auto mode uses server-side model routing for improved real-time model selection
- Resume prompt shows the correct session name when multiple sessions are active
- Protect against RCE from malicious bare repositories nested inside a project
- Fully terminate MCP server child processes when a session ends
- Show download progress when running `copilot update`

### 1.0.42 — 2026-05-06

**Highlights:** -C flag and rubber duck agent

- Add `-C <directory>` flag to change working directory before starting, similar to `git -C`
- Add rubber-duck agent for GPT sessions, powered by Claude **(experimental)**
- MCP server failure warnings include stderr and suggest runnable `/mcp show` commands for names with whitespace
- Remote session export supports non-GitHub repositories and repo-less directories
- Exit message resume command shows session ID when the session has not been renamed
- Improve session resume warnings, Enter-key cancellation, empty-session exit summaries, and Windows update extraction

### 1.0.41 — 2026-05-05

**Highlights:** Startup speed, completions, attachments

- CLI renders the UI immediately while authentication resolves in the background
- Shell completions for bash, zsh, and fish are installed automatically on first run and updated after `copilot update`
- Add `--attachment` flag in non-interactive `-p`/`--prompt` mode for images or native documents
- Add MCP Tasks support for non-blocking background MCP tools **(experimental)**
- Extensions now load in prompt mode; project extensions and management tools require `GITHUB_COPILOT_PROMPT_MODE_EXTENSIONS=true`
- Slash command picker searches descriptions and underlines matched characters
- Memory tool confirmation prompts show repository or user scope
- Tab-completing slash commands with arguments adds a trailing space
- Improve Windows package extraction, remote connection errors, ask-user Markdown, Unicode session loading, file edits, and V8 crash resilience

### 1.0.40 — 2026-05-01

**Highlights:** Research orchestration and secure prompt mode

- Add `client_credentials` OAuth grant support for MCP servers, enabling headless authentication without a browser
- `/research` uses an orchestrator/subagent model for more thorough and reliable deep research
- Autopilot continuation messages are limited to 5 by default, configurable with `--max-autopilot-continues`
- Session history, file tracking, and `/chronicle` are now available to all users
- Prompt mode gates repo hooks and workspace MCP behind opt-in environment variables for secure-by-default behavior
- `--config-dir` now propagates to plugin subcommands and is deprecated in favor of `COPILOT_HOME`
- Detect Azure DevOps repositories and auto-disable GitHub MCP server
- Skills are available as slash commands in ACP clients
- ACP clients can display live plans and list/switch custom agents
- Ctrl+C and double-Esc remove pending queued messages one at a time
- `/clear` and `/new` reset the active custom agent selection
- Improve streaming smoothness, session switching, large attachments, remote statusline, OAuth token caching, startup speed, and `/ask` copyability

### 1.0.13 — 2026-03-28

**Highlights:** /rewind, /new, CLAUDE.md/GEMINI.md instruction sources, MCP sampling

- Add `/rewind` command to undo last conversation turn and revert associated file changes
- Add `/new` command to start a fresh conversation while preserving settings and environment
- Add `/quit` as an alias for `/exit`
- Instruction sources now include `CLAUDE.md` and `GEMINI.md` files (in addition to existing sources)
- Add `COPILOT_CUSTOM_INSTRUCTIONS_DIRS` environment variable for specifying additional instruction directories
- Add `/session` subcommands for session management
- Improved `/instructions` toggle with individual file control
- MCP servers can now request LLM inference (sampling) with user approval
- Remove Gemini-3-Pro-preview model support

### 1.0.12 — 2026-03-26

**Highlights:** .claude/settings.json config, /allow-all subcommands, template variables, intra-line diffs

- Read `.claude/settings.json` and `.claude/settings.local.json` as configuration sources
- Support `.mcp.json` at git root as MCP configuration source
- `/allow-all` now supports `on`, `off`, and `show` subcommands
- `/yolo` path permissions persist after `/clear`
- Support `{{project_dir}}` and `{{plugin_data_dir}}` template variables in hook/plugin configurations
- Plugin hooks now receive `CLAUDE_PROJECT_DIR` and `CLAUDE_PLUGIN_DATA` environment variables
- `Ctrl+Y` in plan mode opens the latest research report if no plan exists
- OSC 8 hyperlinks now clickable in VS Code terminals
- Intra-line diff highlighting improvements in `/diff` view
- Model display header shows the active reasoning effort level
- `/session rename` auto-generates session name from conversation history
- Removed `--alt-screen` flag — alt-screen now always enabled
- `@` file picker no longer shows `.git` contents
- Resilient handling of high-volume shell command output (no more crashes)
- Session resume restores previously selected custom agent
- User prompt appears in conversation immediately after pressing Enter

### 1.0.11 — 2026-03-23

**Highlights:** Personal skills directory, org MCP policy enforcement

- Add `~/.agents/skills/` as personal skill discovery directory (matches VS Code Copilot extension)
- Organization policy for third-party MCP servers now enforced for all users
- Warning displayed when MCP servers are blocked by allowlist enforcement
- Models always appear in picker; model names displayed where possible
- MCP servers in `.mcp.json` start correctly when working directory is git root
- Clipboard copy fixes for Windows with non-system `clip.exe`

### 1.0.10 — 2026-03-22

**Highlights:** Session management fixes, error feedback

- Session management stability improvements
- Improved error feedback for common failure scenarios
- Incremental fixes between v1.0.9 and v1.0.11

### 1.0.9 — 2026-03-21

**Highlights:** Usability and stability improvements

- Usability and stability improvements across CLI
- Bug fixes for session handling and terminal rendering

### 1.0.8 — 2026-03-19

**Highlights:** Session file restore fixes

- Fix session file restore issues on resume
- Incremental stability improvements

### 1.0.7 — 2026-03-17

**Highlights:** gpt-5.4-mini, customize mode, subagentStart hook, enhanced color contrast

- Add `gpt-5.4-mini` model support
- Add "customize" mode for section-level system prompt configuration
- Add `subagentStart` hook for injecting context into subagent prompts
- Improved CLI theme color contrast for readability
- User messages now have a subtle background for easier differentiation
- Tab bar uses more compact `[label]` style
- Double-Esc: first clears input, second triggers undo — hint shown after first Esc
- Branch indicator in header differentiates unstaged (`*`), staged (`+`), and untracked (`%`) files
- Session resume robustness improvements for sessions from older versions
- Experimental session SDK APIs: list and manage skills, MCP servers, and plugins
- Pro and trial users now see all entitled models in the model picker
- Fix CLI restart resending `-i/--interactive` prompt
- Fix Windows auto-update leaving incomplete packages

### 1.0.6 — 2026-03-14

**Highlights:** Filesystem and MCP fixes

- Case-insensitive filesystem handling improvements (fixes trusted folder prompts on macOS/Windows)
- MCP server startup fixes for various configurations
- Incremental stability improvements from v1.0.5

### 1.0.5 — 2026-03-13

**Highlights:** /pr command, /extensions, /version, @-mentions outside project, /diff syntax highlighting

- Introducing `/pr` to create and view PRs, fix CI failures, address review feedback, and resolve merge conflicts
- Add `/extensions` command to view, enable, and disable CLI extensions
- Add `/version` command to display CLI version and check for updates from within the session
- `@` file mentions now support paths outside the project: absolute paths (`@/usr/...`), home directory (`@~/...`), and relative parent paths (`@../...`)
- Syntax highlighting in `/diff` with support for 17 programming languages
- Send follow-up messages to background agents with the `write_agent` tool for multi-turn conversations
- Add experimental embedding-based dynamic retrieval of MCP and skill instructions per turn
- Add `preCompact` hook to run commands before context compaction starts
- `/changelog` supports `last <N>`, `since <version>`, and `summarize` to browse and summarize multiple release notes at once
- Toggling experimental mode with `/experimental on|off` automatically restarts the CLI
- Hooks config files that omit the version field are now accepted by the CLI
- Terminal title resets to default after running `/clear` or `/new`
- Block network (UNC) paths to prevent credential leakage via SMB authentication
- Setting claude-sonnet-4.6 as the default model is now preserved correctly
- Show a clear error when a classic PAT (`ghp_`) is set in environment variables
- Session reports an authentication error instead of hanging when the token is invalid

### 1.0.4 — 2026-03-11

**Highlights:** Adaptive themes, --reasoning-effort, configure-copilot agent, OpenTelemetry

- Add `--reasoning-effort` CLI flag to set reasoning effort level
- Add `configure-copilot` sub-agent for managing MCP servers, custom agents, and skills via the task tool
- Adaptive color engine with dynamic color modes and interactive theme picker
- Enables OpenTelemetry instrumentation for observability into agent sessions, LLM calls, and tool executions
- Replace `/pr open` with `/pr view [local|web]` to view PR status locally or open in browser
- Extensions can now be written as CommonJS modules (`extension.cjs`)
- Show loaded extensions count in the Environment loaded startup message
- Support `disableAllHooks` flag to disable all hooks from a configuration file
- Hooks can now request user confirmation before tool execution with 'ask' permission decision
- Path permission dialog offers a one-time approval option in addition to adding the path to the allowed list
- Show individual instruction file names in `/instructions` picker with [external] labels for injected files
- `/update` command automatically restarts to apply updates instead of requiring manual exit
- Add `session.shell.exec` and `session.shell.kill` RPC methods for streaming shell output
- OAuth authentication now handles Microsoft Entra ID and other OIDC servers reliably
- Autopilot mode stops continuing after API errors instead of looping indefinitely
- Terminal properly resets when CLI crashes, preventing shell corruption

### 1.0.3 — 2026-03-09

**Highlights:** Extensions (experimental), /restart, MCP from devcontainer.json

- Extensions are now available as an experimental feature — ask Copilot to write custom tools and hooks via `@github/copilot-sdk`
- Add `/restart` command to hot restart the CLI while preserving your session
- Read MCP server configuration from `.devcontainer/devcontainer.json`
- Document `GH_HOST`, `HTTP_PROXY`, `HTTPS_PROXY`, `NO_COLOR`, and `NO_PROXY` environment variables in help
- Add `--binary-version` flag to query the CLI binary version without launching
- Background task notifications display in timeline with expandable detail
- Type 'quit' to exit the CLI, in addition to 'exit'
- Add Windows Terminal support to `/terminal-setup` command
- `/reset-allowed-tools` now fully undoes `/allow-all` and re-triggers the autopilot permission dialog
- `/add-dir` directories persist across session changes like `/clear` and `/resume`
- Suppress `/init` suggestion when `.github/instructions/` contains instructions
- Rename `merge_strategy` config to `mergeStrategy` for consistency
- Trust safe `sed` commands to run without confirmation

### 1.0.2 — 2026-03-06 🏆

_Major version bump to celebrate General Availability!_

- Type `exit` as a bare command to close the CLI
- `ask_user` form submits with Enter and allows custom responses in enum fields
- Support `command` field as cross-platform alias for bash/powershell in hook configs
- Hook configurations accept `timeout` as alias for `timeoutSec`
- Fix handling of meta with control keys (including shift+enter from `/terminal-setup`)

### 0.0.423 — 2026-03-06

- Security: prompt users for shell commands with dangerous expansion/substitution
- Block `/share gist` for EMU and GHE Cloud users with clear error messaging
- Elicitation fields require Enter to confirm (✓ confirmed vs ❯ browsing cursor)
- MCP servers can request users to visit a URL for OAuth/API key flows
- Improved explore agent precision and large repository support
- Diff mode displays cleanly on Windows with CRLF line endings

### 0.0.422 — 2026-03-05

**Highlights:** GPT-5.4 model, reverse history search (Ctrl+R), JSONL output mode, startup hooks

- Add support for **GPT-5.4** model
- Display request ID in auth error messages
- Load personal hooks from `~/.copilot/hooks`
- Timeline shows question box; "Making best guess on autopilot" indicator
- Plugin cache auto-recovers from corruption
- Add `copy_on_select` config option for alt-screen
- CJK IME candidate windows at correct cursor position
- Mouse scroll in `/diff` alt-screen mode
- Add `/copy` command
- Add `--output-format json` for JSONL in prompt mode
- Press **Ctrl+R** for reverse incremental history search
- Startup prompt hooks to auto-submit prompts at session start
- Rename `launch_messages` → `companyAnnouncements`
- Rename `.github/copilot/config.json` → `settings.json`
- Support `enabledPlugins` in config for auto-install at startup
- Support installing plugins from `ssh://` URLs
- Session usage metrics persisted to `events.jsonl`

### 0.0.421 — 2026-03-03

**Highlights:** MCP Elicitations (experimental), AUTO theme, clickable PR links

- Autopilot permission dialog on first prompt, not on mode switch
- AUTO theme reads terminal's ANSI color palette directly
- Structured form input via MCP Elicitations (experimental)
- Plugin commands read `extraKnownMarketplaces` from `.claude/settings.json`
- Git hooks detect Copilot CLI via `COPILOT_CLI=1` env var
- Fix Python MCP server timeouts (buffered stdout)
- Display clickable PR reference in status bar
- Add `--plugin-dir` flag for local plugin loading
- Linux primary selection buffer support (middle-click paste)
- Markdown tables with proper column widths and Unicode borders

### 0.0.420 — 2026-02-27

- Auto-update now also updates the binary executable
- Plugin repos update correctly after force-pushes
- 502 errors retried automatically
- Type `#` to reference GitHub issues, PRs, and discussions

### 0.0.419 — 2026-02-27

**Highlights:** `/chronicle` command (experimental), external editor shortcut

- Add `/chronicle` command (standup, tips, improve) powered by session history
- Add **Ctrl+G** for editing prompts in external editor
- Add `--mouse`/`--no-mouse` flag
- Home/End keys for alt-screen scroll buffer
- MCP server env vars auto-included; npm-style server names supported

### 0.0.418 — 2026-02-25 🎉

**General Availability!**

- 🎉 Copilot CLI is now [generally available](https://github.blog/changelog/2026-02-25-github-copilot-cli-is-now-generally-available)
- Agent protected from accidentally killing itself
- Remove `--disable-parallel-tools-execution` flag

### 0.0.417 — 2026-02-25

- Add `/research` command for deep research with exportable reports
- Plugin agents and skills available immediately after install
- Alt+backspace registers correctly

### 0.0.416 — 2026-02-24

- Expanded `--help` with descriptions, examples, sorted flags
- Block third-party MCP servers when policy disallows
- Status line two-line layout on narrow terminals
- Undo operations always require confirmation

### 0.0.415 — 2026-02-23

- Add `show_file` tool for presenting code and diffs
- Env loading indicator for skills, MCPs, plugins
- Plan approval menu with model-curated actions
- `/mcp show` groups servers by User/Workspace/Plugins/Built-in
- Ctrl+A/E cycle through visual lines in wrapped input

### 0.0.414 — 2026-02-21

- Explore agent can use GitHub MCP tools
- Permission elevation dialog when accepting a plan with autopilot

### 0.0.413 — 2026-02-20

- Add support for **Claude Opus 4.6** (display heading content from reasoning)
- Increase LSP request timeout 30s → 90s
- Alt-screen mode enabled by default with `--experimental`
- Auto-migrate from claude-sonnet-4.5 to current default model
- Configurable status line via custom shell scripts

### 0.0.412 — 2026-02-19

**Highlights:** Cross-session memory (experimental), `/update` command, user-level instructions

- Add cross-session memory: ask about past work across sessions (experimental)
- Add `/update` command
- Add `exit_plan_mode` tool with plan approval dialog
- Support `~/.copilot/instructions/*.instructions.md` for user-level instructions
- Edit plan with Ctrl+Y; edit prompt with Ctrl+X Ctrl+E
- Double-click word / triple-click line selection in alt-screen
- `/fleet` mode dispatches more subagents in parallel
- Deprecate `gpt-5` model
- Sign Windows native prebuilds with Authenticode
- Add `--bash-env` flag
- `/clear` preserves agent mode

### 0.0.411 — 2026-02-17

- Add support for **Claude Sonnet 4.6**
- Autopilot mode and `/fleet` command available to all users
- Add `include_coauthor` config to control Co-authored-by trailer
- SDK APIs for plan mode, autopilot, fleet, workspace files
- Terminal bell rings once when agent finishes

### 0.0.410 — 2026-02-14

**Focus:** Memory optimization, Ctrl+Z suspend/resume

- Fixed multiple high memory usage issues (rapid logging, large sessions, rapid shell output)
- Add Ctrl+Z suspend/resume on Unix
- Page Up/Page Down in alt-screen
- Add `/init suppress` per repository
- Shell mode removed from Shift+Tab cycle (access via `!` only)
- Exit with Ctrl+D on empty prompt
- Shift+Enter newlines with Kitty keyboard protocol
- Add Copilot co-authored-by trailer to git commits

### 0.0.409 — 2026-02-12

- CLI integrates with VS Code (`/ide` command)
- Quick help overlay: press `?` for grouped shortcuts
- `/diff` uses full screen in alt-screen
- Include default plugin marketplaces (copilot-plugins, awesome-copilot)

### 0.0.408 — 2026-02-12

- Add `/streamer-mode`
- Mouse text selection in `--alt-screen`
- Large `!` command output no longer crashes

### 0.0.407 — 2026-02-11

**Highlights:** Alt-screen mode (experimental), `/instructions` command, permanent tool permissions

- Add experimental **alt-screen buffer mode** (`--alt-screen`)
- Add `/instructions` command to view/toggle custom instruction files
- Theme picker with live preview, colorblind/tritanopia variants
- Option to approve tool permissions permanently for a location
- Add workspace-local MCP via `.vscode/mcp.json`
- Tab cycles modes forward, Shift+Tab backward; shell is now a mode
- Streaming responses auto-retry on server errors

### 0.0.406 — 2026-02-07

- Add support for **Claude Opus 4.6 Fast (Preview)**
- Add `/changelog` command
- Commands from plugins translated into skills
- MCP tool responses include structured content (images, resources)

### 0.0.405 — 2026-02-05

- Plugins can bundle LSP server configurations
- `/experimental` shows help listing features

### 0.0.404 — 2026-02-05

- Add support for **Claude Opus 4.6**
- Add `/tasks` command for background task management
- Enable background agents for all users
- `/allow-all` and `/yolo` execute immediately

### 0.0.403 — 2026-02-04

- Security check preventing use of modules outside application bundle
- Reasoning summaries enabled by default
- Support comma-separated tools in custom agent frontmatter

### 0.0.402 — 2026-02-03

- ACP server supports agent and plan session modes
- Plugins can provide hooks for session lifecycle events

### 0.0.401 — 2026-02-03

- Support `.agents/skills` directory for auto-loading
- Support Claude-style `.mcp.json` format
- Add `copilot login` subcommand
- Add `agentStop` and `subagentStop` hooks
- `/diff` dual column layout with accurate line numbers

### 0.0.400 — 2026-01-30

**Highlights:** Autopilot mode (experimental), theme picker, MCP server instructions

- Add **autopilot mode** for autonomous task completion (experimental)
- Add `/theme` command with GitHub Dark/Light themes
- MCP server instructions support
- Remove bundled LSP servers (TypeScript, Python)
- Add fuzzy search to model picker
- Add `launch_messages` config for startup announcements
- Code Review tool handles large changesets (100-file limit)

### 0.0.399 — 2026-01-29

- Add `/diff` command to review session changes
- Add `/allow-all` and `/yolo` commands
- Add LSP tool for code intelligence (experimental)
- Undo/rewind to previous states with double-Esc
- Support `.claude/commands/` single-file commands
- Sessions get AI-generated names

### 0.0.398 — 2026-01-28

- Fix "Invalid session id" regression for agent shell calls

### 0.0.397 — 2026-01-28

- `/mcp show <server-name>` for server details
- Add `--acp` flag for Agent Client Protocol server mode
- Directories in `@`-mention autocomplete
- Content >30 KB auto-saved to workspace files

### 0.0.396 — 2026-01-27

**Highlights:** Agent creation wizard, `/init` command, plugin system

- Create custom agents through interactive CLI wizard
- Add `/init` command to generate Copilot instructions
- Add `/experimental` command and `--experimental` flag
- Add `/plugin install` (GitHub repos, URLs, local paths)
- Plugins can provide custom agents
- `preToolUse` hooks can deny/modify tool execution

### 0.0.395 — 2026-01-26

- Add commenting to `/diff` mode
- Plugin skills usable by agent
- Load local shell configuration in agent sessions

### 0.0.394 — 2026-01-24

- Add GHE Cloud (`*.ghe.com`) support in `/delegate`
- `/delegate` accepts optional prompt
- SDK supports infinite sessions with auto-compaction
- Press `/` to search sessions in `/resume`

### 0.0.393 — 2026-01-23

- Add Esc-Esc to undo file changes to any previous snapshot
- GHE Cloud remote custom agents support
- Show compaction status as timeline messages

### 0.0.392 — 2026-01-22

- Add `/plugin` command for marketplace management
- Add `/rename` command
- Edit tool displays diffs in timeline

### 0.0.390 — 2026-01-22

- Preserve extended thinking after compaction
- Enable steering during plan mode

### 0.0.389 — 2026-01-22

**Highlights:** MSI installer, OAuth MCP, `/diff` command, MIT license

- Add MSI installer for Windows
- MCP servers authenticate via OAuth 2.0 with auto token management
- Plugins can bundle MCP servers
- Invoke skills using `/skill-name` slash commands
- Add `/diff` command to review session changes
- Shell commands (`!`) run in parallel while agent works
- **Change license to MIT License**

### 0.0.388 — 2026-01-20

- Add `/review` command to analyze code changes
- `--enable-all-github-mcp-tools` flag for read-write GitHub MCP
- Redesign CLI header with branded mascot

### 0.0.387 — 2026-01-20

- Add `ask_user` tool for interactive clarification
- Add **plan mode** with dedicated panel

### 0.0.386 — 2026-01-19

- Add `/resume` command to switch sessions

### 0.0.385 — 2026-01-19

**Highlights:** Infinite sessions, memory, intent in terminal title

- Enable **infinite sessions** with automatic compaction checkpoints
- Combine all custom instruction files (not priority-based fallbacks)
- Display current intent in terminal tab title
- `store_memory` tool for repository memory

### 0.0.384 — 2026-01-16

**Highlights:** Extended thinking, memory injection, reasoning persistence

- Enable **extended thinking** for Anthropic Claude models
- Inject repo memories; add memory storage tool
- Add `&` prefix shortcut for `/delegate`
- Add `/cd` alias for `/cwd`
- Configure reasoning effort for GPT models
- Selecting "approve for session" auto-approves parallel requests of same type

### 0.0.382 — 2026-01-14

- Add support for **GPT-5.2-Codex**
- Add `--config-dir` flag

### 0.0.381 — 2026-01-13

- Add `--allow-all` and `--yolo` flags
- Shell mode history filters by prefix (`!git` + ↑)

### 0.0.380 — 2026-01-13

- Auto-compaction runs in background without blocking
- Inline feedback when rejecting tool permissions
- `web-fetch` rejects `file://` URLs

### 0.0.377 — 2026-01-08

- Large file messages encourage `view_range` incremental reading

### 0.0.376 — 2026-01-08

- Remote session loading via GraphQL ID
- Task tool subagents process images
- Large tool outputs written to disk

### 0.0.375 — 2026-01-07

- Add **Ctrl+T** to toggle reasoning summaries
- Add `--share` and `--share-gist` flags for non-interactive mode

### 0.0.374 — 2026-01-02

- Add `/compact` command and auto-compaction at 95% token limit
- **Built-in sub-agents** for exploring and managing tasks
- Built-in `web_fetch` tool

---

## 2025

### 0.0.373 — 2025-12-30

- Enable Copilot Spaces tools in GitHub MCP Server
- Tab completion for path args in `/cwd`, `/add-dir`

### 0.0.372 — 2025-12-19

- Add `/context` command (token usage visualization)
- Add `--resume` flag for remote sessions
- URL permission controls for shell commands
- Enable disabled models directly when selecting them

### 0.0.371 — 2025-12-18

- Normal text respects terminal default foreground color

### 0.0.370 — 2025-12-18

- Load CA certificates from system and environment
- Diff display uses configured git pager (delta, diff-so-fancy)
- SHA256 checksums published for CLI executables
- Add `--available-tools` and `--excluded-tools` flags

### 0.0.369 — 2025-12-11

- Add support for **GPT-5.2**

### 0.0.368 — 2025-12-10

- Add `grep` tool for Codex models
- Numpad keys work with Kitty protocol

### 0.0.367 — 2025-12-04

- **GPT-5.1-Codex-Max** now available

### 0.0.366 — 2025-12-03

- Add `infer` property for custom agent tool visibility
- CLI executables in GitHub release artifacts
- Add `apply_patch` toolchain for OpenAI Codex models

### 0.0.365 — 2025-11-25

- Add `--silent` option for scripting

### 0.0.364 — 2025-11-25

- Syntax highlighting for diffs

### 0.0.363 — 2025-11-24

- **Opus 4.5**, **GPT-4.1**, and **GPT-5-Mini** now available
- Image data paste prioritizes file contents over icons
- Support `GITHUB_ASKPASS` for authentication
- MCP servers work in `--prompt` mode

### 0.0.362 — 2025-11-20

- Paste image data from clipboard into CLI
- Shell commands excluded from Bash/PowerShell history

### 0.0.360 — 2025-11-18

- Fix file operations timing out on permission wait

### 0.0.359 — 2025-11-17

**Highlights:** Image drag & drop, `/share` command

- Image support via drag & drop and path pasting
- Add `/share` command (markdown file or GitHub gist)
- `copilot -p` no longer prompts for permissions
- Enable `USE_BUILTIN_RIPGREP` env var

### 0.0.358 — 2025-11-14

- Recovery: fix GPT-5.1, GPT-5.1-Codex, GPT-5.1-Codex-Mini availability

### 0.0.356 — 2025-11-13

- **GPT-5.1**, **GPT-5.1-Codex**, and **GPT-5.1-Codex-Mini** now available

### 0.0.355 — 2025-11-12

**Highlights:** Bundled ripgrep, self-documentation

- Agent can read its own `/help` and README for capability questions
- Bundled **ripgrep** with `grep` and `glob` tools
- Improved `.agent.md` parsing for VS Code custom agents

### 0.0.354 — 2025-11-03

- Support for MCP server tool notifications
- `COPILOT_GITHUB_TOKEN` env var (precedence over `GH_TOKEN`)
- `/delegate` command works without local changes
- Exit with nonzero code on `-p` mode LLM failures

### 0.0.353 — 2025-10-28

**Highlights:** Custom agents, `/delegate` command

- **Custom agents** from `~/.copilot/agents`, `.github/agents`, or org `.github` repo
- `/agent` slash command and `--agent` flag
- Add `/delegate` command to delegate tasks to Copilot coding agent (branch + PR)

### 0.0.352 — 2025-10-27

- Improve MCP tools with slashes

### 0.0.351 — 2025-10-24

- Major path detection improvements to reduce unnecessary permission prompts
- 👀 See you at GitHub Universe!

### 0.0.350 — 2025-10-23

**Highlights:** Curated GitHub MCP tools, bundled sharp

- Limited default GitHub MCP server tools to conserve context window
- Added `--enable-all-github-mcp-tools` flag
- Bundled `sharp` dependency (Windows startup fix)

### 0.0.349 — 2025-10-22

- **Parallel tool calling** enabled (with `--disable-parallel-tools-execution` opt-out)
- Add `/quit` alias for `/exit`
- Added temp directory to default allowed paths

### 0.0.348 — 2025-10-21

**Highlights:** Token-by-token streaming

- **Streaming output** enabled (`--stream off` to disable)
- Bundled `node-pty`
- Memory footprint improvements for large shell outputs

### 0.0.347 — 2025-10-20

- Fix incorrect PRU consumption stats display

### 0.0.346 — 2025-10-19

- Fix model config not accounted for in PRU estimation

### 0.0.345 — 2025-10-18

- Fix premium request overcounting bug

### 0.0.344 — 2025-10-17

- GitHub MCP server in prompt mode
- Detached process support in bash tool
- Session abort handling cleanup

### 0.0.343 — 2025-10-16

- Add **Haiku 4.5** model
- Add `--additional-mcp-config` flag (inline JSON or file)
- Shimmer effect on "Thinking..." indicator
- Prompt for `/terminal-setup` if needed

### 0.0.342 — 2025-10-15

**Highlights:** New session format, Kitty protocol default, multi-line input

- Overhauled session logging format (`~/.copilot/session-state`)
- **Kitty keyboard protocol** enabled by default → multi-line input via Shift+Ctrl
- `/terminal-setup` for VS Code multi-line support
- Non-interactive GHE logins via `GH_HOST`
- Persistent `log_level` config option

### 0.0.341 — 2025-10-14

- Add `/terminal-setup` command
- Model premium request multipliers in `/model` list

### 0.0.340 — 2025-10-13

- Removed "Windows support is experimental" warning
- Improved debugging with Copilot API request IDs
- Changed MCP env vars to literal values (use `${VAR}` for references)
- Prompt to approve new paths in `-p` mode

### 0.0.339 — 2025-10-10

- Improved MCP server argument input in `/mcp add`
- Kitty protocol fix for `u` paste issue (behind `COPILOT_KITTY` env var)

### 0.0.338 — 2025-10-09

- Kitty protocol moved behind `COPILOT_KITTY` env var due to regressions

### 0.0.337 — 2025-10-08

- MCP server name validation
- Ctrl+B / Ctrl+F cursor movement
- Multi-line input for Kitty protocol terminals

### 0.0.336 — 2025-10-07

**Highlights:** Major performance improvements

- **Proxy support** via HTTPS_PROXY/HTTP_PROXY regardless of Node version
- Significantly reduced token consumption and round trips
- Improved file write performance (especially Windows)
- Screen reader persistent preference prompt

### 0.0.335 — 2025-10-06

- File diffs shown in timeline by default
- Slash command argument hints
- Display improvements for narrow windows (<80 columns)

### 0.0.334 — 2025-10-03

- Compact paste display (>10 lines → `[Paste #1 - 15 lines]`)
- Context approaching ≤20% warning

### 0.0.333 — 2025-10-02

**Highlights:** Image support, shell bypass, `/usage` command

- **Image support** via `@`-mention
- Direct shell commands with `!` prefix
- Add `/usage` command (PRU stats, session time, code changes)
- Add `--continue` flag to resume last session

### 0.0.332 — 2025-10-01

- Switch to per-subscription Copilot API endpoints
- Fix `/user` commands across auth modes

### 0.0.331 — 2025-10-01

- Improved file read/edit timeline density
- Model list shows only accessible models
- Scrollbar in `@` file picker

### 0.0.330 — 2025-09-29

- Reverted default model back to **Sonnet 4** (4.5 not yet fully rolled out)

### 0.0.329 — 2025-09-29

**Highlights:** Sonnet 4.5, `/model` command

- Add **Claude Sonnet 4.5** as default model
- Add `/model` slash command
- Display current model above input
- Scrollable multi-line input (10-line limit)
- Glob matching in shell rules (`--allow-tool`, `--deny-tool`)
- Improved `/resume` interface with relative time

### 0.0.328 — 2025-09-26

_First version tracked in the public changelog._

- Improved error when blocked by organization policy
- Improved PAT error for missing "Copilot Requests" permission
- PowerShell parsing improvements

---

## Model Availability Timeline

| Date | Model | Event |
|------|-------|-------|
| 2025-09-29 | Claude Sonnet 4.5 | Added (briefly default) |
| 2025-10-16 | Claude Haiku 4.5 | Added |
| 2025-11-13 | GPT-5.1, GPT-5.1-Codex, GPT-5.1-Codex-Mini | Added |
| 2025-11-24 | Claude Opus 4.5, GPT-4.1, GPT-5-Mini | Added |
| 2025-12-04 | GPT-5.1-Codex-Max | Added |
| 2025-12-11 | GPT-5.2 | Added |
| 2026-01-14 | GPT-5.2-Codex | Added |
| 2026-02-05 | Claude Opus 4.6 | Added |
| 2026-02-07 | Claude Opus 4.6 Fast (Preview) | Added |
| 2026-02-17 | Claude Sonnet 4.6 | Added |
| 2026-02-19 | GPT-5 | Deprecated |
| 2026-03-05 | GPT-5.4 | Added |

---

## Key Feature Milestones

| Feature | Version | Date |
|---------|---------|------|
| Public Preview launch | 0.0.328 | 2025-09-26 |
| `/model` slash command | 0.0.329 | 2025-09-29 |
| Image support (`@`-mention) | 0.0.333 | 2025-10-02 |
| Token-by-token streaming | 0.0.348 | 2025-10-21 |
| Parallel tool calling | 0.0.349 | 2025-10-22 |
| Custom agents + `/delegate` | 0.0.353 | 2025-10-28 |
| Bundled ripgrep (`grep`/`glob` tools) | 0.0.355 | 2025-11-12 |
| `/share` command | 0.0.359 | 2025-11-17 |
| Auto-compaction + sub-agents | 0.0.374 | 2026-01-02 |
| Plan mode + `ask_user` | 0.0.387 | 2026-01-20 |
| `/review` command | 0.0.388 | 2026-01-20 |
| Plugin system + `/plugin` | 0.0.392 | 2026-01-22 |
| MIT License | 0.0.389 | 2026-01-22 |
| `/init` + agent creation wizard | 0.0.396 | 2026-01-27 |
| Autopilot mode (experimental) | 0.0.400 | 2026-01-30 |
| Alt-screen mode (experimental) | 0.0.407 | 2026-02-11 |
| VS Code integration (`/ide`) | 0.0.409 | 2026-02-12 |
| Cross-session memory (experimental) | 0.0.412 | 2026-02-19 |
| 🎉 General Availability | 0.0.418 | 2026-02-25 |
| `/research` command | 0.0.417 | 2026-02-25 |
| Major version bump → **1.0.2** | 1.0.2 | 2026-03-06 |
