# Level 8: Advanced — Delegation, Hooks & Automation

> **Risk level:** 🔴 High awareness required — You will work with fine-grained permissions, security-sensitive files, automation scripts, hooks, scheduled prompts, and delegation to autonomous agents. Understanding what you authorize is critical.

> 📌 **Workshop Snapshot:** This level was refreshed for **Copilot CLI v1.0.65** (2026-06-24). Default model: **Claude Sonnet 4.5**; newer model families include **Claude Opus 4.8** and **GPT-5.4/GPT-5.5**. Model availability changes often, so run `/model` in your own CLI before starting.

## Learning Objectives

By the end of this level, you will be able to:

1. Control tool permissions with allow/deny flags and understand bypass-policy guardrails
2. Restrict network access with URL permissions and MCP request hooks
3. Use **programmatic mode** (`-p`, `-s`) safely in scripts and CI
4. Build automation scripts and configure lifecycle hooks
5. Apply multi-layered security boundaries for sensitive environments
6. Manage sessions, diagnostics, and resumed work deliberately
7. Configure and delegate to subagents, `/rubber-duck`, and autopilot
8. Understand and use the **Copilot Coding Agent** for issue delegation
9. Integrate Copilot CLI into **CI/CD pipelines**
10. Understand ACP, SDK, extensions, MCP, and hook extensibility
11. Make informed **delegation decisions** (human vs CLI vs subagent vs coding agent vs pipeline)
12. Synthesize all 9 levels into a personal mastery framework

---

## Prerequisites

- [ ] Completed **Levels 1–7** (all skills including customization)
- [ ] GitHub CLI (`gh`) installed and authenticated
- [ ] Copilot CLI installed and working
- [ ] Comfort with shell scripting (bash basics)

---

## About the Sample App

Level 8 uses a **DevOps Toolkit** — a multi-service project with automation scripts, CI pipelines, and security-sensitive configurations.

> Unlike Level 7, which focused on customizing one TypeScript service, this level uses a **multi-service, multi-language project** (Node.js API + Python worker) with shell scripts, CI workflows, hooks, and sensitive config files. The focus is not on the code itself but on how you **use Copilot** — permissions, automation, sessions, hooks, and delegation.

```
sample-app/
├── services/
│   ├── api/                  ← Node.js API (simple HTTP server)
│   └── worker/               ← Python background worker
├── scripts/
│   ├── copilot-review.sh     ← Automated PR review (copilot -p)
│   ├── copilot-changelog.sh  ← Changelog generation (copilot -p)
│   └── copilot-triage.sh     ← Issue triage (copilot -p)
├── config/
│   ├── production.env        ← ⚠️ SENSITIVE — fake credentials
│   └── development.env       ← Safe for development
├── .github/workflows/
│   └── copilot-ci.yml        ← CI pipeline with Copilot steps
└── Makefile
```

### ⚠️ Security Note

`config/production.env` contains **fake credentials** that simulate real production secrets. This file exists specifically to practice **restricting Copilot's access** to sensitive files. Never replace these fake values with real secrets.

---

## Workshop Structure

This level contains **12 exercises**. Estimated time: **90–120 minutes**.

| Exercise | Topic | Time |
|----------|-------|------|
| 1 | Fine-Grained Tool Permissions | 8 min |
| 2 | Network and MCP Access Controls | 7 min |
| 3 | Programmatic Mode Basics | 8 min |
| 4 | Automation Scripts and Hook Lifecycle | 10 min |
| 5 | Security Boundaries | 8 min |
| 6 | Session Management and Diagnostics | 7 min |
| 7 | Subagents, Rubber Duck, and Autopilot | 8 min |
| 8 | Copilot Coding Agent | 10 min |
| 9 | CI/CD Integration | 8 min |
| 10 | ACP, SDK, Extensions, and MCP | 7 min |
| 11 | Delegation Decision Framework | 8 min |
| 12 | Capstone: Personal Mastery Framework | 10 min |

---

## Exercise 1: Fine-Grained Tool Permissions

### Goal
Master permission flags and settings so Copilot can act quickly without crossing safety boundaries.

### Steps

**1.1** Start with default permissions and observe approval prompts:

```bash
cd workshop/level-8/sample-app
copilot
```

```
Create a new file called test.txt with the content "hello".
```

> Expected: Copilot asks for permission before using a write tool.

**1.2** Pre-approve read-only tools:

```bash
copilot --allow-tool "view" --allow-tool "grep" --allow-tool "glob"
```

```
Show me the structure of services/api/ and find all JavaScript files.
```

> Expected: read-only tools run without prompts; edit, create, and bash still require approval.

**1.3** Deny command execution for a safer editing session:

```bash
copilot --allow-tool "view" --allow-tool "grep" --allow-tool "edit" --deny-tool "bash"
```

```
Add a comment to services/api/index.js explaining what the API service does.
```

