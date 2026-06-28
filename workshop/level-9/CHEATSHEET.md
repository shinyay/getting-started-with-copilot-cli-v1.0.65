# Level 9 Cheat Sheet — Build Your Own Copilot Experience

## Extensions

| Command / Pattern | Purpose | Example |
|-------------------|---------|---------|
| `/extensions` | List, enable, disable extensions | View all loaded extensions |
| `.github/extensions/<name>/extension.mjs` | Project extension location | ES module format required; discovered in git repos and folder-backed workspaces |
| `~/.copilot/extensions/<name>/extension.mjs` | User extension location | Available across all projects |
| Plugin-provided extensions | Marketplace plugin extensions | Installable with plugin marketplace (v1.0.62) |
| Session-scoped extensions / canvases | Current-session extension state | Created for one session (v1.0.62) |
| `import { joinSession } from "@github/copilot-sdk/extension"` | CLI extension entry point | Register tools, hooks, `slashCommands` |
| `/extensions reload` | Reload extensions after changes | Apply updates without restart |
| Extension logs | Per-extension diagnostics | Surfaced in `/extensions` / extension management (v1.0.55) |

## Copilot SDK vs CLI Extensions

| Use Case | Runtime | Languages |
|----------|---------|-----------|
| Copilot CLI extension | Node `extension.mjs` loaded by Copilot CLI with `joinSession()` | Node/TypeScript ES modules |
| Embedded Copilot agent in your app/service | Copilot SDK app integration (GA at Build 2026) | Node/TypeScript, Python, Go, .NET, Rust, Java |

> 📋 Keep Level 9 extension examples in Node `.mjs`; use the multi-language SDK when embedding Copilot into your own application or service.

## Research, Sessions & PR Workflow

| Command / Pattern | Purpose | Example |
|-------------------|---------|---------|
| `/research <topic>` | Deep research with GitHub search + web | Produces exportable reports with citations |
| `/sidekicks` | View running parallel sub-agents (sidekicks) | Visibility into fleet/delegated work |
| `/chronicle standup|search|cost-tips` | Session history, search, and usage insights | Standups and cost tips (v1.0.49/v1.0.51/v1.0.63) |
| `/share` | Share session (text export) | `/share` for default share |
| `/share html` | Share session as self-contained HTML | Rich exportable session log |
| `/fork` (`/branch`) | Fork the current session | Branch/alternative investigation path |
| `/diagnose` | Analyze session logs | Troubleshoot session or extension behavior |
| `/pr` | Create PR from current changes | AI-generated description |
| `/pr view [local\|web]` | View PR status and checks | Monitor CI/CD |
| `/pr fix` | Fix CI failures in PR | Analyze logs + apply fixes |
| `/research` → `/plan` → implement → `/pr` | Full research-to-PR chain | Complete workflow |

## Custom Agents

| Feature | Purpose | Since |
|---------|---------|-------|
| Recursive `.github/agents` discovery | Find custom agents below repo root | v1.0.55 |
| Nested `.github/agents` and `.claude/agents` | Discover agents when starting from subdirectories | v1.0.62 |
| `deferred-tool-loading` frontmatter | Delay tool loading for lighter custom-agent prompts | v1.0.52 |
| `/subagents` (`/agents`) | Configure subagent model, reasoning effort, and context tier | v1.0.62 |

## Hooks System

| Hook Type | When It Fires | Use Case |
|-----------|---------------|----------|
| `sessionStart` / `sessionEnd` | Session lifecycle (once per session, v1.0.22) | Init project state, cleanup |
| `preCompact` | Before context compaction | Save summary, archive context |
| `subagentStart` | When a subagent spawns; can return `additionalContext` | Inject project context into subagents |
| `agentStop` / `subagentStop` | When agent / subagent completes, including task_complete | Cleanup, notifications |
| `preToolUse` | Before tool execution (full-regex matcher fixed in v1.0.36) | Validation, safety checks |
| `postToolUse` | After **successful** tool call only (since v1.0.15) | Audit, telemetry |
| `postToolUseFailure` (v1.0.15) | After a tool call fails | Error capture, recovery hints |
| `permissionRequest` (v1.0.16) | When a permission prompt is shown | Custom approval policy / logging |
| `notification` (v1.0.18) | Async events: shell complete, prompt, elicitation, agent done | OS notifications, dashboards |
| `preMcpToolCall` (v1.0.51) | Before an MCP tool call | MCP-specific policy and audit |
| `userPromptSubmitted` (v1.0.44) | When a user prompt is submitted; can directly handle | Deterministic prompt routing, context injection |

**HTTP hooks:** A hook entry can be an HTTP endpoint instead of a local command — Copilot CLI POSTs the JSON payload to the URL. Useful for centralized policy/audit services. Hook progress can stream while long-running hooks execute (v1.0.55).

**Disable temporarily:** set `disableAllHooks: true` in settings (no need to remove entries).

