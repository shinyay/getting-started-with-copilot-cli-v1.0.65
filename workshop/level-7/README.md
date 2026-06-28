# Level 7: Customize — Make Copilot Work Your Way

> **Risk level:** 🟢 Low — You are configuring Copilot's behavior, not modifying production code. All configurations are additive and reversible.

## Learning Objectives

By the end of this level, you will be able to:

1. Write effective **custom instructions** (`.github/copilot-instructions.md`)
2. Test and refine instructions through iterative feedback
3. Optimize **context loading** with `@` references for precision
4. Create a **`.copilotignore`** to exclude irrelevant files
5. Build **reusable prompt templates** for your team
6. Understand what **MCP (Model Context Protocol)** servers are
7. Configure MCP servers from current workspace, user, and session sources
8. Manage **sessions** effectively (`--continue`, `--resume`)
9. Configure Copilot with the modern **`/settings`** workflow and terminal preferences
10. Work with **multi-project repositories** and context boundaries
11. Combine instructions across **organization**, **repository**, and **personal** levels
12. Audit and measure your Copilot configuration effectiveness

---

## Prerequisites

- [ ] Completed **Levels 1–6** (all workflow skills)
- [ ] Familiarity with the Event API sample app structure
- [ ] A GitHub account with Copilot access

---

## About the Sample App

Level 7 uses an **Event API** — a TypeScript Express application with specific conventions that benefit from custom Copilot instructions.

> Unlike Levels 1–6 which all used Python, this level switches to **TypeScript** to demonstrate that Copilot CLI customization (instructions, context, MCP) works across any language. The app has strong conventions (AppError, ApiResponse, logger) that Copilot should learn to follow through your custom instructions.

```
sample-app/
├── src/
│   ├── routes/events.ts        ← HTTP layer (routes only)
│   ├── middleware/              ← Error handler, validation (Zod)
│   ├── services/eventService.ts ← Business logic (AppError, logger)
│   ├── models/event.ts         ← Interfaces and types
│   └── utils/                  ← errors.ts, logger.ts, response.ts
├── tests/
│   └── eventService.test.ts    ← Jest tests (describe/it style)
├── generated/                  ← Large auto-generated files (exclude!)
│   ├── openapi.json            ← OpenAPI spec (~2KB)
│   └── schema.sql              ← Database schema
├── docs/
│   ├── architecture.md         ← Architecture overview
│   ├── starter-instructions.md ← Basic instructions (Exercise 1 start)
│   └── comprehensive-instructions.md ← Full instructions (answer key)
├── package.json
└── tsconfig.json
```

### Key Conventions (the ones you'll teach Copilot)

| Convention | Example |
|-----------|---------|
| Error handling | `AppError.badRequest("msg", "CODE")` — never plain `Error` |
| Responses | `respondSuccess(data)` — never raw JSON |
| Logging | `logger.info("msg", { context })` — never `console.log` |
| Validation | Zod schemas via `validateBody(schema)` middleware |
| Testing | `describe`/`it` blocks — never `test()` |
| Imports | Named imports — never `import *` |
| Naming | camelCase functions, PascalCase types |

---

## Workshop Structure

This level contains **12 exercises**. Estimated time: **75–100 minutes**.

| Exercise | Topic | Time |
|----------|-------|------|
| 1 | Writing Custom Instructions | 10 min |
| 2 | Testing & Refining Instructions | 8 min |
| 3 | Context Optimization with `@` | 7 min |
| 4 | Creating `.copilotignore` | 5 min |
| 5 | Building Prompt Templates | 7 min |
| 6 | Understanding MCP Servers | 7 min |
| 7 | Configuring MCP Servers | 8 min |
| 8 | Session Management | 7 min |
| 9 | Settings Dialog & Terminal Preferences | 7 min |
| 10 | Multi-Project Context | 7 min |
| 11 | Instruction Layering | 8 min |
| 12 | Configuration Audit | 7 min |

---

## Exercise 1: Writing Custom Instructions

### Goal
Create `.github/copilot-instructions.md` — the file that teaches Copilot your project's conventions.

### Steps

**1.1** Explore the codebase conventions:

```bash
cd workshop/level-7/sample-app
copilot
```

```
@ src/utils/errors.ts
@ src/utils/logger.ts
@ src/utils/response.ts

What conventions does this project follow for error handling, logging, and API responses?
```

**1.2** Read the starter instructions:

```
@ docs/starter-instructions.md

These are basic custom instructions. What's missing? 
Compare them to what you see in the actual code.
```

**1.3** Create the custom instructions file:

```
Based on the conventions you see in the codebase, create a 
.github/copilot-instructions.md file with comprehensive instructions.

Include sections for:
- Language & runtime
- Code style (naming, imports, const vs let)
- Error handling (AppError, factory methods, error codes)
- API responses (ApiResponse<T>, respondSuccess, respondPaginated)
- Logging (logger, never console.log, structured context)
- Validation (Zod, validateBody middleware)
- Testing (Jest, describe/it, beforeEach)
- Architecture (routes vs services vs models)
- Files to ignore (generated/, dist/)
```