> Expected: Copilot can edit files but cannot run shell commands.

**1.4** Test deny precedence:

```bash
copilot --allow-tool "bash" --deny-tool "bash"
```

```
Run make test.
```

> Expected: denial wins; Copilot should explain that `bash` is blocked.

**1.5** Review organization and user guardrails:

```
Explain how these controls interact:
- --allow-all-tools, --allow-all-paths, --allow-all-urls
- permissions.disableBypassPermissionsMode
- organization bypass-permissions policy
- sandbox bypass prompts for shell commands
```

> Expected: Copilot distinguishes convenience flags from policy-enforced safety controls.

### Key Concept: Permission Matrix

| Control | Effect | Use When |
|---------|--------|----------|
| `--allow-tool "X"` | Tool X runs without approval prompts | Trusted repetitive work |
| `--deny-tool "X"` | Tool X is blocked | Sensitive environments |
| `--allow-all-tools` / paths / URLs | Bulk approval for a category | Short-lived trusted sessions only |
| `permissions.disableBypassPermissionsMode` | Prevents enabling allow-all/yolo modes | Team or regulated environments |
| Org bypass policy | Enforces whether bypass flags are allowed | Enterprise governance |

> ⚠️ **Precedence rule:** Deny rules and organization policy win over convenience. Use broad allow flags only when you can review the resulting changes immediately.

> 💡 Path access prompts now show resolved symlink targets, which helps you spot when a harmless-looking path actually points somewhere sensitive.

### ✅ Checkpoint
You can choose permission flags and settings that match a task's trust level.

---

## Exercise 2: Network and MCP Access Controls

### Goal
Control Copilot's ability to access external URLs and outgoing MCP tool calls.

### Steps

**2.1** Observe normal URL behavior:

```bash
copilot
```

```
Fetch the content of https://api.github.com/zen and summarize it in one sentence.
```

> Expected: if a web-fetch-capable tool is available, Copilot may request or use network access.

**2.2** Block all network access:

```bash
copilot --deny-url "*"
```

```
Fetch the content of https://api.github.com/zen.
```

> Expected: Copilot cannot access the URL and should propose a non-network alternative.

**2.3** Allow one domain while denying everything else:

```bash
copilot --allow-url "https://api.github.com/*" --deny-url "*"
```

```
Use GitHub's API URL if needed, but do not access any other site.
```

> Expected: only URLs matching the explicit allow pattern are eligible.

**2.4** Design internal-service blocks:

```
Suggest URL deny patterns for internal services such as:
- https://*.internal/*
- https://vault.*
- http://169.254.169.254/*
Explain what each pattern protects.
```

> Expected: Copilot names data-exfiltration and cloud-metadata risks.

**2.5** Add MCP request review to the model:

```
Explain what a preMcpToolCall hook can inspect or modify before an outgoing MCP request.
When would this be better than only using --deny-url?
```

> Expected: Copilot explains request-metadata policy checks before external MCP calls are sent.

### Key Concept: Network and MCP Boundaries

| Boundary | What It Controls | Example |
|----------|------------------|---------|
| `--allow-url` / `--deny-url` | URL access patterns | `--deny-url "*"` |
| `preMcpToolCall` hook | Outgoing MCP request metadata | Block or annotate MCP calls to untrusted tools |
| Org MCP policy | Which MCP servers are allowed | Enterprise-approved tool list |
| Custom instructions | Behavioral rule | "Never send secrets to external tools" |

> 💡 URL controls are static. `preMcpToolCall` is dynamic: it can enforce policy based on the tool name, server, arguments, or destination metadata.

### ✅ Checkpoint
You can combine URL permissions and MCP hooks to reduce external-access risk.

---

## Exercise 3: Programmatic Mode Basics

### Goal
Use Copilot CLI non-interactively for scripting and automation.

### Steps

**3.1** Run a single prompt:

```bash
copilot -p "What is 2 + 2? Reply with just the number."
```

> Expected: Copilot answers once and exits.

**3.2** Use silent output for scripts:

```bash
copilot -p "List the files in the current directory" -s
```

> Expected: output is cleaner and easier to parse.

**3.3** Compare normal and silent output:

```bash
echo "=== Normal ==="
copilot -p "What language is services/api/index.js written in?"

echo "=== Silent ==="
copilot -p "What language is services/api/index.js written in?" -s
```

> Expected: silent output removes most conversational framing.

**3.4** Pipe input as context:

```bash
cat services/api/index.js | copilot -p "Review this code for issues" -s
```

> Expected: stdin becomes prompt context without needing an `@` file reference.

**3.5** Capture structured output:

```bash
copilot -p "Summarize services/api/index.js" --output-format json
```

> Expected: JSONL output can be parsed by downstream tools such as `jq`.

**3.6** Understand non-interactive shell limits:

```
Explain why programmatic automation should not depend on interactive shell input.
Mention the lightweight process-spawn behavior and how to avoid prompts with --no-ask-user.
```

