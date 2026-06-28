# `/rubber-duck` — Get an independent cross-model critique

> **Aliases:** none · **Category:** Code · **Since:** v1.0.49 · **Status:** GA

## Goal

You will ask an independent opposite-family model to critique the current work so you can spot assumptions before acting on them.

## When to Use It

Use `/rubber-duck` after Copilot proposes a plan, diagnosis, or implementation direction that you want challenged. It differs from `/review` because it critiques the current reasoning or work from another model family, not just the changed code.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/`.

1. **Create a plan to critique** — give the main session a concrete idea first.

   ```
   Plan how you would add a due-date field to tasks in this sample app. Do not edit files yet.
   ```

   **Expected:** Copilot proposes a plan involving models, storage, display, and command handling.

2. **Ask for independent critique** — use a different model family to challenge the plan.

   ```
   /rubber-duck
   ```

   **Expected:** Copilot returns an independent critique, calls out assumptions, and suggests questions or checks the main response may have missed.

3. **Resolve disagreements with evidence** — do not accept either model blindly.

   ```
   Compare the rubber-duck critique with the original plan and list which concerns are supported by files in this app.
   ```

   **Expected:** Copilot grounds the critique in actual files such as `models.py`, `task_manager.py`, or `main.py`.

4. **Inspect subagent configuration** — learn where the cross-model behavior is configured.

   ```
   /subagents
   ```

   **Expected:** The subagent configuration UI opens, where subagent model, effort, and context tier can be configured.

5. **Decide before editing** — turn critique into a better next step.

   ```
   Revise the due-date plan using only the critique points that are grounded in this codebase. Still do not edit files.
   ```

   **Expected:** Copilot produces a more careful plan and avoids unsupported assumptions.

## Key Concept

`/rubber-duck` sends relevant context to a different, opposite-family model for skeptical review. Cross-model critique can reveal blind spots, but it is another signal rather than automatic truth; verify disagreements against code, tests, and documentation.

> 💡 Use `/rubber-duck` before major edits, migrations, or debugging conclusions where a wrong assumption would be expensive.

## ✅ Checkpoint

- [ ] You ran `/rubber-duck` on a concrete plan or answer.
- [ ] You can explain how cross-model critique differs from code review.

## Related

- `/review` — reviews changed code for high-signal issues.
- `/subagents` — configures subagent model, effort, and context tier.
