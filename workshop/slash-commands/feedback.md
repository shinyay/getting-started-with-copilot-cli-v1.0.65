# `/feedback` — send feedback to the Copilot team

> **Aliases:** none · **Category:** Help & Feedback · **Since:** GA · **Status:** GA

## Goal

You will open the feedback flow and learn what information makes bug reports or feature requests useful.

## When to Use It

Use `/feedback` when you want to report a bug, request a feature, or share survey feedback from inside the CLI. It is better than an informal note because it guides you through the right feedback category.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Open the feedback menu** — inspect the available categories.

   ```
   /feedback
   ```

   **Expected:** Copilot opens an interactive feedback flow for survey, bug report, or feature request feedback.

2. **Gather troubleshooting context first** — practice the command you would run before a bug report.

   ```
   /diagnose
   ```

   **Expected:** Copilot summarizes logs and suggested checks that can make your feedback more actionable.

3. **Return to help if needed** — confirm where feedback sits in the command list.

   ```
   /help
   ```

   **Expected:** `/feedback` appears in Help & Feedback with related support commands.

## Key Concept

Good feedback includes what you expected, what happened, what version you used, and any diagnostic clues. `/feedback` opens the right flow, but you do not have to submit during this lab; the goal is to learn how to prepare a high-signal report.

> ⚠️ The feedback flow may ask for details. Do not submit private code, secrets, or sensitive logs.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/diagnose` — gathers evidence before a bug report.
- `/help` — shows where feedback and support commands live.
