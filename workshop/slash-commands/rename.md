# `/rename` — give the current session a useful name

> **Aliases:** none · **Category:** Session · **Since:** v0.0.392 · **Status:** GA

## Goal

You will rename the current Copilot CLI session so it is easy to recognize later in `/resume` or `/session list`.

## When to Use It

Use `/rename` when the default session title is vague or when multiple workstreams look similar in the picker. A good name reduces the chance of resuming, sharing, or deleting the wrong session.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Rename with an explicit title** — choose a short name that captures the task and project.

   ```
   /rename level-1-task-manager-exploration
   ```

   **Expected:** Copilot renames the current session to `level-1-task-manager-exploration`.

2. **Verify the new name** — check the session dashboard so the name is visible before you rely on it.

   ```
   /session
   ```

   **Expected:** The session summary shows the updated name.

3. **Let Copilot generate a name** — use this when the conversation already contains enough context and you do not want to invent a title.

   ```
   /rename
   ```

   **Expected:** Copilot can auto-generate a name from the conversation history and apply it after confirmation or selection.

4. **Find it in saved sessions** — confirm the name helps future navigation.

   ```
   /session list
   ```

   **Expected:** Your renamed session is easier to identify in the recent-session list or picker.

## Key Concept

Session names are navigational metadata: they do not change files, model output, or the conversation itself. Renaming early is a small habit that pays off when `/resume` shows many entries with similar folders or timestamps.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/session` — view the current session name and metadata.
- `/resume` — use the name to find this session later.
