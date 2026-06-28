# `/tasks` — manage background tasks and agents

> **Aliases:** none · **Category:** Models & Subagents · **Since:** v0.0.404 · **Status:** GA

## Goal

You will inspect the background-task dashboard and understand how Copilot tracks subagents and long-running shell work.

## When to Use It

Use `/tasks` when work continues outside the current response: background agents, subagents, or shell sessions. Use `/sidekicks` when you only need visibility into parallel sub-agents.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Open the task dashboard** — start with the management surface.

   ```
   /tasks
   ```

   **Expected:** The CLI shows running and recently completed work. In v1.0.65-era behavior, statuses use consistent icons such as running, completed, failed, and paused.

2. **Create safe shell activity through Copilot** — ask for a harmless read-only command that may appear in task tracking.

   ```
   Run a read-only command to list the files in this sample app, then summarize what each file appears to do. Do not edit files.
   ```

   **Expected:** Copilot may run a shell command and summarize the app. If the shell session is long-running, `/tasks` is where you manage it.

3. **Inspect recent activity** — see what the dashboard recorded.

   ```
   /tasks
   ```

   **Expected:** The dashboard shows running or recent activity for background agents, subagents, or shell sessions when present. Recent Activity has been part of background-agent tracking since v0.0.407.

4. **Learn the background promotion behavior** — recognize what happens during long-running shell work.

   ```
   /tasks
   ```

   **Expected:** In v1.0.62 and later, a running shell can be promoted to the background and keep running after the turn ends. You manage that continued work from `/tasks`.

5. **Compare with sidekick visibility** — separate management from observation.

   ```
   /sidekicks
   ```

   **Expected:** `/sidekicks` focuses on parallel sub-agents, while `/tasks` covers the broader set of background agents and shell sessions.

## Key Concept

`/tasks` is the control room for work that outlives a single response. It gives you a place to monitor background agents, subagents, and shell sessions, including work that was promoted to the background. This prevents long-running operations from disappearing from view while still letting you continue the conversation.

> ⚠️ Background does not mean free or risk-free. Check status before assuming a command finished, and use `/usage` after agent-heavy sessions.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/sidekicks` — focuses on parallel sub-agent status.
- `/fleet` — can create multiple sub-agent tasks.
- `/keep-alive` — helps prevent sleep during long-running work.
