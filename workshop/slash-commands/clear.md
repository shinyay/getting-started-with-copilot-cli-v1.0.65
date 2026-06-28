# `/clear` — reset the current conversation and keep your environment

> **Aliases:** none · **Category:** Session · **Since:** GA · **Status:** GA

## Goal

You will reset a noisy conversation so Copilot starts with an empty history while your working directory, model, mode, settings, environment, and trusted folders remain available.

## When to Use It

Use `/clear` when the current thread is no longer useful and you want to free the context window without changing setup. Use `/new` when you want the old session resumable later, and use `/compact` when you want a summary instead of discarding history.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Create some history** — ask a small codebase question so there is something to clear.

   ```
   What files make up this task manager app? Give me a short summary only.
   ```

   **Expected:** Copilot answers using the Level 1 sample app files, adding conversation history to the session.

2. **Check the current context** — see why clearing can be useful when the window starts to fill.

   ```
   /context
   ```

   **Expected:** The CLI shows context-window token usage, including conversation history and available capacity.

3. **Clear the conversation** — discard the current session history and start fresh in place.

   ```
   /clear
   ```

   **Expected:** Copilot starts a fresh conversation. Your working directory, settings, trusted folders, environment, selected model, and current mode are preserved.

4. **Verify the reset** — confirm that the new context has little or no conversation history.

   ```
   /context
   ```

   **Expected:** Conversation-history usage is much lower than before. Configuration and environment are still loaded.

> ⚠️ `/clear` abandons the current conversation. If you may need to return to it, use `/new` instead and resume the older session later.

## Key Concept

`/clear` is a session reset, not an environment reset. Since v1.0.11 it abandons the current conversation and starts a brand-new one in its place, while preserving working directory, Plan or Autopilot mode, allow-all grants, and model selection. That makes it useful for freeing context quickly, but different from `/compact`, which keeps a lossy summary.

## ✅ Checkpoint

- [ ] You ran `/clear` and saw the conversation reset.
- [ ] You can explain when `/clear`, `/new`, and `/compact` are the safer choice.

## Related

- `/new` — starts a fresh conversation while keeping the old session resumable.
- `/compact` — compresses history into a summary instead of discarding it.
- `/context` — shows whether conversation history is consuming your context window.