**1.4** Compare with the comprehensive reference:

```
@ docs/comprehensive-instructions.md

Compare the instructions you generated with this reference.
What did you miss? What did you add that the reference doesn't have?
```

**1.5** Refine your instructions:

```
Update .github/copilot-instructions.md to incorporate anything 
important from the reference that we missed.
```

### Key Concept: Custom Instructions

| Aspect | Good Instruction | Bad Instruction |
|--------|-----------------|-----------------|
| Specificity | "Use `AppError.badRequest()` for 400 errors" | "Handle errors properly" |
| Examples | "Import as: `import { logger } from '../utils/logger'`" | "Use the logger" |
| Negative rules | "Never use `console.log`" | (omitting what NOT to do) |
| Context | "In route handlers, use `respondSuccess(data)`" | "Return JSON" |

> 💡 **User-level instructions:** You can also place instruction files at `~/.copilot/instructions/**/*.instructions.md` to apply personal conventions across all repositories — useful for preferences that follow you everywhere (e.g., "always explain before changing"). Use `/help` to see supported instruction paths and `/instructions` to view and toggle which instruction files are active in your current session.

> 💡 **Expanded instruction sources:** Copilot CLI recognizes additional instruction files beyond `.github/copilot-instructions.md`:
> - **`CLAUDE.md`** — Compatible with Claude Code; Copilot reads this too
> - **`GEMINI.md`** — Compatible with Gemini CLI; Copilot reads this too
> - **`AGENTS.md`** — Agent-specific instructions (in git root and cwd)
> - **`.github/instructions/**/*.instructions.md`** — Path-scoped via `applyTo`
> - **`COPILOT_CUSTOM_INSTRUCTIONS_DIRS`** — Environment variable pointing to additional instruction directories
>
> All of these **combine** into a single system prompt — there is no priority/fallback ordering. Pattern-specific `.instructions.md` files are summarized until their `applyTo` glob matches; unquoted `applyTo` globs apply correctly in current Copilot CLI.

> 💡 **Settings files:** Use `/settings` for Copilot CLI user settings. The user-editable file is `~/.copilot/settings.json`; `~/.copilot/config.json` is internal CLI state and should not be hand-edited.

### ✅ Checkpoint
You have a `.github/copilot-instructions.md` that encodes your project's conventions.

---

## Exercise 2: Testing & Refining Instructions

### Goal
Verify that Copilot actually follows your instructions, and refine them when it doesn't.

### Steps

**2.1** Test: ask Copilot to generate a new service function:

```
Add a "cancelEvent" function to eventService.ts that:
- Takes eventId and requesterId
- Checks only organizer can cancel
- Sets status to "cancelled"
- Returns the updated event
```

**2.2** Evaluate the generated code against your instructions:

| Check | Expected | Pass? |
|-------|----------|-------|
| Uses `AppError.unauthorized()` | ✓ | |
| Uses `logger.info()` not `console.log` | ✓ | |
| Returns `Event` type | ✓ | |
| Follows naming conventions | ✓ | |
| No `import *` | ✓ | |

**2.3** If any checks fail, strengthen the instructions:

```
My instructions say to use AppError but Copilot used plain Error.
How should I rephrase the instruction to be clearer?
```

**2.4** Test again with a different generation:

```
Create a new route handler in routes/events.ts for the cancelEvent endpoint.
POST /api/events/:id/cancel
```

**2.5** Evaluate again:

| Check | Expected | Pass? |
|-------|----------|-------|
| Uses `respondSuccess()` wrapper | ✓ | |
| Error handling via `next(err)` | ✓ | |
| Reads `x-user-id` from headers | ✓ | |
| No business logic in route | ✓ | |

**2.6** Test with test generation:

```
Write tests for the cancelEvent function in eventService.test.ts.
```

| Check | Expected | Pass? |
|-------|----------|-------|
| Uses `describe`/`it` (not `test()`) | ✓ | |
| Uses `beforeEach` with `_clearAll()` | ✓ | |
| Tests both success and error paths | ✓ | |
| Uses `toThrow(AppError)` | ✓ | |

### Key Concept: Instruction Testing Loop

```
Write instructions → Generate code → Evaluate → Refine → Repeat
```

> 💡 **Instructions are never "done."** Every time Copilot generates code that doesn't follow a convention, add or clarify the instruction. This is an iterative process.

> 💡 **Verify loaded instructions:** Use the `/instructions` command to see exactly which instruction files are loaded in your current session. You can toggle individual files on/off to test which instructions affect Copilot's behavior. This is invaluable for debugging instruction conflicts.

### ✅ Checkpoint
You've tested instructions across service, route, and test generation and refined gaps.

---

## Exercise 3: Context Optimization with `@`

### Goal
Learn to load exactly the right context for each task — not too much, not too little.

### Steps

**3.1** Too little context — ask without references:

```
Add a getEventsByOrganizer function
```

> Observe: Copilot might not use AppError, logger, or follow conventions because it doesn't have the context files loaded.

**3.2** Too much context — load everything:

```
@ src/routes/events.ts
@ src/middleware/errorHandler.ts
@ src/middleware/validation.ts
@ src/services/eventService.ts
@ src/models/event.ts
@ src/utils/errors.ts
@ src/utils/logger.ts
@ src/utils/response.ts

Add a getEventsByOrganizer function
```

> This works but wastes context tokens loading files that aren't relevant.

**3.3** Just right — targeted context:

```
@ src/services/eventService.ts
@ src/models/event.ts

Add a getEventsByOrganizer function to eventService.ts
```

> This gives Copilot the service patterns and the model types — exactly what it needs.

**3.4** Practice context targeting for different tasks:

| Task | Best Context Files |
|------|--------------------|
| New service function | `eventService.ts` + `event.ts` |
| New route handler | `routes/events.ts` + `eventService.ts` |
| New middleware | `errorHandler.ts` or `validation.ts` |
| New test | `eventService.test.ts` + the file being tested |
| Fix a bug | The buggy file + its test file |

**3.5** Test the "context map" approach:

```
I'm about to write a new middleware for rate limiting.
Which files should I load as context? Just list them.
```

> Copilot should suggest the right files based on the task.

### Key Concept: Context Budget

| Strategy | Context Usage | Quality |
|----------|--------------|---------|
| No `@` | Minimal | Low — misses conventions |
| `@` everything | Maximum | Good but wasteful |
| `@` targeted files | Optimal | Best — precise conventions, room for discussion |

> 💡 **The context window is finite.** Every file loaded reduces space for conversation. Load what matters, skip what doesn't.

### ✅ Checkpoint
You can target exactly the right context files for any given task.

---

## Exercise 4: Creating `.copilotignore`

### Goal
Exclude irrelevant files so Copilot never wastes context on auto-generated or third-party code.

### Steps

**4.1** Identify files that should be excluded:

```
List all files in the project. Which ones are auto-generated, 
compiled, or third-party? These should never be loaded as context.
```

**4.2** Create `.copilotignore`:

```
Create a .copilotignore file in the project root that excludes:
- generated/ (auto-generated files)
- dist/ (compiled output)
- node_modules/ (third-party)
- package-lock.json (large, auto-generated)
- *.map files (source maps)
- coverage/ (test coverage reports)
```

**4.3** Verify it works — try to reference an excluded file:

```
@ generated/openapi.json
What does this file contain?
```

> With `.copilotignore` active, Copilot should either skip or note that this file is excluded.

**4.4** Test that important files are NOT excluded:

```
@ src/services/eventService.ts
Show me the createEvent function.
```

> This should work normally.

**4.5** Consider what else to exclude:

```
Are there any other files that might pollute context? 
Think about: lock files, IDE settings, CI configs, 
large data files, binary files.
```

### Key Concept: `.copilotignore` Syntax

```gitignore
# Auto-generated — never manually edit
generated/
dist/

# Third-party
node_modules/

# Build artifacts
*.map
*.d.ts
coverage/

# Large files with no useful code context
package-lock.json
*.sql
```

> The syntax is identical to `.gitignore`. Copilot CLI reads this file and excludes matching files from automatic context loading.

### ✅ Checkpoint
You have a `.copilotignore` that keeps context clean and focused.

---

## Exercise 5: Building Prompt Templates

### Goal
Create reusable prompt patterns that your team can use for consistent, high-quality interactions.

### Steps

**5.1** Create a prompt template for new service functions:

```
Here's a template I want to use every time I add a new service function:

"Add a [FUNCTION_NAME] function to [SERVICE_FILE].
Requirements: [LIST]
Context files: @ [SERVICE_FILE] @ [MODEL_FILE]
Follow error handling, logging, and naming conventions from instructions."

Can you refine this template to be more effective?
```

**5.2** Create a template for new API endpoints:

```
Create a prompt template for adding a new REST endpoint:
- Route definition in routes/
- Request validation with Zod
- Service call
- Response formatting
Include which files to @ reference.
```

**5.3** Create a template for bug fixes:

```
Create a prompt template for fixing a bug:
- Reproduce the issue
- Investigate root cause
- Plan the fix
- Implement
- Write regression test
- Verify
```

**5.4** Create a template for code review:

```
Create a prompt template for reviewing changes:
- Check conventions compliance
- Security review
- Test coverage
- Performance
```

**5.5** Save your templates:

```
Create a file docs/prompt-templates.md that contains all 4 templates 
formatted as reusable checklists.
```

### Key Concept: Prompt Templates

| Template | Purpose | Typical `@` References |
|----------|---------|----------------------|
| New service function | Add business logic | Service file + model file |
| New endpoint | Add HTTP route | Routes file + service file |
| Bug fix | Investigate and fix | Bug file + test file |
| Code review | Review changes | Changed files |
| New test | Add test coverage | Test file + source file |

> 💡 **Templates encode your team's best practices.** Share them in your repository's docs so everyone starts with the same quality level.

> 💡 **Template variables (v1.0.12):** Configuration files now support `{{project_dir}}` and `{{plugin_data_dir}}` template variables, making paths portable across different machines and environments.

