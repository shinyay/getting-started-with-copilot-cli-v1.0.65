# `/every` — schedule a recurring prompt

> **Aliases:** `/loop` · **Category:** Other · **Since:** v1.0.49 · **Status:** 🧪 Experimental

## Goal

You will schedule a recurring Copilot prompt and understand why repeating automation needs tighter safety checks than a one-shot reminder.

## When to Use It

Use `/every` when the same prompt should run repeatedly, such as a periodic status check or recurring summary. Use `/after` when you only need one delayed run.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Enable experimental commands** — recurring scheduling is experimental in v1.0.65.

   ```
   /experimental
   ```

   **Expected:** Copilot opens the experimental-features UI; enable experimental features if they are not already enabled.

2. **Schedule a natural-language recurrence** — practice the v1.0.61 natural-language scheduling support.

   ```
   /every weekday at 9am /chronicle standup
   ```

   **Expected:** Copilot confirms a recurring weekday schedule for the `/chronicle standup` command.

3. **Try a relative interval** — use a shorter schedule form for monitoring-style tasks.

   ```
   /every 30 minutes check whether the test run has completed
   ```

   **Expected:** Copilot confirms a recurring prompt that repeats about every 30 minutes.

4. **Inspect scheduled work** — verify recurring automation instead of relying on memory.

   ```
   /tasks
   ```

   **Expected:** Copilot lists scheduled or background work, including recurring prompts if they are active.

> ⚠️ Recurring prompts can keep acting after your context changes. Cancel or review schedules you no longer need, and remember that the `beepOnSchedule` setting controls completion beeps.

## Key Concept

`/every` is the recurring counterpart to `/after`. In v1.0.65 it supports natural-language cron, calendar, and relative duration expressions, and scheduled prompts can include slash commands. Because recurrence repeats decisions, you should keep prompts low-risk, inspect them with `/tasks`, and treat `/loop` as an alias only where your installed CLI exposes it for scheduling.

> 💡 Recurring summaries are safer than recurring edits because they produce information without changing files.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/after` — schedules a one-time delayed prompt.
- `/experimental` — enables experimental scheduling features.