## Skills & Personal Directory

| Location | Scope | Discovery |
|----------|-------|-----------|
| Project skills | Repository-level | Highest precedence for this repo |
| Plugin directory skills | Installed plugin scope | Precedence after project skills |
| `~/.agents/skills/` | User-level, cross-tool | Personal skills shared across compatible agent tools |
| Custom / added skills | Added by command, file, URL, or directory | Lower precedence than project/plugin/personal |
| Bundled built-in | Ships with the CLI | Always available; no install required |

> 💡 Use `copilot skill` or `/skill` to list, add, and remove skills. Argument-hint frontmatter (v1.0.64) improves invocation UX. Precedence: project > plugin-dir > personal > custom (v1.0.55).

## Cross-Tool Instructions

> ❗ **All instruction files COMBINE** into the system prompt — there is **no priority/fallback hierarchy**. Use `applyTo` patterns in `.instructions.md` files to scope path-specific guidance.

| File | Compatible With | Location |
|------|-----------------|----------|
| `.github/copilot-instructions.md` | Copilot CLI | Repo-wide |
| `CLAUDE.md` | Copilot CLI + Claude Code | Repo root (and cwd) |
| `GEMINI.md` | Copilot CLI + Gemini CLI | Repo root (and cwd) |
| `AGENTS.md` | Copilot CLI + Coding Agent | Repo root / `.github/` (and cwd) |
| `.github/instructions/**/*.instructions.md` | Copilot CLI (path-scoped via `applyTo`) | Repo, sent as table summary; full body loaded only for matching files (v1.0.35) |
| `$HOME/.copilot/copilot-instructions.md` | Copilot CLI personal | Per-user |
| `COPILOT_CUSTOM_INSTRUCTIONS_DIRS` | Copilot CLI | Env var listing additional dirs |

## Reasoning & Models

| Flag / Command | Purpose | Values |
|----------------|---------|--------|
| `--reasoning-effort` (alias `--effort`, v1.0.10) | Control AI thinking depth | `low`, `medium`, `high`, `xhigh` |
| `Ctrl+T` | Toggle reasoning display | Show/hide thinking process |
| `/model` | Switch AI model | Run `/model` for current availability. Snapshot: default **Claude Sonnet 4.5**, Claude Opus 4.8, GPT-5.4/5.5, and `auto` |

## MCP Advanced

> ❗ **Workspace MCP config sources:** Copilot CLI auto-loads both `.mcp.json` at the git root and `.github/mcp.json` (added v1.0.61). `.vscode/mcp.json` and `.devcontainer/devcontainer.json` are **not read** by Copilot CLI. User config: `~/.copilot/mcp-config.json`.

| Feature | Description | Since |
|---------|-------------|-------|
| `.mcp.json` at git root | Workspace MCP source | v1.0.22 |
| `.github/mcp.json` | Additional auto-loaded workspace MCP source | v1.0.61 |
| `~/.copilot/mcp-config.json` | User-level MCP servers | (existing) |
| `copilot mcp` subcommand | Manage MCP servers from the shell | v1.0.21 |
| `/mcp` registry search/install | Browse and install MCP servers from the registry | v1.0.64 |
| `/mcp auth` | Re-authenticate OAuth MCP servers (device-code flow for headless/CI) | v1.0.15 |
| MCP sampling | Servers request LLM inference (with user approval) | v1.0.13 |
| `deferTools` | Keep server tools available even with tool search / deferred loading | v1.0.63 |
| Org policy enforcement | Enterprise MCP restrictions | v1.0.11 |
| `{{project_dir}}` | Template variable in config | v1.0.12 |
| Workspace servers gated by folder trust | Loaded only after trust confirmed | v1.0.10 |

## Themes & Personalization

| Command | Purpose |
|---------|---------|
| `/theme` | Interactive theme picker |
| `GitHub Dark` / `GitHub Light` / `Auto` | Theme options |
| OSC 8 hyperlinks | Clickable URLs in VS Code terminal (v1.0.12) |

## Experimental Features

| Feature | Status | Reminder |
|---------|--------|----------|
| `/every` and `/after` | **(experimental)** | Enable or inspect with `/experimental` |
| `/rewind` file restore | **(experimental)** | Enable or inspect with `/experimental` |
| `--worktree` / `-w` | **(experimental)** | Enable or inspect with `/experimental` |

## Level 9 Sample App Quick Reference

| File | Purpose |
|------|---------|
| `scaffolder/cli.py` | Main CLI entry point |
| `scaffolder/templates.py` | Template engine |
| `extensions/scaffolder-ext/extension.mjs` | Custom Copilot extension |
| `.mcp.json` | MCP configuration |
| `CLAUDE.md` | Cross-tool instructions (Claude) |
| `GEMINI.md` | Cross-tool instructions (Gemini) |
| `skills/scaffold-helper/SKILL.md` | Example skill definition |