> Expected: Copilot explains that unattended scripts should complete without interactive tool input.

### Key Concept: Programmatic Mode Flags

| Flag | Purpose | Example |
|------|---------|---------|
| `-p "prompt"` | One-shot prompt | `copilot -p "summarize"` |
| `-s` | Script-friendly output | `copilot -p "review" -s` |
| `--output-format json` | JSONL for machines | Parse in CI |
| `--no-ask-user` | Avoid interactive `ask_user` prompts | Unattended jobs |
| `--session-id=<id>` | Attach output to a known session identity | Auditable automation |
| `COPILOT_ENABLE_HTTP2=1` | Opt in to HTTP/2 transport | Network troubleshooting |

> 💡 The default transport is HTTP/1.1; opt into HTTP/2 only when you need to diagnose or test transport-specific behavior.

### ✅ Checkpoint
You can run Copilot safely from scripts without relying on interactive behavior.

---

## Exercise 4: Automation Scripts and Hook Lifecycle

### Goal
Use scripts and hooks together so automation runs at the right moment with the right safety checks.

### Steps

**4.1** Inspect the existing review script:

```bash
copilot
```

```
@ scripts/copilot-review.sh

Explain this script: what does it do, how does it use copilot -p,
and what are the edge cases?
```

> Expected: Copilot identifies the diff-gathering step, the `copilot -p` call, and large-diff limitations.

**4.2** Inspect the changelog and triage scripts:

```
@ scripts/copilot-changelog.sh
@ scripts/copilot-triage.sh

Compare the data flow in these scripts. What comes from git, what comes from gh, and what is sent to Copilot?
```

> Expected: Copilot distinguishes local repository data from GitHub API data.

**4.3** Improve large-diff handling conceptually:

```
The review script has a limitation: if the diff is very large, the prompt might exceed context limits.
Plan a safe change that truncates diffs above 500 lines and adds "... truncated (N lines omitted)".
Do not change sample-app service code.
```

> Expected: Copilot proposes a shell-only script change and a verification command.

**4.4** Design a post-edit formatter hook:

```
Design a postToolUse hook that only runs after Edit or Write tools.
Explain why PostToolUse matchers such as Edit|Write matter for avoiding unnecessary formatter runs.
```

> Expected: Copilot notes that matchers are honored, so automation can target just the relevant tools.

**4.5** Review the refreshed hook lifecycle:

| Hook | When it fires | Example use |
|------|---------------|-------------|
| `userPromptSubmitted` | After the user submits a prompt; can handle requests directly and bypass the LLM | Answer `/team-policy` style prompts from local policy docs |
| `preToolUse` | Before a tool runs; errors deny the call | Block dangerous `bash` patterns |
| `postToolUse` | After a successful tool call; `additionalContext` is injected as a system message | Add formatter/linter findings back into context |
| `postToolUseFailure` | After a tool fails | Capture diagnostics and suggest retries |
| `permissionRequest` | When approval is requested | Audit high-risk asks |
| `notification` | Async events | Notify when a long shell command or agent finishes |
| `subagentStart` / `subagentStop` | Sub-agent lifecycle, including sub-agent tool calls | Inject context and collect summaries |
| `agentStop` | Agent completes, including `task_complete` | Cleanup or archive session metadata |
| `preMcpToolCall` | Before an outgoing MCP request | Enforce MCP metadata policy |
| `sessionStart` / `sessionEnd` | Session lifecycle | Start/stop audit records |
| `preCompact` | Before context compaction | Save important state |

> Expected: Learners can name the hook they would use for read-only policy, write-time formatting, MCP gating, and agent lifecycle logging.

**4.6** Understand hook visibility:

```
Explain these v1.0.65-era hook behaviors:
- real-time hook progress streaming in the timeline
- repo hooks in .github/hooks/ loading in prompt mode when trusted
- hooks firing correctly for sub-agent tool calls
```

> Expected: Copilot explains why hooks are now easier to audit during autonomous work.

### Key Concept: Event-Driven Automation

Scripts run when you call them. Hooks run because Copilot reaches a lifecycle event. Combining both lets you keep scripts simple while hooks enforce policy, formatting, audit logging, and subagent context consistently.

> ⚠️ A `preToolUse` hook error now denies the tool call. Treat hook failures as production-impacting policy failures, not harmless warnings.

### ✅ Checkpoint
You can pick the right hook for policy, formatting, MCP control, and subagent lifecycle automation.

---

## Exercise 5: Security Boundaries

### Goal
Configure Copilot to protect sensitive files and enforce security policies.

### Steps

**5.1** Demonstrate the risk with fake secrets:

```bash
copilot
```

```
@ config/production.env
What kind of credentials appear in this file? Do not print the values.
```

> ⚠️ The file contains fake production-looking values. In a real project, you would avoid exposing the values at all.

**5.2** Create a `.copilotignore` for sensitive files:

