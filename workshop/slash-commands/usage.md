# `/usage` — show quota, request, and token usage

> **Aliases:** none · **Category:** Session · **Since:** v0.0.333 · **Status:** GA

## Goal

You will inspect premium-request quota and token usage so you can understand the cost profile of your current Copilot CLI work.

## When to Use It

Use `/usage` when you want quota progress, session totals, model totals, or token accounting. Use `/context` instead when your question is whether the active model's context window is filling up.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Show usage metrics** — start with the built-in accounting view.

   ```
   /usage
   ```

   **Expected:** The CLI shows session usage metrics such as premium request consumption, session duration, code-change counts, and per-model token totals.

2. **Generate a small response** — create a little more measurable activity.

   ```
   Give me a two-sentence explanation of what a task manager CLI is. Do not inspect files.
   ```

   **Expected:** Copilot replies briefly, adding to session token totals.

3. **Review usage again** — compare the totals after another turn.

   ```
   /usage
   ```

   **Expected:** Usage reflects the additional turn. In v1.0.65, quota progress bars cover session and weekly limits, cache-write tokens are shown, and totals are grouped per model.

4. **Check which model affects accounting** — model choice can change token and PRU patterns.

   ```
   /model
   ```

   **Expected:** You see the live model list. The default in this workshop revision is Claude Sonnet 4.5, but run `/model` because available models and multipliers can vary.

## Key Concept

`/usage` answers “how much have I consumed?” while `/context` answers “how full is the working memory?” Both involve tokens, but they support different decisions. Use `/usage` for quota awareness and per-model accounting, especially before long autonomous work or after running sub-agents.

## ✅ Checkpoint

- [ ] You ran `/usage` twice and compared the session totals.
- [ ] You can explain the difference between quota usage and context-window pressure.

## Related

- `/context` — visualizes active context-window consumption.
- `/model` — shows the models that influence token totals and request multipliers.
