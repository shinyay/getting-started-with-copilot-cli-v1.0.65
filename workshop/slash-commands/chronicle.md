# `/chronicle` — browse session history, standups, search, and cost tips

> **Aliases:** none · **Category:** Information · **Since:** v0.0.419 · **Status:** GA

## Goal

You will use `/chronicle` to review session history, generate a standup summary, search past activity, and find personalized token or cost tips.

## When to Use It

Use `/chronicle` when you need to understand what happened across your Copilot CLI work, not just the current screen. It differs from `/session` because it focuses on timeline insights and history-derived summaries rather than session metadata.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Open your activity timeline** — start with the base command to see what Copilot has recorded about the session.

   ```
   /chronicle
   ```

   **Expected:** Copilot shows a chronological timeline with turns, tool calls, and notable events from the current session.

2. **Generate a standup summary** — use the standup view when you need a quick status update from recent work.

   ```
   /chronicle standup
   ```

   **Expected:** Copilot summarizes recent activity; in v1.0.65 this includes recent local sessions as well as the active one.

3. **Search prior activity** — look for a keyword or topic that might appear in previous session content.

   ```
   /chronicle search task manager
   ```

   **Expected:** Copilot searches session content by keyword or topic and returns matching history snippets when available.

4. **Ask for cost guidance** — let Copilot inspect usage patterns before you change habits.

   ```
   /chronicle cost-tips
   ```

   **Expected:** Copilot suggests personalized ways to reduce token or PRU cost, such as keeping prompts focused or reducing repeated context.

> 💡 `/chronicle` is available to all users, so it is a reliable way to review work even before you set up team-specific workflows.

## Key Concept

`/chronicle` turns session records into practical insight: what happened, what changed, what you can report, and where you might be spending unnecessary tokens. The base command is a timeline, while `standup`, `search`, and `cost-tips` answer specific history questions. Use it at natural breakpoints so your status updates and cost decisions are based on actual activity instead of memory.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/session` — inspect the current session's ID, metadata, and management actions.
- `/share` — export or share a session after reviewing what it contains.
- `/usage` — inspect quota, request, and token usage totals.
