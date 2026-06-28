# `/streamer-mode` — hide sensitive screen-sharing details

> **Aliases:** none · **Category:** Help & Feedback · **Since:** v0.0.408 · **Status:** GA

## Goal

You will toggle streamer mode to reduce accidental disclosure while presenting, recording, or screen-sharing Copilot CLI.

## When to Use It

Use `/streamer-mode` before a live demo, classroom recording, or public stream. It hides display details that can distract viewers or reveal sensitive account/session information.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Turn streamer mode on** — prepare the terminal for sharing.

   ```
   /streamer-mode
   ```

   **Expected:** Copilot toggles streamer mode and hides sensitive information such as preview model names and quota indicators.

2. **Check the display** — look at model and quota areas in the interface.

   ```
   /statusline show
   ```

   **Expected:** The visible interface avoids details that streamer mode is designed to hide.

3. **Toggle it back when finished** — restore your normal local view.

   ```
   /streamer-mode
   ```

   **Expected:** Copilot exits streamer mode and restores the normal display.

## Key Concept

Streamer mode is a presentation safety switch. It does not change the model or permissions; it changes what the interface reveals while others can see your screen. Use it with theme and status-line settings to make demos both readable and safer.

> ⚠️ Streamer mode reduces visible sensitive details, but you should still avoid opening secrets, private logs, or confidential files while sharing.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/theme` — improves readability for recorded or projected terminals.
- `/settings` — manages persistent display preferences.
