# `/settings` — browse and edit user settings

> **Aliases:** none · **Category:** Help & Feedback · **Since:** v1.0.61 · **Status:** GA

## Goal

You will use `/settings` to inspect and change Copilot CLI user settings from the modern interactive dialog or a single inline command.

## When to Use It

Use `/settings` when you want to configure display, permissions, status line, or other user preferences. It is the modern replacement for hand-editing `~/.copilot/settings.json` because it shows all user settings in one searchable place.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Open the settings dialog** — browse settings safely before changing them.

   ```
   /settings
   ```

   **Expected:** A full-screen searchable dialog opens with all user settings.

2. **Practice the inline shape** — learn how one key can be set directly.

   ```
   /settings KEY VALUE
   ```

   **Expected:** Copilot treats `KEY` and `VALUE` as the setting name and value; use real keys only after checking the dialog.

3. **Open the active settings file** — use the editor shortcut from the dialog.

   ```
   Ctrl+E
   ```

   **Expected:** The active settings file opens in `$EDITOR` from the settings UI.

## Key Concept

`/settings` centralizes configuration that used to require manual JSON edits. Settings are user-level, so they can affect future sessions across repositories. Use the dialog to discover valid keys, then use inline changes only when you already know the exact key and value.

> 💡 Related settings include theme, status line, and instruction behavior; explore before editing so you understand the effect.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/theme` — changes color theme through a focused command.
- `/statusline` — configures the footer/status line.
- `/instructions` — shows instruction files that also influence behavior.