### ✅ Checkpoint
You have reusable prompt templates for common development tasks.

---

## Exercise 6: Understanding MCP Servers

### Goal
Understand what MCP (Model Context Protocol) servers are, where Copilot CLI loads them from in v1.0.65, and how tool approval keeps them safe.

### Steps

**6.1** Ask Copilot to explain MCP in architecture terms:

```
What is the Model Context Protocol (MCP)?
Explain how Copilot CLI acts as an MCP client and how an MCP server
adds tools, resources, or prompts to a coding session.
```

> Expected: Copilot distinguishes the CLI client from external MCP servers and explains that MCP expands the tool surface beyond built-in file, search, and shell tools.

**6.2** Map active MCP configuration sources:

```
For Copilot CLI v1.0.65, list every active MCP configuration source.
Include workspace, user, per-session, and built-in sources.
Also list legacy locations that are no longer read.
```

> Expected: Workspace MCP config can come from **both** `.mcp.json` at the git root and `.github/mcp.json`. `.vscode/mcp.json`, `.devcontainer/devcontainer.json`, and legacy `.github/copilot/mcp.json` are not read.

**6.3** Explore the active environment:

```
/mcp show
```

```
/env
```

> Expected: `/mcp show` groups configured servers by source, and `/env` summarizes loaded instructions, MCP servers, skills, agents, plugins, and other environment inputs.

**6.4** Understand MCP security and approval:

```
When an MCP server exposes a tool, who approves its execution?
How do MCP tool permissions compare with shell command permissions?
What risks should I consider before adding a server to this repository?
```

> Expected: Copilot explains that MCP tools still require permission according to the current permission mode and that teams should review server source, scope credentials, and avoid committing secrets.

**6.5** Learn current MCP improvements:

```
Explain these current Copilot CLI MCP details:
- stdio servers show type "stdio"
- auth.redirectPort can pin OAuth callback ports
- deferTools keeps selected server tools always available even with tool search
- GitHub MCP may omit gh-replaceable tools when gh is on PATH
```

> Expected: Copilot connects each setting or behavior to practical configuration decisions.

**6.6** Evaluate whether MCP is worth adding:

```
For this TypeScript Event API, which MCP servers would provide real value?
Consider database inspection, OpenAPI workflows, GitHub issues/PRs,
deployment status, and monitoring. Which would you avoid and why?
```

> Expected: Copilot recommends a small, justified set of servers rather than adding tools for novelty.

> 💡 **Registry search/install:** `/mcp` registry search and install is **experimental** in v1.0.65. Enable experimental features with `/experimental` before relying on registry workflows in a lesson or team guide.

### Key Concept: MCP Overview

```
┌─────────────────────┐     ┌─────────────────────┐
│   Copilot CLI        │────▶│   MCP Server         │
│   (client)           │◀────│   (tool provider)    │
└─────────────────────┘     └─────────────────────┘
        │                           │
        │ Built-in tools            │ Extra capabilities
        │ - file/search/edit        │ - databases
        │ - bash/task agents        │ - APIs and docs
        │ - GitHub-aware flows      │ - deployment systems
```

| Source | Location / Flag | Notes |
|--------|-----------------|-------|
| Workspace | `.mcp.json` at git root | Shared repo config |
| Workspace | `.github/mcp.json` | Shared repo config, auto-loaded since v1.0.61 |
| User | `~/.copilot/mcp-config.json` | Personal MCP config; `COPILOT_HOME` can relocate it |
| Per-session | `--additional-mcp-config <json>` | One-shot session override |
| Built-in | Bundled with CLI | Disable with `--disable-builtin-mcps` |

### ✅ Checkpoint
You can explain MCP concepts, active configuration sources, and security tradeoffs before adding any server.

---

## Exercise 7: Configuring MCP Servers

### Goal
Configure MCP servers using the current Copilot CLI workflow, including both workspace MCP files and modern reload/auth commands.

### Steps

**7.1** Inspect existing workspace MCP files:

```
Check this repository for MCP configuration.
Look specifically for .mcp.json at the git root and .github/mcp.json.
Also tell me if legacy .vscode/mcp.json or .devcontainer/devcontainer.json files exist.
```

> Expected: Copilot checks the current workspace sources and identifies any legacy files only as migration candidates.

**7.2** Open the dedicated MCP configuration view:

```
/mcp show
```

> Expected: Copilot CLI shows MCP servers grouped by User, Workspace, Plugins, and Built-in. Current versions open MCP configuration in a dedicated scrollable screen when editing server details.

**7.3** Create or update workspace MCP config:

```
Create a workspace MCP configuration for this project.
Use .mcp.json at the git root unless the team prefers .github/mcp.json.
Add a placeholder GitHub MCP server configuration and explain what credentials,
if any, should remain outside git.
```

> Expected: Copilot creates a safe configuration skeleton and does not commit secrets. Either `.mcp.json` or `.github/mcp.json` is valid workspace config in v1.0.65.

**7.4** Understand the configuration format:

```json
{
  "mcpServers": {
    "server-name": {
      "type": "stdio",
      "command": "path/to/server",
      "args": ["--flag"],
      "env": {},
      "auth": {
        "redirectPort": 33418
      },
      "deferTools": false
    }
  }
}
```

> Expected: Copilot explains `type: "stdio"`, command/args/env, optional OAuth `auth.redirectPort`, and when `deferTools` is useful.

**7.5** Reload and authenticate without restarting:

```
/mcp reload
```

```
/mcp auth
```

> Expected: `/mcp reload` applies config changes in the current session. `/mcp auth` re-authenticates OAuth servers; headless environments may use device-code flow.

**7.6** Try guided install if available:

```
I want to search the MCP registry for a GitHub or OpenAPI server.
Tell me whether this workflow is stable or experimental in my CLI version,
and what I must enable before using it.
```

> Expected: Copilot labels `/mcp` registry search/install as **experimental** and points to `/experimental` before use.

**7.7** Document team policy:

```
Write a short MCP policy for this repository:
- which workspace MCP file we use
- no secrets in committed config
- when to use user-level MCP config
- when deferTools is allowed
- how to reload and verify servers
```

> Expected: The policy is concrete enough for teammates to follow and avoids over-installing tools.

### Key Concept: Active MCP Configuration Sources (v1.0.65)

| Scope | Location | Notes |
|-------|----------|-------|
| Workspace | **`.mcp.json` (git root)** | Shared repository MCP config |
| Workspace | **`.github/mcp.json`** | Shared repository MCP config, auto-loaded since v1.0.61 |
| User | `~/.copilot/mcp-config.json` | Personal MCP config; `COPILOT_HOME` can relocate `~/.copilot/` |
| Per-session | `--additional-mcp-config <json>` | Inline or one-shot session config |
| Built-in | Bundled with CLI | Disable via `--disable-builtin-mcps` |

> ⚠️ **Not read by current Copilot CLI:** `.vscode/mcp.json`, `.devcontainer/devcontainer.json`, and legacy `.github/copilot/mcp.json`. Migrate those into `.mcp.json` or `.github/mcp.json`.

> 💡 **MCP form shortcut:** Inside the MCP server configuration form, `Ctrl+S` still means **save and start the server**. In normal prompt input, `Ctrl+S` stashes or pops the prompt; type `/` to open the slash-command picker.

### ✅ Checkpoint
You can configure, reload, authenticate, and document MCP servers using the current v1.0.65 configuration sources.

---

## Exercise 8: Session Management

### Goal
Master Copilot CLI session management — resume, continue, and manage conversation history.

### Steps

**8.1** Check current session:

```
/context
```

> This shows what's currently loaded in the session.

**8.2** Exit and continue:

```
exit
```

Then restart with:

```bash
copilot --continue
```

> Your conversation history and context are preserved.

**8.3** Start a fresh session:

```bash
copilot
```

> This creates a new session with no history.

**8.4** Resume a specific previous session:

```bash
copilot --resume
```

> This shows a list of recent sessions to choose from.

**8.5** Understand session strategies:

| Strategy | When to Use |
|----------|-------------|
| `--continue` | Picking up where you left off (prefers cwd since 1.0.35) |
| `--resume[=ID\|name\|prefix]` | Returning to an older session (prefix 1.0.32, name 1.0.35) |
| `--connect[=sessionId]` | Connect to a remote session (1.0.32) |
| New session | Starting a completely different task |
| `/clear` | **Abandons current session entirely (changed in 1.0.11)** — use `/new` to keep it backgrounded |
| `/new` | Fresh conversation, keeps prior session in background |
| `/restart` | Hot-restart CLI while preserving session |

**8.6** Practice context management within a session:

```
@ src/services/eventService.ts
@ src/models/event.ts

Now I want to work on routes instead.

/clear

@ src/routes/events.ts
@ src/middleware/validation.ts
```

> ⚠️ **`/clear` behavior changed in v1.0.11:** It now **abandons the current session entirely** (rather than just resetting context). If you want to start a fresh conversation but keep the old one running in the background, use `/new` instead. Use `@` references to load the new context you want.

> 💡 **Persistent directories:** Directories added with `/add-dir` persist across `/clear` and `/resume`, so you don't lose your project scope when resetting. Use `/restart` to hot-restart the CLI (e.g., after an update) while preserving your current session.

> 💡 **Session lifecycle commands:**
> - **`/rewind`** (alias `/undo`) — Timeline picker: rewind to any prior turn AND revert file changes from that turn (1.0.13)
> - **`/new`** — Start a completely fresh conversation while keeping settings and environment
> - **`/session`** — View session metadata, rename sessions, manage lifecycle
> - **`/session delete`** — Delete a session (also `delete-all`; press `x` in the picker, 1.0.35)
> - **`/share`** — Share session; supports `html` mode for self-contained export (1.0.15)
> - **`/chronicle`** — Session history tools and insights

> 💡 **Cancel = double-Esc (v1.0.36):** A single `Esc` no longer cancels in-flight work. Press **`Esc Esc`** to cancel. Use `/exit` or `Ctrl+C × 2` to leave Copilot.