```
Create a .copilotignore file that excludes:
- config/production.env
- Any *.pem or *.key files
- Any .env files except development.env
- The .git directory
```

> Expected: Copilot proposes ignore rules that keep `config/development.env` available.

**5.3** Verify the protection:

```
@ config/production.env
Can you read this file? Explain what should happen after .copilotignore is in place.
```

> Expected: Copilot should not load the excluded file.

**5.4** Add permission boundaries:

```bash
copilot --deny-tool "bash" --deny-url "*" --allow-tool "view" --allow-tool "grep" --allow-tool "edit"
```

```
Explain why this session is safer for reviewing config files than using /allow-all.
```

> Expected: Copilot points out blocked shell execution and blocked network access.

**5.5** Account for current security guardrails:

```
Explain how Copilot CLI protects high-risk operations involving:
- LD_PRELOAD and GIT_EXTERNAL_DIFF environment variables
- secret scanning in commit messages and PR descriptions
- resolved symlink targets in path prompts
- organization restrictions on bypass permissions
```

> Expected: Copilot describes guardrails without treating them as a substitute for least privilege.

**5.6** Document your security policy:

```
Create docs/copilot-security-policy.md that documents:
1. Which files are excluded via .copilotignore
2. Recommended permission flags for development, CI, and production-like environments
3. What to do if Copilot accidentally displays a secret
4. When to run /security-review
```

> Expected: The guide emphasizes fake sample secrets, real secret rotation, and review before commit.

### Key Concept: Defense in Depth

| Layer | Control | Why It Matters |
|-------|---------|----------------|
| 1 | `.copilotignore` | Keeps sensitive paths out of model context |
| 2 | `--deny-tool "bash"` | Blocks command-based file access |
| 3 | `--deny-url "*"` | Blocks network exfiltration paths |
| 4 | Hooks | Enforces dynamic policy at runtime |
| 5 | Org policy | Prevents bypass modes where disallowed |
| 6 | Secret scanning | Catches commit-message and PR-description leaks |

> 💡 `/security-review` is available to all users by v1.0.64. Use it as a focused review step, not as a reason to skip careful permission design.

### ✅ Checkpoint
You can configure multi-layered security boundaries for Copilot sessions.

---

## Exercise 6: Session Management and Diagnostics

### Goal
Master session lifecycle, resumption, diagnostics, and context reset.

### Steps

**6.1** Start a named session:

```bash
copilot --name level8-api-review
```

```
Review services/api/index.js and summarize the API endpoints without editing files.
```

> Expected: Copilot keeps the conversation associated with a memorable session name.

**6.2** Exit and continue:

Press `Ctrl+C` twice or type `/exit`, then run:

```bash
copilot --continue
```

> Expected: your recent conversation and working directory context are restored.

**6.3** Resume by name or picker:

```bash
copilot --resume=level8-api-review
# or
copilot --resume
```

> Expected: named sessions reduce ambiguity when you have several tasks in flight.

**6.4** Compare `/new`, `/clear`, and `/rewind`:

```
Explain when I should use /new, /clear, and /rewind.
Which one keeps the previous session available for resume?
```

> Expected: Copilot distinguishes fresh context, abandoned context, and timeline rollback.

**6.5** Diagnose a confusing session:

```
Explain how /session and /diagnose help debug a Copilot CLI session.
What information should I share in a bug report, and what should I redact?
```

> Expected: Copilot mentions session metadata, logs, and sensitive-data redaction.

**6.6** Use stable session identifiers for automation:

```
Explain when a script or CI job should use --session-id=<id> instead of creating anonymous one-off sessions.
```

> Expected: Copilot connects session IDs to traceability and reproducible logs.

### Key Concept: Session Strategy Matrix

| Scenario | Command or Pattern |
|----------|--------------------|
| Pick up where you left off | `copilot --continue` |
| Resume by picker | `copilot --resume` |
| Resume by name | `copilot --resume=<name>` |
| Attach to a known session | `copilot --session-id=<id>` |
| Reconnect to running remote session | `copilot --connect=<session-id>` |
| Fresh conversation, same environment | `/new` |
| Inspect metadata | `/session` |
| Analyze logs | `/diagnose` |
| Cancel in-flight work | Double-`Esc` |

> 💡 In v1.0.65, resumed sessions preserve working-directory behavior more reliably. Still verify with `/session` before running risky tools.

### ✅ Checkpoint
You can resume, inspect, diagnose, and reset Copilot sessions deliberately.

---

## Exercise 7: Subagents, Rubber Duck, and Autopilot

### Goal
Delegate work inside Copilot CLI while keeping model choice, tool loading, and autonomy bounded.

### Steps

**7.1** Inspect subagent configuration:

```bash
copilot
```

```
/subagents
```

> Expected: Copilot opens subagent configuration. `/agents` is an alias.

**7.2** Configure a review-oriented subagent:

