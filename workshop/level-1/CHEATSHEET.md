# Level 1 — Quick Reference Card

## Syntax

| Syntax | Purpose | Token Cost |
|--------|---------|------------|
| `!command` | Run shell command directly (no AI) | **Free** |
| `@ filename` | Inject file contents into context | Adds input tokens |
| `@ ~/...`, `@ ../...`, `@ /abs/path` | Inject file from outside project (v1.0.5+) | Adds input tokens |
| `text + Enter` | Send prompt to AI model | Input + output tokens |
| `/slash-command` | Run local CLI command | **Free** |

## Essential Slash Commands

| Command | What It Does |
|---------|-------------|
| `/help` | Show all commands and shortcuts |
| `/model` | View/switch AI model |
| `/usage` | View session/weekly quota bars, token stats, cache-write tokens, and per-model totals |
| `/context` | Visualize context window consumption, model-specific token limits, and custom instructions |
| `/compact [focus]` | Compress conversation history; optional focus text shapes the summary |
| `/version` | Display version and check for updates |
| `/restart` | Hot restart preserving session |
| `/settings` | Open interactive settings dialog |
| `/app` | Open the GitHub app or browser fallback |
| `/extensions` | View/enable/disable CLI extensions |
| `/pr` | PR workflow (create, view, fix CI, review feedback) |
| `/experimental on\|off` | Toggle experimental features |
| `/rewind` (alias `/undo`) | **Experimental** timeline rewind; enable with `/experimental` before relying on it |
| `/new` | Start fresh conversation, keep settings |
| `/session` | View session info and management (Session) |
| `/ask` | Ask a side question without adding it to history (Session) |
| `/env` | Show loaded instructions, MCP servers, skills, agents, plugins, LSPs, extensions (Info) |
| `/keep-alive` | Prevent the system from sleeping during long runs (Session) |
| `/streamer-mode` | Hide model preview names and quota for streaming/screen-share (Info) |
| `/exit` | Exit Copilot CLI |

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+C` | Cancel operation / clear input / exit |
| `Ctrl+L` | Clear screen |
| `Ctrl+D` | Shutdown |
| `Esc` | Clear current input (does **not** cancel a running turn since v1.0.36) |
| `Esc Esc` | Cancel the in-flight turn (double-Esc since v1.0.36) |
| `/` | Open the slash-command picker |
| `Ctrl+S` | Stash/pop the current prompt text (no longer opens the slash-command picker) |
| Hold `Space` | Voice input — talk instead of typing |
| `Ctrl+X → B` | Move the current task/shell to the background |
| `Ctrl+X → O` | Open the most recently shown link |
| `↑` / `↓` | Navigate command history |
| `Ctrl+A` | Move to beginning of line |
| `Ctrl+E` | Move to end of line |
| `Ctrl+W` | Delete previous word |
| `Ctrl+U` | Delete to beginning of line |
| `Ctrl+K` | Delete to end of line |
| `Ctrl+R` | Reverse incremental history search |
| `Ctrl+G` | Edit prompt in external editor |
| `Ctrl+Z` | Suspend/resume on Unix |
| `Ctrl+O` | Expand recent timeline entries (no input) |
| `Ctrl+E` | Expand all timeline (no input) |
| `Ctrl+T` | Toggle model reasoning display |
| `?` | Quick help overlay (grouped shortcuts) |
| `#` | Reference GitHub issues, PRs, discussions |

## CLI Launch Shortcuts

| Command | Action |
|---------|--------|
| `copilot --continue` | Resume the last session |
| `copilot --resume` | Choose from recent sessions |
| `copilot -r` | Shorthand for `copilot --resume` |

## Tool Approval Options

| Option | Meaning |
|--------|---------|
| **Allow once** | Approve this one call only (one-time approval, v1.0.4+) |
| **Deny** | Block this call |
| **Allow for session** | Auto-approve this tool for the current session |
| **Allow this tool for this session and add to the allowed list permanently for this folder** | Persist approval to this folder so future sessions skip the prompt |

## Models

| Item | Value |
|------|-------|
| **Default model** | Claude Sonnet 4.5 |
| Snapshot options (v1.0.65) | Claude Opus 4.8, GPT-5.4, GPT-5.5, plus other live models |
| Family aliases | `opus`, `sonnet`, `haiku`, `gpt`, `gemini` |
| `auto` | Lets Copilot pick the best model per session |
| Live list / switch | Run `/model` — availability changes over time |

## Cost-Awareness Rules

```
Free:           !command, /help, /model, /usage, /context, /compact, /version
Costs tokens:   Every natural-language prompt
Costs 1+ req:   Every prompt sent to the model
```

## Effective Question Patterns

| Pattern | Example |
|---------|---------|
| Structure | "What files are in this project and what does each one do?" |
| Data flow | "Trace the execution path when I run `python main.py add ...`" |
| Edge cases | "What happens if the JSON file is corrupted?" |
| Comparison | "How does `format_table` differ from `format_csv`?" |
| Dependencies | "Which files import from `config.py`?" |
| Deep dive | "Explain the `format_table` function line by line" |
