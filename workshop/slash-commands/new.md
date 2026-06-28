# `/new` — start a fresh conversation without losing the old one

> **Aliases:** none · **Category:** Session · **Since:** v1.0.13 · **Status:** GA

## Goal

You will start an unrelated conversation while preserving your current settings, environment, working directory, model, and permission grants.

## When to Use It

Use `/new` when you want to context-switch but may need to resume the previous session. It differs from `/clear`, which abandons the current conversation instead of keeping it available in the session picker.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Name the current context mentally** — ask a question you might want to return to later.

   ```
   Summarize how the task manager stores tasks. Do not edit files.
   ```

   **Expected:** Copilot answers about the current app, and that exchange remains part of the current session.

2. **Start a new conversation** — move to a clean thread for a different task.

   ```
   /new
   ```

   **Expected:** The CLI opens a brand-new conversation. The previous session remains available to resume later.

3. **Check what carried over** — inspect session metadata after the switch.

   ```
   /session
   ```

   **Expected:** You see a new session with the same launching environment, working directory, active model, and workspace configuration.

4. **Confirm the new thread is independent** — ask an unrelated question without depending on the old history.

   ```
   What is one safe read-only command I can run to inspect this repository?
   ```

   **Expected:** Copilot answers from the fresh conversation. Pending queued messages from the old session are not carried over, and the active custom agent is reset as of v1.0.40.

## Key Concept

`/new` is for branching your attention, not deleting your past work. It starts a fresh conversation while keeping the current one in the background so `/resume` can return to it. Settings and environment persist, but the active custom agent resets and queued pending messages do not move into the new session.

## ✅ Checkpoint

- [ ] You started a new session with `/new`.
- [ ] You can state why `/new` is safer than `/clear` when old context may still matter.

## Related

- `/clear` — abandons the current conversation and starts over in place.
- `/resume` — returns to a previous session kept by `/new`.
- `/session` — shows the active session details.