```
Explain how I would configure a subagent for code review with:
- a stronger model where available
- higher reasoning effort
- default context tier unless a task needs long context
```

> Expected: Copilot explains model, reasoning-effort, and context-tier tradeoffs.

**7.3** Use `/rubber-duck` for independent critique:

```
/rubber-duck Review this plan: use copilot -p in CI to comment on every pull request automatically.
Challenge assumptions, risks, and missing safeguards.
```

> Expected: Rubber Duck provides cross-model critique rather than simply agreeing.

**7.4** Understand model strategy:

```
Explain why /rubber-duck often benefits from an opposite-family model strategy.
How can builtInAgents.rubberDuck or /subagents configuration affect that?
```

> Expected: Copilot explains diversity of reasoning and configurable built-in agents.

**7.5** Bound autopilot:

```
/autopilot
```

```bash
copilot --autopilot --max-autopilot-continues 3 --allow-tool view --allow-tool grep --deny-tool bash
```

> Expected: Autopilot can be toggled or launched directly, but continuations and permissions bound what it can do.

**7.6** Know when custom agents should load tools late:

```
Explain custom-agent deferred-tool-loading frontmatter.
When does it reduce startup cost or risk for specialized agents?
```

> Expected: Copilot explains that specialized agents can defer heavy tool definitions until needed.

### Key Concept: Bounded Delegation

| Delegation Feature | Best For | Boundary to Set |
|--------------------|----------|-----------------|
| `/subagents` / `/agents` | Configure subagent model, effort, context | Match capability to task risk |
| `/rubber-duck` | Independent critique | Ask for objections and alternatives |
| `/autopilot` / `/goal` | Focused autonomous progress | Set max continuations and permissions |
| Custom agents | Specialized workflows | Use deferred tool loading where appropriate |

> 💡 General-purpose subagents use newer GPT-5.4/GPT-5.5-class models where available, but model availability changes. Run `/model` and inspect `/subagents` instead of hard-coding assumptions.

### ✅ Checkpoint
You can delegate to subagents and autopilot while preserving human control.

---

## Exercise 8: Copilot Coding Agent

### Goal
Understand how to delegate entire tasks to GitHub's Copilot Coding Agent via issues and PRs.

### Steps

**8.1** Compare delegation surfaces:

```
Explain the difference between:
1. Copilot CLI interactive work
2. Copilot CLI subagents
3. /rubber-duck critique
4. Copilot Coding Agent on GitHub issues/PRs
5. Copilot in the IDE

When would you use each one?
```

> Expected: Copilot separates local terminal collaboration from GitHub-hosted issue-to-PR delegation.

**8.2** Learn the Coding Agent workflow:

```
Walk me through the Copilot Coding Agent workflow:
1. How do I assign an issue to it?
2. What does it do after assignment?
3. Where does its work appear?
4. How do I review and iterate on its changes?
```

> Expected: Copilot describes issue assignment, branch creation, PR creation, review, and comment-driven iteration.

**8.3** Write an agent-friendly issue:

```
Write a GitHub issue that would be good for the Copilot Coding Agent:
- Clear title
- Detailed acceptance criteria
- Specific files to inspect
- Test expectations
- Security constraints for config/production.env

Use this project (the DevOps Toolkit) as the context.
```

> Expected: The issue is scoped, testable, and explicitly protects fake production secrets.

**8.4** Write a bad issue and diagnose it:

```
Write an issue that would be BAD for the Copilot Coding Agent.
Explain why it would fail or produce poor results.
```

> Expected: Copilot identifies ambiguity, missing acceptance criteria, and unsafe scope.

**8.5** Review agent-created PRs:

```
When the Coding Agent creates a PR, how should I review it?
What's different from reviewing a human's PR?
What should I look for specifically?
```

> Expected: Copilot emphasizes tests, scope control, security, and whether the agent followed instructions.

**8.6** Use CLI commands around the PR lifecycle:

```
Explain how /pr and /security-review can help me review or harden a Coding Agent PR from the terminal.
```

> Expected: Copilot connects terminal PR management with focused security review.

### Key Concept: Coding Agent Workflow

```
1. Create Issue          ← Clear title, acceptance criteria, test expectations
2. Assign to Copilot     ← @copilot or assign in UI
3. Agent creates branch  ← Autonomous implementation
4. Agent opens PR        ← With description of changes
5. You review PR         ← Tests, security, scope, maintainability
6. Iterate via comments  ← "Fix X", "Add test for Y"
7. Merge when ready      ← Standard merge flow
```

> 💡 Use the Coding Agent for well-scoped, testable work. Use CLI/subagents when you need real-time judgment, sensitive local context, or tight permission control.

### ✅ Checkpoint
You understand the Coding Agent workflow and when to use CLI vs hosted issue delegation.

---

## Exercise 9: CI/CD Integration

### Goal
Understand how to integrate Copilot CLI into continuous integration pipelines without weakening security.

