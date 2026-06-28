# Level 7 Cheat Sheet — Customization & Configuration

## Custom Instructions Location

| Source | Location | Scope |
|--------|----------|-------|
| Organization | GitHub org settings (web UI) | All repos in org |
| Repository | `.github/copilot-instructions.md` | All contributors |
| Path-scoped | `.github/instructions/**/*.instructions.md` (with `applyTo`) | Files matching pattern |
| Repository (cross-tool) | `AGENTS.md` (git root & cwd) | All contributors |
| Repository (cross-tool) | `CLAUDE.md`, `GEMINI.md` | Cross-tool compatibility |
| Personal (single file) | `~/.copilot/copilot-instructions.md` | Your sessions |
| Personal (modular) | `~/.copilot/instructions/**/*.instructions.md` | Your sessions |
| Env var | `COPILOT_CUSTOM_INSTRUCTIONS_DIRS` | Additional dirs you specify |
| Session | `--system-prompt` / `-A` flags / conversation | Current session only |

> **All instruction files COMBINE into a single system prompt — there is no priority/fallback hierarchy.** Use `applyTo` patterns in `*.instructions.md` files to scope path-specific guidance. Use `/instructions` to view and toggle which files are loaded.

> 💡 **Pattern-specific files:** `.instructions.md` files with `applyTo` are summarized in a table in the system prompt; the full body is loaded only when matching files are touched. Unquoted `applyTo` globs apply correctly in current Copilot CLI.

## Modern Settings Workflow

| Command / File | Purpose | Notes |
|----------------|---------|-------|
| `/settings` | Full-screen searchable settings dialog | Primary configuration workflow since 1.0.61 |
| `/settings KEY VALUE` | Inline settings update | Example: `/settings showTipsOnStartup false` |
| `Ctrl+E` in settings | Open active settings file in `$EDITOR` | Reviews `~/.copilot/settings.json` |
| `~/.copilot/settings.json` | User-editable settings | CamelCase preferred; written atomically |
| `~/.copilot/config.json` | Internal CLI state | Do **not** hand-edit |

> 💡 Settings migration preserves legacy snake_case keys rather than silently deleting them. Prefer camelCase for new settings.

### Useful Settings Keys

| Setting | Purpose |
|---------|---------|
| `permissions.disableBypassPermissionsMode` | Disable bypass permissions mode |
| `builtInAgents.rubberDuck` | Control built-in Rubber Duck agent availability |
| `showTipsOnStartup` | Show/hide startup tips |
| `terminalProgress` | Configure terminal progress display |
| `beepOnSchedule` | Audible cue for scheduled work |
| `tabs` | Configure home-tab visibility and order |
| HTTP(S) proxy setting | Route CLI traffic through a corporate proxy |
| `statusLine` | Configure statusline/footer details |
| `effortLevel` | Default reasoning effort where supported |

## Writing Good Instructions

```markdown
# Good — specific, actionable, with examples
- Use `AppError.badRequest("message", "ERROR_CODE")` for 400 errors
- Import the logger: `import { logger } from '../utils/logger'`
- Never use `console.log` — always use `logger.info()` with context

# Bad — vague, no examples
- Handle errors properly
- Use the logger
- Follow best practices
```

### Instruction Template

```markdown
## Project: [Name] ([Language] + [Framework])

### Code Style
- [naming convention]
- [import style]
- [const vs let rules]

### Error Handling
- [error class/pattern]
- [what NOT to do]

### API Responses
- [response wrapper type]
- [pagination pattern]

### Testing
- [test framework + style]
- [what NOT to do]

### Architecture
- [layer descriptions]
- [what goes where]

### Excluded Files
- [directories to ignore]
```

## `.copilotignore` Syntax

```gitignore
# Auto-generated
generated/
dist/
build/

# Third-party
node_modules/
vendor/

# Large / irrelevant
package-lock.json
yarn.lock
*.map
*.min.js
coverage/

# Data
*.sql
*.csv
*.sqlite
```

## Context Optimization

| Task | Load These | Skip These |
|------|-----------|------------|
| New service function | Service file + model file | Routes, middleware |
| New route handler | Route file + service file | Utils, models |
| New test | Test file + source file | Other tests |
| Bug fix | Buggy file + its test | Unrelated files |
| Refactoring | File being refactored | Everything else |

## MCP Configuration

```json
// .mcp.json (git root) or .github/mcp.json (workspace-level)
{
  "mcpServers": {
    "server-name": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-name"],
      "env": {},
      "auth": { "redirectPort": 33418 },
      "deferTools": false
    }
  }
}
```

### Active config sources (v1.0.65)

| Scope | Location | Notes |
|-------|----------|-------|
| Workspace | **`.mcp.json` (git root)** | Shared repository MCP config |
| Workspace | **`.github/mcp.json`** | Shared repository MCP config, auto-loaded since 1.0.61 |
| User | `~/.copilot/mcp-config.json` | Override `~/.copilot/` via `COPILOT_HOME` |
| Per-session | `--additional-mcp-config <json>` flag | Inline / one-shot config |
| Built-in | Bundled with CLI | Disable via `--disable-builtin-mcps` |

> ⚠️ **Not read by current Copilot CLI:** `.vscode/mcp.json`, `.devcontainer/devcontainer.json`, and legacy `.github/copilot/mcp.json`. Migrate legacy config to `.mcp.json` or `.github/mcp.json`.

