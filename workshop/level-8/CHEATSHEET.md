# Level 8 Cheat Sheet — Advanced Delegation, Hooks & Automation

> Refreshed for **Copilot CLI v1.0.65** (2026-06-24). Model availability changes often — run `/model` before relying on a specific model.

## CLI Permission Flags

| Flag / Setting | Effect | Use Case |
|----------------|--------|----------|
| `--allow-tool "view"` | Auto-approve one tool | Trusted read-only exploration |
| `--deny-tool "bash"` | Completely block one tool | Sensitive environments |
| `--allow-all-tools` / `--allow-all-paths` / `--allow-all-urls` | Bulk-approve a permission category | Short trusted sessions only |
| `permissions.disableBypassPermissionsMode` | Prevent allow-all/yolo bypass mode | Team or regulated setups |
| `--allow-url "https://api.github.com/*"` | Allow matching URLs | Approved API access |
| `--deny-url "*"` | Block all URL access | Offline or high-security review |
| `--add-dir <path>` | Grant access outside cwd | Multi-repo work |
| `--disallow-temp-dir` | Forbid system temp directory usage | Stricter filesystem policy |
| `--reasoning-effort low\|medium\|high\|xhigh` | Set reasoning depth | Faster lookups vs deeper analysis |
| `--effort low\|medium\|high\|xhigh` | Shorthand for `--reasoning-effort` | Script-friendly effort tuning |
| `--no-ask-user` | Disable interactive `ask_user` prompts | Unattended programmatic runs |

> ⚠️ Deny rules and organization bypass policy win over broad allow flags. Path prompts show resolved symlink targets so you can detect unsafe path escapes.

### Common Permission Presets

```bash
# Read-only
copilot --allow-tool view --allow-tool grep --allow-tool glob \
        --deny-tool bash --deny-tool edit --deny-tool create

# Edit but no execute
copilot --allow-tool view --allow-tool edit --allow-tool grep \
        --deny-tool bash

# Production-like lockdown
copilot --deny-tool bash --deny-tool edit --deny-tool create \
        --deny-url "*"

# Bounded autopilot
copilot --autopilot --max-autopilot-continues 3 \
        --allow-tool view --allow-tool grep --deny-tool bash
```

## Programmatic Mode

```bash
# Basic one-shot prompt
copilot -p "Explain this file"

# Silent script-friendly output
copilot -p "Summarize this code" -s

# JSONL for machine parsing
copilot -p "Analyze this code" --output-format json

# Pipe stdin as context
cat file.py | copilot -p "Review this code" -s

# Avoid interactive prompts in automation
copilot -p "Summarize the diff" -s --no-ask-user
```

| Flag | Purpose |
|------|---------|
| `-p "prompt"` | Non-interactive single prompt |
| `-s` | Cleaner script output |
| `--output-format json` | JSONL output for programmatic integrations |
| `--session-id=<id>` | Attach automation to a known/auditable session |
| `--print-debug-info` | Dump environment/config info for diagnostics; redact before sharing |
| `COPILOT_ENABLE_HTTP2=1` | Opt in to HTTP/2; default transport is HTTP/1.1 |

> 💡 Shell execution now uses lightweight process spawning rather than PTY-style interactive input. Design scripts so they do not depend on interactive shell follow-up.

## Session Management

| Command | Effect |
|---------|--------|
| `copilot` | New session |
| `copilot --name <name>` | Start a named session |
| `copilot --continue` | Resume recent session |
| `copilot --resume` | Pick from recent sessions |
| `copilot --resume=<name>` | Resume by name |
| `copilot --connect=<session-id>` | Connect to a running session |
| `copilot --session-id=<id>` | Use a stable ID for automation/log correlation |
| `/session` | Show session metadata |
| `/diagnose` | Analyze session logs |
| `/new` | Fresh conversation while preserving environment |
| `/clear` | Clear current context |
| `/rewind` (alias `/undo`) | Timeline rollback; experimental behavior may evolve |
| Double-`Esc` | Cancel in-flight work |
| `Ctrl+C` × 2 / `/exit` | Exit session |

## Hooks

| Location | Scope |
|----------|-------|
| `~/.copilot/hooks` | Personal hooks |
| `.github/hooks/` | Trusted repository hooks; load in prompt mode when trusted |
| Settings/config files | User or workspace hook configuration |
| Plugin / extension bundle | Distributed hooks |
| HTTP endpoint | Central policy or audit service |

### Refreshed Hook Table

| Hook | When It Fires | Use Case |
|------|---------------|----------|
| `userPromptSubmitted` | User prompt arrives; can handle directly and bypass the LLM | Local policy answers, command routers |
| `preToolUse` | Before a tool runs; hook errors deny the call | Block dangerous shell or path patterns |
| `postToolUse` | After successful tool use; `additionalContext` is injected as a system message | Feed formatter/linter output back to Copilot |
| `postToolUseFailure` | After failed tool use | Capture diagnostics, retry hints, alerts |
| `permissionRequest` | Approval prompt appears | Audit or route high-risk permission asks |
| `notification` | Async shell/prompt/agent events | Desktop, Slack, or timeline notifications |
| `subagentStart` / `subagentStop` | Subagent lifecycle, including subagent tool calls | Inject context and collect summaries |
| `agentStop` | Agent completes, including `task_complete` | Cleanup, summaries, telemetry |
| `preMcpToolCall` | Before outgoing MCP request metadata leaves the CLI | Enforce MCP server/tool policy |
| `sessionStart` / `sessionEnd` | Session lifecycle | Audit start/stop, leases |
| `preCompact` | Before context compaction | Save state before compression |