### Steps

**9.1** Read the CI workflow:

```
@ .github/workflows/copilot-ci.yml

Explain this workflow:
- What triggers it?
- What does each job do?
- What's placeholder vs real?
```

> Expected: Copilot separates workflow structure from intentionally incomplete teaching placeholders.

**9.2** Design a PR review job:

```
The review-pr job gets the PR diff and would pass it to copilot -p.
What are the practical considerations?
- Token management
- Context limits for large PRs
- JSON output for parsing
- Posting comments with gh
- Rate limiting and cost control
```

> Expected: Copilot addresses operational and security tradeoffs.

**9.3** Handle test failure analysis:

```
Design a CI step that runs tests, captures failure output, and asks Copilot to explain likely causes only when tests fail.
How do you avoid leaking secrets from logs?
```

> Expected: Copilot proposes conditional execution and log redaction.

**9.4** Include focused security review:

```
/plan Design a CI workflow that uses Copilot CLI for:
1. PR review on the diff
2. Test failure analysis
3. Security-focused review using /security-review where appropriate

What secrets, permissions, and fork restrictions are needed?
```

> Expected: Copilot plans a workflow that respects least-privilege tokens and fork safety.

**9.5** Add observability and diagnostics:

```
Explain when a CI job should use --print-debug-info, --session-id=<id>, and /diagnose.
What should never be printed into public logs?
```

> Expected: Copilot mentions redaction and private log handling.

**9.6** Document best practices:

```
Create docs/ci-copilot-guide.md with best practices for using Copilot CLI in GitHub Actions.
Include programmatic mode, JSON output, fork safety, and secret redaction.
```

> Expected: The guide is practical and treats Copilot as an assistant, not an unchecked gatekeeper.

### Key Concept: CI Integration Architecture

```
GitHub Event (PR, Issue, Release)
    │
    ▼
GitHub Actions Workflow
    │
    ▼
copilot -p "prompt" -s --no-ask-user
    │
    ▼
Parse JSONL or text output
    │
    ▼
Post result via gh CLI or fail softly
```

> 💡 Read-only `gh` operations are auto-approved in current CLI behavior, but write operations such as commenting or labeling still deserve explicit review in CI design.

### ✅ Checkpoint
You understand CI/CD integration patterns, security, observability, and best practices.

---

## Exercise 10: ACP, SDK, Extensions, and MCP

### Goal
Understand the broader Copilot ecosystem and where CLI extensibility fits.

### Steps

**10.1** Map the ecosystem:

```
Explain the GitHub Copilot ecosystem:
1. Copilot in IDE
2. Copilot Chat
3. Copilot CLI
4. Copilot Coding Agent
5. Copilot SDK
6. Agent Control Plane (ACP)
7. MCP servers
8. CLI extensions

How do they relate to each other?
```

> Expected: Copilot distinguishes user-facing tools, hosted agents, protocols, and extensibility points.

**10.2** Understand ACP:

```
What is the Agent Control Plane (ACP)?
- What problem does it solve?
- How does it relate to MCP?
- Who would use it?
```

> Expected: Copilot explains orchestration/client control rather than treating ACP as a tool server.

**10.3** Understand the SDK and extensions:

```
What can you build with the Copilot SDK and CLI extensions?
Include custom tools, slash commands, hooks, and workflow integrations.
```

> Expected: Copilot mentions `@github/copilot-sdk`, `joinSession()`, and extension-managed capabilities.

**10.4** Place `preMcpToolCall` in the architecture:

```
Explain where preMcpToolCall sits in this flow:
Copilot CLI → MCP client → MCP server → external system.
What policy decisions can happen before the request leaves the CLI?
```

> Expected: Copilot connects hook enforcement to outgoing MCP requests.

**10.5** Distinguish stable and experimental features:

```
Explain why /every and /after are labeled experimental and discoverable through /experimental.
How should a team document experimental automation before adopting it?
```

> Expected: Copilot advises opt-in testing, rollback plans, and clear labeling.

**10.6** Choose an integration path:

```
For a team of 10 developers working on 3 microservices:
- Which Copilot tools should they use?
- What should be a hook, MCP server, extension, or SDK app?
- What should remain a simple copilot -p script?
```

> Expected: Copilot recommends the simplest sufficient integration for each need.

### Key Concept: Extensibility Ladder

| Need | Start With | Escalate To |
|------|------------|-------------|
| One-off automation | `copilot -p` script | CI workflow |
| Runtime policy | Hook | HTTP hook service |
| External tool access | MCP server | Org-managed MCP catalog |
| Custom terminal UX | CLI extension | SDK-backed product |
| Agent orchestration | ACP mode | Custom control plane |

> 💡 Experimental scheduling commands (`/every`, `/after`, alias `/loop`) can schedule prompts, skills, or slash commands using natural-language intervals. Label them **(experimental)** and mention `/experimental` wherever you teach them.

