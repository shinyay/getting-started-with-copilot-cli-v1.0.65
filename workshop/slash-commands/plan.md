# `/plan` — design before making changes

> **Aliases:** none · **Category:** Other · **Since:** GA · **Status:** GA

## Goal

You will enter Plan mode, ask Copilot for an implementation plan, and practice reviewing the plan before any code changes are made.

## When to Use It

Use `/plan` for complex, risky, or multi-file work where the approach matters as much as the edits. It differs from a normal prompt because Copilot drafts a plan for review instead of immediately implementing changes.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Enter Plan mode** — switch from normal interactive work into planning-only behavior.

   ```
   /plan
   ```

   **Expected:** Copilot indicates that you are in Plan mode.

2. **Ask for a safe plan** — request a documentation-oriented change so the plan is easy to review.

   ```
   Plan how you would add a short README section explaining how the task manager stores tasks. Do not edit files yet.
   ```

   **Expected:** Copilot analyzes the sample app and drafts a structured implementation plan instead of modifying files.

3. **Review the plan menu** — practice the review flow before accepting anything.

   ```
   Suggest that the plan include a verification step using the sample app's existing commands.
   ```

   **Expected:** Copilot refines the plan based on your feedback. When ready, the plan review menu lets you accept, view the full plan, or suggest changes.

4. **Leave planning intentionally** — accept or decline according to what the CLI presents.

   ```
   /diff
   ```

   **Expected:** If you did not approve implementation, `/diff` should show no file changes from the planning discussion.

> 📋 In v1.0.55 and later, the `exit_plan_mode` tool is offered only while you are actually in Plan mode.

## Key Concept

Plan mode separates design from execution. Copilot builds a structured plan in a dedicated panel, then asks you to review it before implementation. That review loop reduces rework because you can correct scope, files, and ordering before any edits happen.

> 💡 A strong plan prompt names the goal, constraints, files or areas to consider, and what “done” should mean.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/autopilot` — can implement a well-reviewed plan autonomously.
- `/research` — gathers deeper context before planning.
- `/diff` — verifies whether implementation changed files after planning.