> 💡 **Persistent permissions (v1.0.12):** `/yolo` and `/allow-all` permissions now persist after `/clear`, so you don't lose your permission settings when resetting conversation context.

### Key Concept: Session Lifecycle

```
New session → Load context → Work → Exit
                                      │
                              ┌───────┴───────┐
                              │               │
                        --continue      --resume
                        (same task)    (pick session)
```

### ✅ Checkpoint
You can manage sessions effectively — continue, resume, clear, and start fresh.

---

## Exercise 9: Settings Dialog & Terminal Preferences

### Goal
Use `/settings` as the primary workflow for Copilot CLI user configuration, then connect those settings to terminal behavior.

### Steps

**9.1** Open the interactive settings dialog:

```
/settings
```

> Expected: Copilot opens a full-screen searchable dialog for user settings. Use this as the default way to discover and edit settings instead of hand-editing JSON.

**9.2** Set one value inline:

```
/settings showTipsOnStartup false
```

> Expected: Copilot updates the user setting directly. Settings are written atomically in current versions, reducing the chance of partial or corrupt writes.

**9.3** Open the active settings file in your editor:

Press `Ctrl+E` while viewing settings.

> Expected: Copilot opens the active `~/.copilot/settings.json` file in `$EDITOR`. This is useful for review, but `/settings` remains the safest default editing path.

**9.4** Understand the settings split:

```
Explain the difference between ~/.copilot/settings.json and ~/.copilot/config.json.
Which one is user-editable? Which one is internal CLI state?
Also explain why legacy snake_case settings may still appear after migration.
```

> Expected: `settings.json` is user-editable and prefers camelCase keys. `config.json` is internal state. Migration preserves legacy snake_case keys rather than deleting them unexpectedly.

**9.5** Review high-value settings for Level 7:

| Setting | Why it matters |
|---------|----------------|
| `permissions.disableBypassPermissionsMode` | Prevent accidental bypass permission mode |
| `builtInAgents.rubberDuck` | Control the built-in Rubber Duck agent |
| `showTipsOnStartup` | Reduce or restore startup tips |
| `terminalProgress` | Tune terminal progress display |
| `beepOnSchedule` | Audible cue for scheduled work |
| `tabs` | Configure home-tab visibility and order |
| HTTP(S) proxy setting | Support corporate network routing |

**9.6** Run terminal setup after settings review:

```
/terminal-setup
```

> Expected: Copilot configures shell integration for better multiline input and terminal behavior.

**9.7** Practice current keyboard behavior:

| Shortcut / Input | Action |
|------------------|--------|
| Type `/` | Open the slash-command picker |
| `Ctrl+S` in normal prompt input | Stash/pop the current prompt |
| `Ctrl+S` inside MCP server config form | Save and start the server |
| `Shift+Enter` | New line after terminal setup |
| `Esc Esc` | Cancel in-flight work |
| `Ctrl+X → B` | Move current task/shell to background |

> Expected: Learners distinguish prompt-input shortcuts from form-specific shortcuts.

### Key Concept: Settings Before Files

`/settings` is the modern configuration front door: searchable, safer than hand-editing, and able to update settings inline with `/settings KEY VALUE`. Use `~/.copilot/settings.json` when you need code review or editor ergonomics, but do not hand-edit `~/.copilot/config.json` because it is internal CLI state.

### ✅ Checkpoint
You can configure Copilot user settings with `/settings`, understand the settings/config split, and use current terminal shortcuts correctly.

---

## Exercise 10: Multi-Project Context

### Goal
Learn strategies for working with Copilot across multiple projects or monorepo modules.

### Steps

**10.1** Understand context boundaries:

```
If I'm in the sample-app/ directory, can Copilot see files 
in the parent directory (workshop/level-7/)?
What about sibling directories?
```

**10.2** Practice cross-directory references:

```
@ ../level-6/sample-app/shortener/store.py

Compare the storage approach in Level 6 (Python, JSON file) 
with our Level 7 approach (TypeScript, in-memory Map).
```

**10.3** Working with monorepo patterns:

```
If this project had a monorepo structure:
  packages/
    api/         ← our event API
    web/         ← React frontend
    shared/      ← shared types

How would I configure Copilot to understand the boundaries?
What should .copilotignore look like?
What should copilot-instructions.md cover?
```

**10.4** Context isolation strategies:

| Strategy | How | When |
|----------|-----|------|
| **cd into module** | `cd packages/api` | Working on one module only |
| **@ specific files** | `@ packages/shared/types.ts` | Pulling in shared types |
| **Instructions per module** | Separate `.github/copilot-instructions.md` | Different conventions per module |
| **`.copilotignore`** | Exclude other modules' src | Keep context focused |

**10.5** Practice optimal context for cross-module work:

```
I need to add a new event type in shared/ and use it in both api/ and web/.
What's the most efficient way to do this in one Copilot session?
```

### Key Concept: Context Boundaries

