# `/autopilot` — toggle autonomous task execution

> **Aliases:** `/goal` · **Category:** Other · **Since:** v1.0.45; objective form v1.0.55 · **Status:** GA

## Goal

You will switch into Autopilot mode, give Copilot a focused objective, and understand why autonomous execution needs a clear scope and review.

## When to Use It

Use `/autopilot` for well-defined, low-ambiguity work where Copilot can safely continue through multiple steps. Use `/plan` first when the task is complex, risky, or needs human agreement before implementation.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Toggle Autopilot mode** — switch from interactive approval-by-turn behavior to autonomous execution.

   ```
   /autopilot
   ```

   **Expected:** Copilot indicates that Autopilot mode is active. In v1.0.65, Autopilot is GA and does not require `/experimental`.

2. **Give a focused objective** — use the objective form so Copilot knows what success means.

   ```
   /autopilot Inspect the task manager CLI and summarize how tasks are stored without modifying files
   ```

   **Expected:** Copilot works toward the stated objective and keeps the run focused on that goal.

3. **Try the alias** — practice the goal-oriented alias introduced for focused Autopilot work.

   ```
   /goal Explain one safe improvement you would make to the task manager CLI, but do not edit files
   ```

   **Expected:** Copilot treats `/goal` as the same focused Autopilot workflow.

4. **Review the result** — confirm whether Autopilot returned to interactive mode after completion.

   ```
   /session
   ```

   **Expected:** After the agent calls `task_complete`, Copilot returns to Interactive mode automatically in v1.0.64 and later.

> ⚠️ Autopilot auto-approves and runs continuously within its permission policy. Use it carefully, especially outside disposable branches or read-only objectives.

## Key Concept

Autopilot mode lets Copilot continue planning, reading, editing, running commands, and verifying until it decides the task is complete or limits are reached. The objective form, `/autopilot <objective>`, is safer than a vague toggle because it gives the agent a target. Since v1.0.64, completion returns the session to Interactive mode after `task_complete`, so you can review before continuing.

> 💡 A good Autopilot objective includes scope, success criteria, and safety constraints such as “do not modify files” for exploration.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/plan` — designs an implementation plan before autonomous execution.
- `/goal` — alias for focused Autopilot objectives.
- `/fleet` — enables parallel sub-agent execution for broader autonomous work.