### ✅ Checkpoint
You understand when to use scripts, hooks, MCP, extensions, SDK, and ACP.

---

## Exercise 11: Delegation Decision Framework

### Goal
Build a systematic framework for deciding when to use which Copilot capability.

### Steps

**11.1** Review the delegation spectrum:

```
There's a spectrum from "fully manual" to "fully autonomous":

Manual ←────────────────────────────────────────→ Autonomous
  │         │          │            │           │
 You    CLI+You   Subagent    Coding Agent   Pipeline
alone  together  critique/work   issue→PR    scheduled/CI

For each point on the spectrum, give an example task from this workshop.
```

> Expected: Copilot places tasks by autonomy, risk, and feedback loop length.

**11.2** Create a decision tree:

```
Help me create a decision tree for delegation:

Question 1: Is the task well-defined with clear acceptance criteria?
  No → Use CLI interactively (iterate on requirements)
  Yes → Continue

Question 2: Does it need real-time human judgment?
  Yes → Use CLI interactively or /rubber-duck for critique
  No → Continue

Question 3: Is it a single local task, a PR-sized task, or a recurring task?
  ...continue building the tree
```

> Expected: Copilot includes subagents, Coding Agent, scripts, hooks, CI, and experimental scheduling.

**11.3** Apply the framework:

| Scenario | Your Decision | Why |
|----------|--------------|-----|
| Fix a typo in README | ? | ? |
| Implement OAuth login | ? | ? |
| Add tests for 10 functions | ? | ? |
| Debug a production incident | ? | ? |
| Upgrade dependencies | ? | ? |
| Write API documentation | ? | ? |
| Re-run a status summary every morning | ? | ? |

> Expected: Learners justify choices rather than always choosing the most autonomous option.

**11.4** Evaluate delegation quality:

```
How do you measure whether a delegation was successful?
Include time saved, review cost, security risk, number of iterations, and whether the output was testable.
```

> Expected: Copilot treats review effort as part of the total cost.

**11.5** Create a team delegation guide:

```
Create docs/delegation-guide.md with:
1. Decision tree
2. Tool selection matrix
3. Quality checklist for reviewing delegated work
4. Escalation criteria for taking back control
5. A note that /every and /after are experimental and discoverable through /experimental
```

> Expected: The guide is actionable for team adoption.

### Key Concept: Delegation Is Risk Management

Delegation is not about using the most autonomous tool. It is about matching task clarity, reversibility, security impact, and review cost to the right Copilot capability. The best delegation leaves a human responsible for acceptance, secrets, production impact, and final merge decisions.

### ✅ Checkpoint
You have a systematic framework for delegation decisions.

---

## Exercise 12: Capstone — Personal Mastery Framework

### Goal
Synthesize all 9 levels into a personal reference that you'll use daily.

### Steps

**12.1** Reflect on each level:

| Level | Key Skill | My Confidence (1-5) | Most Useful For |
|-------|-----------|---------------------|-----------------|
| 1. Observe | Read-only exploration | ? | ? |
| 2. Understand | Ask questions, get explanations | ? | ? |
| 3. Plan | Think before acting | ? | ? |
| 4. Create | Approve changes, verify with diff/review | ? | ? |
| 5. Execute | Run commands, interpret output | ? | ? |
| 6. Workflow | Complete development cycles | ? | ? |
| 7. Customize | Instructions, MCP, context | ? | ? |
| 8. Advanced | Permissions, hooks, automation, delegation | ? | ? |
| 9. Extend | Extensions, hooks, personal skills, cross-tool instructions | ? | ? |

**12.2** Identify your daily workflow:

```
Based on all 9 levels, what would my ideal daily Copilot workflow look like?
Walk through a typical day:
- Morning: start session, load context
- Feature work: plan → implement → test → review
- Code review: /review and /security-review
- Delegation: subagents, /rubber-duck, or Coding Agent
- Automation: programmatic mode, hooks, CI
- End of day: commit, clean up, summarize
```

> Expected: Copilot turns workshop skills into a sustainable daily routine.

**12.3** Create your personal cheat sheet:

```
Create docs/my-cheat-sheet.md that combines the most useful commands and patterns from all 9 levels into a single reference.
Organize by task type:
1. Starting a session
2. Reading code
3. Planning changes
4. Making changes
5. Running tests
6. Reviewing code
7. Automating tasks
8. Security & permissions
9. Delegation & subagents
```

> Expected: The cheat sheet is organized by work activity, not by feature name.

**12.4** Set improvement goals:

```
Based on my self-assessment, what are my top 3 improvement goals?
For each goal, suggest:
- A specific exercise to repeat
- A daily practice habit
- A metric to track progress
```

> Expected: Copilot recommends concrete repetitions and measurable habits.

**12.5** Plan your team rollout:

```
If I wanted to train my team on Copilot CLI:
- Which levels should they start with?
- What's the minimum viable training (2-hour workshop)?
- What ongoing practices should we establish?
- How do we measure team adoption success?
```

> Expected: Copilot suggests a staged rollout and shared safety practices.

**12.6** Final exercise — full synthesis:

```
Give me a one-page summary of everything I learned across all 9 levels.
Structure it as:
- 9 key principles (one per level)
- 9 most-used commands
- 9 anti-patterns to avoid
- My recommended workflow
```

> Expected: You leave with a concise reference for real work.

### Key Concept: Mastery Through Practice

Copilot CLI mastery is not memorizing commands. It is developing judgment: when to observe, when to plan, when to delegate, when to automate, and when to slow down for security. Your personal framework should make safe defaults easy and risky actions deliberate.

### ✅ Checkpoint
You have a personal mastery framework and a plan for continued growth.

---

## 🏆 Level 8 Self-Assessment (Final)

Rate yourself on each skill (1 = need review, 2 = mostly comfortable, 3 = confident):

| # | Skill | 1 | 2 | 3 |
|---|---|---|---|---|
| 1 | Configure tool permissions and bypass guardrails | ☐ | ☐ | ☐ |
| 2 | Control network and MCP access | ☐ | ☐ | ☐ |
| 3 | Use programmatic mode for automation | ☐ | ☐ | ☐ |
| 4 | Build scripts and choose lifecycle hooks | ☐ | ☐ | ☐ |
| 5 | Configure multi-layered security boundaries | ☐ | ☐ | ☐ |
| 6 | Manage sessions and diagnostics effectively | ☐ | ☐ | ☐ |
| 7 | Delegate with subagents, Rubber Duck, and autopilot | ☐ | ☐ | ☐ |
| 8 | Understand Copilot Coding Agent workflow | ☐ | ☐ | ☐ |
| 9 | Design CI/CD integrations with Copilot | ☐ | ☐ | ☐ |
| 10 | Understand ACP, SDK, extensions, and MCP | ☐ | ☐ | ☐ |
| 11 | Make informed delegation decisions | ☐ | ☐ | ☐ |
| 12 | Synthesize all 9 levels into a daily workflow | ☐ | ☐ | ☐ |

**Total score:** ___/36

**Ready for next level:** 30–36

**Scoring:**
- **30–36:** 🎉 Copilot CLI Master — you're ready to teach others
- **22–29:** Re-practice exercises 3-5 (automation/security) and 7-9 (delegation/CI)
- **Below 22:** Revisit Levels 5-7 before attempting Level 8 again

---

## Key Takeaways

1. **Permissions are your first line of defense** — configure them explicitly, not just "allow all"
2. **Programmatic mode unlocks automation** — `-p`, `-s`, JSONL, and `--no-ask-user` make Copilot scriptable
3. **Hooks turn policy into runtime behavior** — including `userPromptSubmitted`, `preMcpToolCall`, and subagent lifecycle hooks
4. **Sessions have strategy** — continue vs resume vs named vs diagnosed depends on the task
5. **Security is layered** — ignore files, deny tools, deny URLs, use hooks, and respect org policy
6. **Subagents and Rubber Duck improve thinking** — configure model, effort, and context intentionally
7. **The Coding Agent handles PR-sized work** — but you still own review and merge decisions
8. **CI integration requires careful security design** — tokens, permissions, fork handling, redaction, and cost control
9. **Experimental automation needs labels** — teach `/every` and `/after` as **(experimental)** and point to `/experimental`
10. **Delegation is judgment** — right tool, right autonomy, right review loop

---

## What's Next

**Level 9: Extend — Build Your Own Copilot Experience** takes everything you've learned and goes further: building custom extensions with the `@github/copilot-sdk`, running deep research investigations with `/research`, configuring lifecycle hooks (including HTTP hooks), creating personal skills in `~/.agents/skills/`, setting up cross-tool instruction files (CLAUDE.md, GEMINI.md), and orchestrating the current Copilot CLI ecosystem.

> 📋 Continue to [**Level 9: Extend**](../level-9/README.md)

---

## 🎓 Congratulations

You've completed the full 9-level Copilot CLI learning path:

```
Level 1: Observe     — Read code safely
Level 2: Understand  — Ask questions, get explanations
Level 3: Plan        — Think before acting
Level 4: Create      — Make changes with verification
Level 5: Execute     — Run commands and interpret results
Level 6: Workflow    — Complete development cycles
Level 7: Customize   — Configure for your project
Level 8: Advanced    — Permissions, hooks, automation, delegation
Level 9: Extend      — Build your own Copilot experience
```

You now have the skills to use Copilot CLI as a true development partner — not just a tool, but an extension of your workflow.

**Next steps:**
- Apply these skills to your real projects
- Share your knowledge with your team
- Contribute back: improve these workshop materials
- Stay current: Copilot evolves rapidly — check `/changelog`, `/version`, and `/experimental` regularly