> 💡 Real-time hook progress streams in the timeline. PostToolUse matchers such as `Edit|Write` are honored, so formatters run only after target tools.

## Security — Defense in Depth

| Layer | Control |
|-------|---------|
| 1 | `.copilotignore` excludes sensitive paths |
| 2 | `--deny-tool bash` blocks command-based reads |
| 3 | `--deny-url "*"` blocks network access |
| 4 | Hooks enforce dynamic runtime policy |
| 5 | Org MCP and bypass policies enforce enterprise rules |
| 6 | Secret scanning checks commit messages and PR descriptions |
| 7 | `/security-review` provides focused review |

```gitignore
# Credentials
config/production.env
*.pem
*.key
.env.production

# Secrets
**/secrets/
**/credentials/

# Safe examples
!config/development.env
!.env.example
```

> ⚠️ Level 8's `config/production.env` contains fake secrets for practice. Never replace them with real credentials.

## Subagents, Rubber Duck, and Autopilot

| Feature | Purpose | Notes |
|---------|---------|-------|
| `/subagents` | Configure subagent model, reasoning effort, and context tier | `/agents` is an alias |
| `/rubber-duck` | Independent cross-model critique | Configure via `builtInAgents.rubberDuck` or `/subagents` |
| `/autopilot` | Toggle/focus autonomous mode | `/goal` is an alias |
| `--max-autopilot-continues N` | Bound autonomous continuation count | Default is 5 |
| `deferred-tool-loading` | Custom-agent frontmatter to load tools later | Reduces startup cost/risk |

> 💡 General-purpose subagents use GPT-5.4/GPT-5.5-class models where available. Always verify with `/model` and `/subagents`.

## Experimental Scheduling

| Command | Status | Purpose |
|---------|--------|---------|
| `/every <schedule> <prompt/skill/command>` | **(experimental)** | Repeat work on a natural-language cron/calendar schedule |
| `/after <duration> <prompt/skill/command>` | **(experimental)** | Run once after a delay |
| `/loop` | **(experimental)** | Alias for scheduling workflows |
| `beepOnSchedule` | **(experimental)** | Sound notification for scheduled runs |
| `/experimental` | Discovery | See and manage experimental features |

> ⚠️ Label scheduled automation **(experimental)** in docs and team guides. Include rollback plans before relying on it for important workflows.

## Copilot Coding Agent Workflow

```
1. Create Issue     ← clear title + acceptance criteria
2. Assign @copilot  ← agent starts working
3. Agent → Branch   ← implementation branch
4. Agent → PR       ← pull request with summary
5. You → Review     ← tests, security, scope
6. Iterate          ← comments request changes
7. Merge            ← human-owned final decision
```

| Good Issue | Bad Issue |
|------------|-----------|
| "Add GET /users endpoint with pagination" | "Make the API better" |
| Acceptance criteria included | No success definition |
| Specific files and tests named | "Figure it out" |
| Security constraints stated | Ignores secrets/config risk |

## CI/CD Integration

```yaml
# Pattern: use copilot -p in a least-privilege job
- name: AI Review
  run: |
    DIFF=$(git diff origin/main...HEAD)
    copilot -p "Review this diff for correctness and security: $DIFF" \
      -s --no-ask-user --output-format json > review.jsonl
```

| Concern | Practice |
|---------|----------|
| Fork PRs | Avoid privileged tokens on untrusted code |
| Large diffs | Truncate or summarize before prompting |
| Logs | Redact secrets; avoid public debug dumps |
| Output | Prefer JSONL when downstream steps parse responses |
| Diagnostics | Use `--print-debug-info`, `/session`, `/diagnose` carefully |
| Security | Add `/security-review` for focused review |

## Extensibility Ladder

| Need | Start With | Escalate To |
|------|------------|-------------|
| One-off automation | `copilot -p` script | CI workflow |
| Runtime policy | Hook | HTTP hook service |
| External tool access | MCP server | Org-managed MCP catalog + `preMcpToolCall` |
| Custom terminal UX | CLI extension | SDK-backed product |
| Agent orchestration | `copilot --acp` | Custom control plane |

## Delegation Decision Tree

```
Is the task clear and testable?
├── No → CLI interactive; refine requirements
└── Yes → Does it need real-time judgment?
    ├── Yes → CLI interactive or /rubber-duck critique
    └── No → Is it PR-sized and well-scoped?
        ├── Yes → Copilot Coding Agent
        └── No → Is it recurring?
            ├── Yes → Script, hook, CI, or /every (experimental)
            └── No → CLI or configured subagent
```

## Complete Ecosystem

| Tool | Best For |
|------|----------|
| **CLI interactive** | Exploration, planning, coding with approvals |
| **CLI `-p`** | Scripts, CI, batch summaries |
| **Subagents** | Specialized local delegation |
| **`/rubber-duck`** | Independent critique |
| **Autopilot** | Bounded autonomous progress |
| **Coding Agent** | Issue-to-PR delegation |
| **MCP servers** | External tools and data sources |
| **Hooks** | Runtime policy, formatting, audit |
| **Extensions / SDK** | Custom tools, slash commands, product integrations |
| **ACP** | External clients controlling a Copilot CLI agent |

## 9 Key Principles

1. **Observe first** — read before writing
2. **Understand deeply** — ask why, not just what
3. **Plan before coding** — think, then implement
4. **Verify every change** — review diffs and tests
5. **Interpret, don't just run** — understand command output
6. **Follow the cycle** — plan → implement → test → review
7. **Configure for your project** — instructions and MCP shape behavior
8. **Delegate wisely** — permissions, hooks, subagents, and CI need boundaries
9. **Extend deliberately** — build custom experiences only when simpler patterns are insufficient