Copilot works best when you make repository boundaries explicit. In multi-project repositories, combine the narrowest working directory, targeted `@` references, path-scoped instructions, and `.copilotignore` rules so Copilot sees the shared contracts it needs without loading unrelated modules.

### ✅ Checkpoint
You understand context boundaries and strategies for multi-project work.

---

## Exercise 11: Instruction Layering

### Goal
Understand how instruction files from organization, repository, path-scoped, personal, cross-tool, and environment sources combine into one system prompt.

### Steps

**11.1** Ask Copilot to inventory instruction sources:

```
List every Copilot CLI instruction source that can affect this session.
Include organization, repository, path-scoped, cross-tool, personal,
environment-variable, and session-specific instructions.
```

> Expected: Copilot includes `.github/copilot-instructions.md`, `.github/instructions/**/*.instructions.md`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `~/.copilot/copilot-instructions.md`, `~/.copilot/instructions/**/*.instructions.md`, `COPILOT_CUSTOM_INSTRUCTIONS_DIRS`, org settings, and session prompts.

**11.2** Verify what is loaded:

```
/instructions
```

> Expected: Copilot shows active instruction files and lets you toggle files for testing. `/help` also lists supported instruction paths, including `$HOME/.copilot/instructions/**/*.instructions.md`.

**11.3** Create a path-scoped instruction example:

```
Create an example .github/instructions/tests.instructions.md file for this project.
Use applyTo so it only applies to tests/**/*.ts.
The body should require Jest describe/it style and beforeEach setup.
```

> Expected: Copilot uses an `applyTo` glob and explains that pattern-specific files are summarized in the system prompt, with full bodies loaded when matching files are touched. Unquoted `applyTo` globs apply correctly in current versions.

**11.4** Reason about conflicts:

```
If repository instructions say "use AppError" and personal instructions say
"always add JSDoc comments", will both be followed?
What happens if two instruction files contradict each other?
```

> Expected: Copilot explains that all instruction files combine; there is no priority/fallback hierarchy. Contradictions are both sent to the model, so avoid conflicts and scope rules with `applyTo`.

**11.5** Place rules at the right scope:

| Source | What to Put Here |
|--------|------------------|
| Organization | Security policy, universal language/runtime requirements |
| Repository | Project architecture, framework conventions, shared patterns |
| Path-scoped `applyTo` | Tests, migrations, generated code, language-specific rules |
| Cross-tool files | Guidance shared with Copilot CLI, Claude Code, and Gemini CLI |
| Personal | Communication style and workflow preferences |
| Session | Temporary constraints for the current task only |

**11.6** Test instruction impact:

```
@ src/services/eventService.ts
@ tests/eventService.test.ts

Generate a small test case and explain which instruction sources influenced your choices.
```

> Expected: Copilot references the repository and path-scoped rules that apply to the touched files.

### Key Concept: Instruction Combination (Not Priority)

```
            ┌─────────────────────────────────────────┐
            │   Single combined system prompt          │
            │                                          │
            │   • Organization instructions            │
            │   • ~/.copilot/copilot-instructions.md   │
            │   • ~/.copilot/instructions/**/*.md      │
            │   • .github/copilot-instructions.md      │
            │   • .github/instructions/**/*.md         │
            │     (path-scoped via applyTo)            │
            │   • AGENTS.md / CLAUDE.md / GEMINI.md    │
            │   • COPILOT_CUSTOM_INSTRUCTIONS_DIRS     │
            │   • Session --system-prompt / -A         │
            └─────────────────────────────────────────┘
                            │
                            ▼
                    Sent to the model together
                    (no priority / no override)
```

> 💡 To scope rules to specific files or paths, use `applyTo` glob patterns inside `.instructions.md` files. Path-scoped files appear as a table summary in the system prompt; their full body is loaded only when matching files are touched.

### ✅ Checkpoint
You can explain instruction combination, verify loaded files, and scope guidance with `applyTo` instead of relying on precedence.

---

## Exercise 12: Configuration Audit

### Goal
Audit the complete Copilot CLI configuration for this project and turn it into a reusable setup checklist for future repositories.

### Steps

**12.1** Inventory all active configuration sources:

```
List all Copilot-related configuration in this project and in my home directory:
- .github/copilot-instructions.md
- .github/instructions/**/*.instructions.md
- AGENTS.md / CLAUDE.md / GEMINI.md
- .copilotignore
- .mcp.json and .github/mcp.json
- ~/.copilot/settings.json
- ~/.copilot/mcp-config.json
- any settings visible in /settings
- any MCP servers visible in /mcp show
```

> Expected: Copilot checks both workspace MCP files and distinguishes user-editable settings from internal CLI state.

**12.2** Open the current settings and environment views:

```
/settings
```

```
/env
```

> Expected: `/settings` provides the editable user settings workflow. `/env` summarizes loaded instructions, MCP servers, skills, agents, plugins, and environment inputs.

**12.3** Test each configuration component:

| Component | Test | Pass? |
|-----------|------|-------|
| Instructions | Generate a service function — follows AppError/logger conventions? | |
| Path-scoped instructions | Generate a test — uses `describe`/`it`, not `test()`? | |
| `.copilotignore` | Try `@ generated/openapi.json` — excluded? | |
| MCP | `/mcp show` lists expected workspace/user/built-in servers? | |
| Settings | `/settings showTipsOnStartup false` updates the setting? | |
| Context targeting | Service task with only service+model `@` — works? | |

**12.4** Measure before/after quality:

```
Without loading custom instructions, generate a new service function.
Then, with instructions loaded, generate the same function.
Compare the quality of both outputs using a table.
```

> Expected: The comparison shows fewer convention violations when instructions and targeted context are loaded.

**12.5** Identify drift and risky configuration:

```
Review this Level 7 configuration for version drift and risk.
Look for stale MCP paths, hand-edited internal config, vague instructions,
missing .copilotignore entries, over-broad MCP servers, and experimental features
that are not labeled experimental.
```

> Expected: Copilot flags `.vscode/mcp.json` and `.devcontainer/devcontainer.json` as legacy MCP locations, warns against editing `~/.copilot/config.json`, and labels experimental features.

**12.6** Create a future-project checklist:

```
Create a Copilot CLI setup checklist for a new repository:
1. Open /settings and configure user preferences
2. Create repository and path-scoped instructions
3. Add .copilotignore
4. Choose MCP sources (.mcp.json or .github/mcp.json)
5. Add only justified MCP servers
6. Verify with /env, /instructions, and /mcp show
7. Measure generation quality before and after
```

> Expected: The checklist is short enough for teammates to reuse and concrete enough to prevent configuration drift.

### Key Concept: Configuration ROI

| Configuration | Setup Time | Impact |
|--------------|-----------|--------|
| **Custom instructions** | 15 min | 🔴 High — every generation follows conventions |
| **`/settings` review** | 5 min | 🔴 High — centralizes user preferences safely |
| **`.copilotignore`** | 5 min | 🟡 Medium — cleaner context, fewer distractions |
| **Prompt templates** | 10 min | 🟡 Medium — consistent quality across team |
| **MCP servers** | 20 min | 🟢 Variable — depends on project needs |
| **Terminal setup** | 2 min | 🟢 Low but nice — multiline input |

> 💡 **Custom instructions and `/settings` are the highest-ROI configuration pair.** Instructions shape output quality; settings make the CLI behave predictably for your workflow.

### ✅ Checkpoint
You've audited instructions, settings, MCP, ignored files, and context strategy, then created a reusable configuration checklist.

---

## 🏆 Level 7 Self-Assessment

Rate yourself on each skill (1 = shaky, 3 = confident):

| # | Skill | 1 | 2 | 3 |
|---|---|---|---|---|
| 1 | Write effective custom instructions | ☐ | ☐ | ☐ |
| 2 | Test and iteratively refine instructions | ☐ | ☐ | ☐ |
| 3 | Target context precisely with `@` | ☐ | ☐ | ☐ |
| 4 | Create and maintain `.copilotignore` | ☐ | ☐ | ☐ |
| 5 | Build reusable prompt templates | ☐ | ☐ | ☐ |
| 6 | Explain MCP architecture and use cases | ☐ | ☐ | ☐ |
| 7 | Configure MCP servers | ☐ | ☐ | ☐ |
| 8 | Manage sessions (continue, resume, clear) | ☐ | ☐ | ☐ |
| 9 | Configure settings and terminal preferences | ☐ | ☐ | ☐ |
| 10 | Handle multi-project context boundaries | ☐ | ☐ | ☐ |
| 11 | Combine instructions across organization, repository, and personal scopes | ☐ | ☐ | ☐ |
| 12 | Audit and optimize configuration | ☐ | ☐ | ☐ |

**Scoring:**
- **30–36:** Ready for Level 8
- **22–29:** Repeat exercises 1-2 and 11 for deeper instruction mastery
- **Below 22:** Go back to Level 6 for more workflow practice

---

## Key Takeaways

1. **Custom instructions are the #1 optimization** — 15 min setup, hours saved
2. **Test instructions with real generation** — don't assume they work, verify
3. **Context is a budget** — load exactly what's needed, no more
4. **`.copilotignore` prevents noise** — exclude generated, compiled, and vendor files
5. **Prompt templates standardize quality** — share them with your team
6. **MCP servers extend capabilities** — database, APIs, deployment tools
7. **Sessions have a lifecycle** — continue, resume, clear, restart
8. **`/settings` is the configuration front door** — use it before hand-editing JSON
9. **Instructions combine, they don't override** — all sources aggregate into a single system prompt; use `applyTo` to scope
10. **Workspace MCP has two current files** — `.mcp.json` and `.github/mcp.json`; legacy VS Code/devcontainer sources are not read
11. **Audit regularly** — conventions and CLI behavior change, so configuration should be reviewed

---

## What's Next

**Level 8: Advanced — Copilot Coding Agent, ACP & SDK** explores GitHub's autonomous coding agent (works on issues/PRs), the Agent Control Plane (ACP) for building AI tools, and the Copilot SDK for custom integrations.

→ Continue to `workshop/level-8/README.md`
