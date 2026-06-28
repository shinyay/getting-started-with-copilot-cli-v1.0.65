# `/restart` — hot-restart the CLI session

> **Aliases:** none · **Category:** Other · **Since:** v1.0.3 · **Status:** GA

## Goal

You will hot-restart Copilot CLI and understand when restarting is better than exiting or starting a new conversation.

## When to Use It

Use `/restart` after changing configuration, instructions, extensions, or MCP setup and you want the CLI process to reload while preserving the current session. Use `/new` when you want a fresh conversation instead.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Record the current session** — note the session identity before restarting.

   ```
   /session
   ```

   **Expected:** Copilot shows the current session details, including a session identifier.

2. **Hot-restart the CLI** — reload the process without intentionally discarding the session.

   ```
   /restart
   ```

   **Expected:** Copilot restarts the CLI process. Since v1.0.52, the session ID is preserved after restart.

3. **Verify preservation** — compare the session after restart with the one you saw before.

   ```
   /session
   ```

   **Expected:** Copilot shows the same session ID, confirming that restart reloaded the process rather than starting over.

> ⚠️ `/restart` restarts the CLI process. Do it when you are ready for a brief interruption.

## Key Concept

`/restart` is a reload tool. It is useful when settings or environment inputs need to be re-read, but you still want to keep the current session. That makes it different from `/exit`, which closes the CLI, and `/new`, which starts a fresh conversation.

> 💡 If you edited instructions or extensions, restart can help you confirm the CLI is using the latest configuration.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/update` — updates the installed CLI version.
- `/new` — starts a fresh conversation without preserving the current one.
