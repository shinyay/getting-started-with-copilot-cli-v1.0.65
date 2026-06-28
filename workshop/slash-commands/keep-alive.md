# `/keep-alive` — prevent sleep during long autonomous runs

> **Aliases:** none · **Category:** Session · **Since:** v1.0.36 · **Status:** GA

## Goal

You will toggle keep-alive so a long investigation, review, or background task is less likely to be interrupted by system sleep or session idling.

## When to Use It

Use `/keep-alive` before long autonomous work where you may step away from the terminal. Turn it off again when you are done so your machine can return to its normal power behavior.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Enable keep-alive** — prepare the session for a longer run.

   ```
   /keep-alive
   ```

   **Expected:** The CLI toggles keep-alive on for the current session, preventing idle timeout behavior during long work.

2. **Start a safe longer request** — practice with read-only work instead of file changes.

   ```
   Review the task manager app at a high level and list possible learning questions. Do not edit files or run commands.
   ```

   **Expected:** Copilot performs the read-only reasoning while the session remains protected from idle interruption.

3. **Inspect background-work options** — connect keep-alive to long-running workflows.

   ```
   /tasks
   ```

   **Expected:** The CLI shows task or background-agent management information if tasks are active or available.

4. **Toggle keep-alive off** — restore normal behavior when the long run is finished.

   ```
   /keep-alive
   ```

   **Expected:** Keep-alive is disabled for the current session.

> ⚠️ Keep-alive is for long-running sessions, not a substitute for reviewing tool permissions. Continue to supervise high-risk actions, especially in Autopilot.

## Key Concept

`/keep-alive` is a session-level toggle introduced in v1.0.36. It prevents the current session from idling out during long investigations, paused reviews, or background tasks controlled by the session idle-timeout mechanism. Pair it with careful scoping: keep the machine awake only while the long run is valuable.

## ✅ Checkpoint

- [ ] You toggled `/keep-alive` on and off.
- [ ] You can explain why keep-alive is useful before long `/tasks` or `/autopilot` work.

## Related

- `/tasks` — manages background tasks and agents that may run for a while.
- `/autopilot` — can perform longer goal-oriented runs where keep-alive may help.
