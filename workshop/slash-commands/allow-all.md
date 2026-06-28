# `/allow-all` — toggle YOLO permission mode

> **Aliases:** `/yolo` · **Category:** Permission · **Since:** v0.0.399 · **Status:** GA

## Goal

You will inspect, enable, and disable allow-all permission mode so you understand exactly when Copilot CLI stops prompting for tool approvals.

## When to Use It

Use `/allow-all` only in trusted, low-risk, recoverable contexts such as a disposable branch, container, or workshop sandbox. It differs from normal approvals because every tool call is auto-approved instead of asking per use, per session, or per location.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Show the current state** — never assume blanket permissions are off.

   ```
   /allow-all show
   ```

   **Expected:** The CLI displays whether allow-all mode is currently enabled for this session.

2. **Enable allow-all mode** — practice the explicit subcommand added in v1.0.12.

   ```
   /allow-all on
   ```

   **Expected:** Copilot enables blanket approval. In v1.0.62 and later, the footer shows a `YOLO` or allow-all indicator so the risk is visible while you work.

3. **Confirm the state** — verify before doing anything that could modify files or run commands.

   ```
   /allow-all show
   ```

   **Expected:** The CLI reports that allow-all mode is enabled.

4. **Reset the conversation only** — see that `/clear` does not undo this permission choice.

   ```
   /clear
   ```

   **Expected:** The conversation history clears, but allow-all permissions persist across `/clear` in v1.0.12 and later.

5. **Turn it back off** — restore normal safety prompts before continuing other labs.

   ```
   /allow-all off
   ```

   **Expected:** Copilot revokes blanket approval and returns to prompting for future tool use.

> ⚠️ `/allow-all` loosens safety. Every shell command, file edit, MCP tool call, and network request can proceed without another approval prompt; use it only when you trust the workspace and task.

## Key Concept

Copilot CLI's permission model is built around explicit approval, but `/allow-all` intentionally bypasses those prompts for speed. Since v1.0.12, you can manage it with `/allow-all on`, `/allow-all off`, and `/allow-all show`, and the choice survives `/clear`. Treat the footer's YOLO indicator as a reminder to turn it off when the risky part of the work is done.

## ✅ Checkpoint

- [ ] You used `/allow-all show`, enabled allow-all mode, and turned it off again.
- [ ] You can state why `/allow-all` belongs only in trusted, low-risk contexts.

## Related

- `/reset-allowed-tools` — clears per-session approvals and can help return to prompting.
- `/add-dir` — grants a specific directory instead of approving every path and tool.
