# `/theme` — switch the CLI color theme

> **Aliases:** none · **Category:** Help & Feedback · **Since:** v0.0.400 · **Status:** GA

## Goal

You will view and switch Copilot CLI themes so the terminal is comfortable for your environment.

## When to Use It

Use `/theme` when colors are hard to read, you are presenting, or you want visual consistency across machines. It is a focused display command, while `/settings` is the broader configuration dialog.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Show the current theme** — inspect before changing anything.

   ```
   /theme
   ```

   **Expected:** Copilot shows the current theme and available theme options.

2. **Switch themes** — choose a theme name from the list you saw.

   ```
   /theme <theme-name>
   ```

   **Expected:** Copilot applies the selected color theme.

3. **Return to the default if desired** — use the GitHub theme for workshop consistency.

   ```
   /theme github
   ```

   **Expected:** Copilot switches back to the GitHub theme, which is the default for all users in v1.0.64 and later.

## Key Concept

Themes affect readability and presentation, not agent behavior. In v1.0.65, the GitHub theme is the default for all users, making screenshots and classroom demos more consistent. The command can run while the agent is executing, so you can adjust display without interrupting long work.

> 💡 Pair `/theme` with `/streamer-mode` before recording or screen-sharing.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/statusline` — customizes footer content shown with the theme.
- `/settings` — browses all user settings.
- `/streamer-mode` — hides sensitive display details for demos.
