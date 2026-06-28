# `/resume` — return to a saved session

> **Aliases:** none · **Category:** Session · **Since:** v0.0.386 · **Status:** GA

## Goal

You will resume previous Copilot CLI work and understand how the saved working directory affects the restored session.

## When to Use It

Use `/resume` when you want to continue a prior conversation instead of starting over or relying on memory. It is different from `/new`: `/resume` reopens saved context, while `/new` creates a fresh conversation.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Open the session picker** — browse saved sessions so you can choose the exact workstream to continue.

   ```
   /resume
   ```

   **Expected:** Copilot opens a picker of previous sessions. The Folder column shows each session's saved working directory so you can avoid resuming the wrong project.

2. **Search within the picker** — narrow the list when you have many sessions.

   ```
   /
   ```

   **Expected:** The picker lets you search saved sessions before selecting one.

3. **Resume from startup with the shorthand flag** — practice the command-line equivalent for non-interactive launches.

   ```
   copilot -r
   ```

   **Expected:** Copilot starts in resume mode and opens the previous-session picker.

4. **Override the saved working directory when needed** — use this when the code moved or you intentionally want a different checkout.

   ```
   copilot -r -C workshop/level-1/sample-app
   ```

   **Expected:** Copilot resumes a saved session but uses the directory supplied with `-C` instead of the saved working directory.

> 💡 `/resume` also supports cloud agent sessions, so the picker can bridge work that began outside your local terminal.

## Key Concept

Resuming restores a saved conversation, and by default it reopens in the working directory recorded with that session. That default protects context because file paths, instructions, and permissions are often project-specific; `-C <dir>` is the intentional override for moved repositories or alternate checkouts.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/session` — inspect the current session before deciding what to resume.
- `/new` — start unrelated work without discarding the current session.
- `/fork` — branch a current conversation into a separate workstream.
