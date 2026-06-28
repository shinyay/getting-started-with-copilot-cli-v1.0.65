# `/diagnose` — analyze session logs

> **Aliases:** none · **Category:** Help & Feedback · **Since:** v1.0.64 · **Status:** GA

## Goal

You will use `/diagnose` to collect troubleshooting clues from session logs and configuration state.

## When to Use It

Use `/diagnose` when Copilot CLI is slow, a tool fails, instructions seem wrong, or an extension behaves unexpectedly. It saves time because you inspect summarized evidence before filing feedback or guessing fixes.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Run diagnostics** — let the CLI inspect local session evidence.

   ```
   /diagnose
   ```

   **Expected:** Copilot reports likely causes, relevant log snippets, and suggested next checks.

2. **Compare environment context** — inspect loaded configuration separately.

   ```
   /env
   ```

   **Expected:** Copilot shows environment details such as instructions, MCP, skills, hooks, and other session context.

3. **Prepare a concise report** — use the findings to decide what to share.

   ```
   /feedback
   ```

   **Expected:** The feedback flow opens; you can use the diagnostic summary to describe the issue clearly, without submitting if you are only practicing.

## Key Concept

`/diagnose` turns raw logs into an actionable troubleshooting summary. It is especially useful before escalation because it points to likely failure indicators and next checks instead of making you manually trawl log files.

> ⚠️ Review diagnostic output before sharing it externally; logs can include local paths or environment details.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/env` — shows the active session environment and configuration.
- `/feedback` — sends a report after you understand the problem.
