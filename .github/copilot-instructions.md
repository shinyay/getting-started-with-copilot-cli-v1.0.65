# Copilot Instructions — Getting Started with Copilot CLI

## Repository Identity

This is an **educational workshop repository** that teaches developers how to use
GitHub Copilot CLI through 108 hands-on exercises across 9 progressive levels.
It is NOT a regular application — it is a learning curriculum where the code itself
is instructional material.

## 🔄 Copilot CLI Version Awareness

GitHub Copilot CLI reached **General Availability (GA)** on February 25, 2026, with frequent releases that
add, change, or deprecate features. Since this entire repository teaches
Copilot CLI, **content accuracy depends on staying current with the CLI itself.**

When creating or refining content that references CLI capabilities:

- **Verify before writing** — Confirm that referenced slash commands, keyboard
  shortcuts, CLI flags, execution modes, and tool behaviors still exist and
  work as described in the current CLI version
- **Consult authoritative sources** — Use web search to check the
  [official documentation][1], the CLI's `/help` and `/changelog` output,
  and the [CLI repository](https://github.com/github/copilot-cli) release notes
- **Update holistically** — A single CLI change can affect the main README,
  level exercises, cheat sheets, and configuration files simultaneously;
  trace all references before considering an update complete

Content areas most sensitive to CLI evolution:

| Category | Examples | Where Referenced |
|----------|----------|------------------|
| Slash commands | `/plan`, `/diff`, `/review`, `/compact`, `/model`, `/pr`, `/extensions`, `/version`, `/restart`, `/ask`, `/env`, `/research`, `/sidekicks`, `/fleet`, `/keep-alive`, `/statusline`, `/settings` (1.0.61), `/subagents` (alias `/agents`, 1.0.62), `/rubber-duck` (1.0.49), `/security-review` (1.0.51), `/autopilot` (alias `/goal`, 1.0.45/55), `/worktree` (alias `/move`, 1.0.61), `/fork` (alias `/branch`, 1.0.45/64), `/app` (1.0.62), `/memory` (1.0.49), `/diagnose` (1.0.64), `/lsp`, `/every`+`/after` (experimental), `/rewind` (reworked 1.0.63, experimental) | Exercises, cheat sheets, main README |
| Keyboard shortcuts | `Shift+Tab`, `@`, `!`, `Ctrl+T`, `Ctrl+X→B`, double-`Esc` (cancel); **`Ctrl+S` repurposed to stash/pop the prompt since 1.0.60 — the slash-command picker is now opened by typing `/`**; voice input via hold-spacebar (GA) | Cheat sheets, Level 1–2 exercises |
| CLI flags | `--allow-tool`, `-p`, `-s`, `--continue`, `--reasoning-effort`, `--mode`, `--autopilot`, `--connect`, `--remote`, `--effort`, `--print-debug-info` | Level 7–8 exercises, cheat sheets |
| Execution modes | Interactive, Plan, Autopilot (all GA since 1.0.23) | Multiple levels, main README |
| Instruction file paths | `copilot-instructions.md`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` — **all combine, no priority fallback** | Level 7 exercises |
| MCP config sources | Workspace = `.mcp.json` (git root) **and `.github/mcp.json` (auto-loaded since 1.0.61)**; `.vscode/mcp.json` and `.devcontainer/devcontainer.json` are not read. `deferTools` keeps a server's tools always available even with tool search (1.0.63) | Level 7, Level 9 exercises |
| Settings layout | `~/.copilot/settings.json` (user) vs `~/.copilot/config.json` (internal) since 1.0.35; camelCase keys; **`/settings` interactive dialog edits all user settings in one place (1.0.61)**; config/settings written atomically (1.0.56) | Level 7, Level 8 exercises |
| Model availability | Default Claude Sonnet 4.5; added **Claude Opus 4.8 (1.0.55)**, **GPT-5.4 / GPT-5.5** (general-purpose subagents use these, 1.0.52), Opus 4.7, `auto`; model family aliases `opus`/`sonnet`/`haiku`/`gpt`/`gemini` (1.0.64); Claude Fable 5 added (1.0.61) then suspended — **always pair model tables with "run `/model`"** | Level 1, Level 2 exercises, main README |
| Installation methods | npm (Node.js 22+), Homebrew (`@prerelease` channel), WinGet (`.Prerelease`), install script | Main README |
| Extensions system | `/extensions`, `@github/copilot-sdk`, `extension.mjs`, `joinSession()` with `slashCommands` (custom slash commands); plugins can ship extensions (1.0.62); session-scoped extensions (1.0.62); **Copilot SDK GA — Node/TypeScript, Python, Go, .NET, Rust, Java** | Level 9 exercises, main README |
| Cross-tool instructions | `CLAUDE.md`, `GEMINI.md`, `COPILOT_CUSTOM_INSTRUCTIONS_DIRS`, `~/.agents/skills/` | Level 7, Level 9 exercises |
| Hook types | `preToolUse`, `postToolUse`, `postToolUseFailure`, `permissionRequest`, `notification`, `subagentStart`, `subagentStop`, `agentStop`, **`preMcpToolCall` (1.0.51)**, **`userPromptSubmitted` — can handle requests directly, bypassing the LLM (1.0.44)**, HTTP hooks; real-time hook progress streaming (1.0.55) | Level 8, Level 9 exercises |

## Repository Structure

```
README.md                    # Main learning guide and entry point
workshop/
  README.md                  # Curriculum overview with progression map
  level-1/ through level-9/  # Each level contains:
    README.md                #   12 exercises (Goal → Steps → Key Concept → Checkpoint)
    CHEATSHEET.md            #   Quick-reference card with categorized tables
    sample-app/              #   Unique hands-on application per level
.github/
  copilot-instructions.md    # This file — repo-wide Copilot instructions
  AGENTS.md                  # Coding Agent configuration
  instructions/              # Path-specific Copilot instructions
  workflows/                 # CI/CD (workshop branch creation)
  ISSUE_TEMPLATE/            # Issue forms for workshop management
```

## The 9-Level Learning Path

| Level | Theme | Risk | Sample App | Language |
|-------|-------|------|------------|----------|
| 1 | Observe — Read-Only Exploration | 🟢 None | Task Manager CLI | Python |
| 2 | Understand — Ask Questions | 🟢 None | Bookmark Manager API | Python |
| 3 | Plan — Think Before Acting | 🟡 Low | Quick Notes CLI (8 bugs) | Python |
| 4 | Create — First Changes | 🟡 Medium | Quick Notes CLI (copy) | Python |
| 5 | Execute — Run Commands | 🟠 Medium | Math Utilities Library | Python |
| 6 | Workflow — Full SDLC Cycle | 🟠 High | URL Shortener CLI | Python |
| 7 | Customize — Configuration | 🔵 Variable | Event API | TypeScript |
| 8 | Advanced — Delegation | 🔴 High | DevOps Toolkit | JS + Python |
| 9 | Extend — Build Your Own Experience | 🔴 High | Project Scaffolder | Python + JS |

## 🚫 Critical: Never Auto-Fix Intentional Bugs

Sample apps contain **deliberately planted bugs** for teaching exercises.
These must NEVER be silently fixed. The full catalog:

**Level 3/4 — Quick Notes CLI (8 bugs):**
- Off-by-one in display numbering
- Missing `strip()` on search input
- No duplicate-ID check on add
- Broken export encoding (UTF-8 BOM)
- Delete removes wrong note (index vs ID confusion)
- Priority filter logic inverted
- Empty-title acceptance (no validation)
- Stats double-count on edit

**Level 5 — Math Utilities Library (6 test failures + lint issues):**
- `divide()` returns None instead of raising ValueError for zero
- Negative exponent returns 0 instead of 0.5
- `median()` off-by-one for even-length lists
- `mode()` returns first element instead of most frequent
- `is_positive(0)` returns True (should be False)
- `is_integer(str)` crashes instead of returning False
- Lint: unused imports (math, os), long docstring line, missing docstring on `absolute()`

**Level 6 — URL Shortener CLI (5 issues):**
- Multi-file bug: `store.py` delete doesn't decrement `stats.json` total counter
- `test_validator.py` entirely missing (zero test coverage for validator module)
- Feature gap: no URL expiration support
- Code duplication across store operations
- Incomplete test assertions in existing test files

**Level 9 — Project Scaffolder (teaching points, not bugs):**
- Extension has TODO placeholder tool (students complete it in Exercise 2)
- CLAUDE.md is intentionally minimal (students expand in Exercise 9)
- `.mcp.json` has disabled placeholder server (students configure real one in Exercise 10)
- Skill has incomplete description (students refine in Exercise 6)

When modifying sample apps, preserve these bugs unless the change explicitly
adds, modifies, or documents an intentional bug for teaching purposes.

## Content Conventions

- Every level has exactly **12 exercises**
- Self-assessment: **1–3 scale × 12 items = 36 max** (Ready for next level ≥ 30)
- Exercise structure: `## Exercise N: Title` → `### Goal` → `### Steps` → `### Key Concept` → `### ✅ Checkpoint`
- Copilot prompts: fenced code blocks with no language tag
- Tips: `> 💡`, Warnings: `> ⚠️`, References: `> 📋`
- Use tables for comparisons, options, and structured information

## Writing Style

- Direct, practical, action-oriented
- Effectiveness over simplicity — depth is valued over brevity
- Second-person voice ("you will", "ask Copilot to")
- Include expected output or behavior after each step
- Always explain WHY, not just HOW

## Language Conventions

| Scope | Language | Version | Dependencies |
|-------|----------|---------|-------------|
| Levels 1–6 | Python | 3.8+ | stdlib only (zero external deps) |
| Level 7 | TypeScript | 5.x strict, ES2020 | Express 4.x, Jest |
| Level 8 scripts | Bash | POSIX + bash | `set -euo pipefail` |
| Level 8 services | Node.js + Python | Mixed | Minimal deps |
| All documentation | Markdown | GFM | ATX headers, fenced code blocks |
