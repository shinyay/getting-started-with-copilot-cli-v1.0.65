# `/fleet` — enable parallel sub-agent execution

> **Aliases:** none · **Category:** Models & Subagents · **Since:** v0.0.411 · **Status:** GA

## Goal

You will enable fleet mode and understand when parallel sub-agents help more than a single sequential conversation.

## When to Use It

Use `/fleet` for decomposable work, such as checking several independent files or drafting tests for unrelated modules. Avoid it for tightly coupled debugging where each step depends on the previous result.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Enable fleet mode** — turn on parallel sub-agent execution for suitable tasks.

   ```
   /fleet
   ```

   **Expected:** Copilot enables fleet mode or shows the fleet-mode state. The command is available in the Models & Subagents category and has existed since v0.0.411.

2. **Give a parallel-friendly read-only task** — choose independent questions so sidekicks can split work safely.

   ```
   Inspect this sample app without editing files. Summarize the CLI entry point, the task storage model, and one user workflow as three separate findings.
   ```

   **Expected:** Copilot may dispatch subagents in parallel when it decides the work can be split. Since v0.0.412, an orchestrator validates subagent work and can dispatch more work as needed.

3. **Watch parallel activity** — inspect what fleet mode started.

   ```
   /sidekicks
   ```

   **Expected:** You see running, idle, completed, or failed sidekicks, along with task and model information when sidekicks exist.

4. **Check background work** — use the management dashboard if anything is still running.

   ```
   /tasks
   ```

   **Expected:** Background tasks, subagents, and shell sessions appear with status icons such as running, completed, failed, or paused.

5. **Review usage impact** — parallelism is faster, not free.

   ```
   /usage
   ```

   **Expected:** Usage reflects the session's work. Fleet mode can consume more PRUs because each subagent has its own context window.

## Key Concept

Fleet mode trades coordination overhead and usage for throughput. It is most valuable when the task naturally splits into independent chunks and the orchestrator can validate results. If work is sequential or stateful, a single agent usually gives clearer reasoning and lower cost.

> ⚠️ Do not use fleet mode just because a task is large; use it when the task is parallelizable.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/sidekicks` — shows the running parallel sub-agents created by fleet or delegation.
- `/tasks` — manages background tasks and agents.
- `/delegate` — hands work to an asynchronous coding agent.
- `/subagents` — configures the models and effort used by subagents.