| MCP Command | Purpose |
|-------------|---------|
| `/mcp` | Show configured MCP servers; registry search/install is **experimental** and enabled via `/experimental` |
| `/mcp show` | Groups servers by User/Workspace/Plugins/Built-in |
| `/mcp add` | Guided server install when available |
| `/mcp auth` | Re-authenticate OAuth MCP servers |
| `/mcp reload` | Reload MCP configuration without restarting |
| `copilot mcp` | Top-level MCP management subcommand |
| MCP config form `Ctrl+S` | Save and start the server |

> 💡 **MCP details:** stdio servers show type `stdio`; `auth.redirectPort` pins OAuth callback ports; `deferTools` keeps selected server tools always available even with tool search; GitHub MCP can omit tools replaceable by `gh` when `gh` is on `PATH`.

## Session, Settings & Environment Commands

| Command / Shortcut | Effect |
|--------------------|--------|
| `copilot` | New session |
| `copilot --continue` | Resume most recent session (prefers cwd) |
| `copilot --resume[=ID\|name\|prefix]` | Pick from recent sessions |
| `copilot --connect[=sessionId]` | Connect to a remote session |
| `/settings` | Search and edit user settings |
| `/settings KEY VALUE` | Set one user setting inline |
| `/clear` | Abandons current session; use `/new` to keep it backgrounded |
| `/new` | Fresh conversation, keeps current session backgrounded |
| `/context` | Show loaded context |
| `/env` | Show loaded environment: instructions, MCP, skills, agents, plugins |
| `/instructions` | View/toggle loaded instruction files |
| `/ask` | Quick side question — doesn't add to history |
| `/research` | Deep research using GitHub search + web sources |
| `/sidekicks` | View running sidekick agents |
| `/fleet` | Enable fleet mode for parallel subagent execution |
| `/tasks` | View and manage tasks (subagents and shell commands) |
| `/chronicle` | Session history tools and insights |
| `/rewind` (alias `/undo`) | Timeline picker — **experimental**, enable with `/experimental` |
| `/session` | Session metadata and management |
| `/share` | Share session; supports `html` export |
| `/copy` | Copy last response to clipboard |
| `/restart` | Hot-restart CLI preserving current session |
| `/update` (alias `/upgrade`) | Update CLI; honors configured channel |
| `/version` | Display CLI version and check for updates |
| `/extensions` | View, enable, or disable CLI extensions |
| `/keep-alive` | Prevent system sleep during long runs |
| `/streamer-mode` | Hide preview model names + quota for streaming/screen-sharing |
| `/statusline` (alias `/footer`) | Customize statusline items |
| `/terminal-setup` | Configure shell integration |
| `/model` | Show live model list; default snapshot: Claude Sonnet 4.5, Opus 4.8 available |
| Type `/` | Open slash-command picker |
| `Ctrl+S` in prompt input | Stash/pop current prompt |
| `Esc Esc` | Cancel in-flight work |
| `Ctrl+C × 2` / `Ctrl+D` | Exit |
| `Ctrl+X → B` | Move current task/shell to background |
| `Ctrl+X → O` | Open most recent link |

## Prompt Templates

### New Service Function
```
@ [service-file] @ [model-file]
Add a [functionName] function to [service-file]:
- [requirement 1]
- [requirement 2]
Follow error handling and logging conventions from instructions.
```

### New Endpoint
```
@ [route-file] @ [service-file]
Add a [METHOD] /api/[path] endpoint:
- Validate with [schema]
- Call [serviceFunction]
- Return respondSuccess/respondPaginated
```

### Bug Fix
```
@ [buggy-file] @ [test-file]
Bug: [description]
1. Explain the root cause
2. /plan the fix
3. Implement
4. Write regression test
5. /diff then /review
```

## Hooks

| Hook / Config | Purpose |
|---------------|---------|
| `userPromptSubmitted` | Run when user submits a prompt; can handle requests directly and bypass the LLM |
| `sessionStart` / `sessionEnd` | Session lifecycle |
| `preToolUse` | Run before a tool executes |
| `postToolUse` | Run after a successful tool call |
| `postToolUseFailure` | Run after a tool error |
| `preMcpToolCall` | Run before an MCP tool call |
| `permissionRequest` | Run when a permission prompt is shown |
| `notification` | Async on shell complete / prompt / agent done |
| `subagentStart` / `subagentStop` | Subagent spawn / completion |
| `agentStop` | Agent completion lifecycle |
| `preCompact` | Run before context compaction |
| HTTP hooks | POST JSON to a URL instead of running a local command |
| `disableAllHooks` | Disable all hooks from a config file without removing them |
| `ask` permission | Hook can request user confirmation before proceeding |

> 💡 Current hooks stream progress in real time where supported. Keep hooks fast and deterministic.

## Configuration ROI (setup priority)

1. 🔴 **Custom instructions** — 15 min setup, highest impact
2. 🔴 **`/settings` review** — 5 min, centralizes user preferences
3. 🟡 **`.copilotignore`** — 5 min, cleaner context
4. 🟡 **Prompt templates** — 10 min, team consistency
5. 🟢 **MCP servers** — 20 min, project-dependent
6. 🟢 **Terminal setup** — 2 min, nice-to-have

## Tips

- **Test instructions by generating code** — don't assume, verify
- **Iterate on instructions** — every convention violation = add/clarify instruction
- **Context is a budget** — load minimum needed, not everything
- **Use `/settings` first** — edit JSON only when you need review/editor ergonomics
- **Audit quarterly** — conventions and CLI behavior evolve
- **`@` paths:** File mentions support `@~/`, `@../`, and `@/abs/` paths
- **Settings vs config:** Edit via `/settings` or `~/.copilot/settings.json`; never hand-edit `~/.copilot/config.json`
