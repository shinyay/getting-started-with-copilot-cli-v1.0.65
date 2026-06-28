# `/sidekicks` — view running parallel sub-agents

> **Aliases:** none · **Category:** Models & Subagents · **Since:** GA · **Status:** GA

## Goal

You will inspect sidekick activity so you can understand what parallel sub-agents are doing during fleet or delegated work.

## When to Use It

Use `/sidekicks` when Copilot is working in parallel and you need visibility into subagent status, model choice, assigned task, and token use. Use `/tasks` when you need broader background-task management or to stop work.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Open the sidekick view before parallel work** — establish what an idle session looks like.

   ```
   /sidekicks
   ```

   **Expected:** The CLI lists active sidekicks if any exist, or shows that none are currently running.

2. **Enable a source of sidekicks** — fleet mode is the easiest way to create parallel sub-agent activity.

   ```
   /fleet
   ```

   **Expected:** Fleet mode is enabled or its state is shown.

3. **Ask for independent read-only analysis** — create work that can be split without editing files.

   ```
   Without editing files, inspect the task manager app and separately summarize command parsing, task data structures, and user-facing output.
   ```

   **Expected:** Copilot may spawn sidekicks if it decides parallel subagents are useful for the independent subtasks.

4. **Inspect sidekick status** — see who is doing what.

   ```
   /sidekicks
   ```

   **Expected:** The view shows sidekick identifiers and status such as running, idle, completed, or failed. When available, it also shows assignment, model, and token information.

5. **Move from visibility to management** — open the dashboard that can handle background work.

   ```
   /tasks
   ```

   **Expected:** You see background tasks, subagents, and shell sessions. Use this when you need management rather than read-only visibility.

## Key Concept

`/sidekicks` is an observability command. It helps you trust but verify parallel work by showing which subagents exist and what they are doing, while `/tasks` is the broader management surface. This distinction matters because fleet and delegated work can continue outside the main response stream.

> 💡 If Copilot's answer arrives before you run `/sidekicks`, the sidekicks may already be completed; that is still useful status information.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/fleet` — enables parallel sub-agent execution.
- `/tasks` — manages background tasks, agents, and shell sessions.
- `/delegate` — can create asynchronous work whose progress you may need to inspect.
