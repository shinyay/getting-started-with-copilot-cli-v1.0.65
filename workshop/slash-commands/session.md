# `/session` — view and manage the current session

> **Aliases:** none · **Category:** Session · **Since:** GA · **Status:** GA

## Goal

You will inspect the current Copilot CLI session, identify its saved session ID, and understand which session-management subcommands are available.

## When to Use It

Use `/session` when you need to confirm where Copilot is working, what session you are in, or whether the session has been exported or shared. It is the session dashboard; use neighboring commands like `/resume`, `/rename`, and `/new` when you already know the action you want.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Open the session summary** — start by checking the current session because it explains the context Copilot will preserve.

   ```
   /session
   ```

   **Expected:** Copilot shows session information such as ID, name, creation time, working directory, active model, and workspace configuration.

2. **Show the detailed info table** — use the explicit info view when you need share/export state, not just the basic summary.

   ```
   /session info
   ```

   **Expected:** Copilot shows a table that includes session metadata plus remote export or sharing status.

3. **Display and copy the session ID** — capture the durable identifier so you can reference this exact conversation later.

   ```
   /session id
   ```

   **Expected:** Copilot displays the current session ID and copies it to your clipboard.

4. **Review available management actions** — learn the related subcommands before using a destructive one.

   ```
   /session list
   ```

   **Expected:** Copilot opens or displays recent saved sessions; the session picker also supports deletion and sort controls in supported versions.

> ⚠️ Commands such as `/session delete <id>` and `/session delete-all` remove saved sessions. Practice with read-only subcommands first.

## Key Concept

A Copilot CLI session is more than the visible transcript: it includes the working directory, model context, session name, and saved history that later commands can resume, rename, export, or delete. `/session` centralizes that state so you can verify the exact conversation you are operating on before switching or sharing it.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/resume` — return to a saved session from the picker.
- `/rename` — give the current session a memorable name.
- `/new` — start a separate fresh session while keeping this one resumable.
