# `/after` — schedule a one-shot delayed prompt

> **Aliases:** `/loop` · **Category:** Other · **Since:** v1.0.49 · **Status:** 🧪 Experimental

## Goal

You will schedule a one-time delayed Copilot prompt and understand when delayed work is safer than leaving a long-running conversation open.

## When to Use It

Use `/after` for one follow-up action: a reminder, a later diagnostic check, or a slash command that should run once after a delay. Use `/every` instead when the same prompt should repeat on a schedule.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Enable experimental commands** — `/after` is experimental in v1.0.65, so turn on experimental features before scheduling.

   ```
   /experimental
   ```

   **Expected:** Copilot opens the experimental-features UI; enable experimental features if they are not already enabled.

2. **Schedule a short one-shot reminder** — use a natural-language delay so you can see the command queue work.

   ```
   /after 2 minutes remind me to review the task manager README
   ```

   **Expected:** Copilot confirms that a one-time prompt has been scheduled for roughly two minutes later.

3. **Schedule a delayed slash command** — practice the v1.0.62 behavior that allows scheduled prompts to run slash commands.

   ```
   /after 1 hour /chronicle standup
   ```

   **Expected:** Copilot confirms the delayed `/chronicle standup` command. It should run once at the scheduled time, not repeatedly.

4. **Inspect scheduled work** — verify that the one-shot task exists before you forget about it.

   ```
   /tasks
   ```

   **Expected:** Copilot lists scheduled or background work, including the delayed prompt if it has not fired yet.

> ⚠️ Scheduled prompts run later in your current Copilot environment. Only schedule actions that will still be safe if your repository state changes.

## Key Concept

`/after` is a one-shot scheduler: it queues exactly one future prompt using natural-language time expressions. That makes it useful for delayed checks without converting a reminder into recurring automation. In v1.0.65 it is still experimental, so you should enable it deliberately with `/experimental` and verify scheduled work with `/tasks`.

> 💡 A delayed slash command such as `/after 1h /chronicle standup` is useful when you want Copilot to summarize later context without keeping the task in your head.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/every` — schedules recurring prompts instead of one-shot prompts.
- `/experimental` — enables experimental features such as scheduling commands.
- `/tasks` — shows scheduled and background work so you can verify what will run.
