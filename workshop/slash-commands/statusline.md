# `/statusline` — customize the terminal footer

> **Aliases:** `/footer` · **Category:** Help & Feedback · **Since:** v1.0.30 · **Status:** GA

## Goal

You will inspect and customize the Copilot CLI status line so the footer shows the session metadata you actually need.

## When to Use It

Use `/statusline` when you want quick visibility into model, context window, git branch, username display, or custom status output. It is more focused than `/settings` because it opens the status-line configurator directly.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Open the configurator** — review the fields available for the footer.

   ```
   /statusline
   ```

   **Expected:** Copilot opens a configurator for the persistent terminal status line.

2. **Show current configuration** — inspect without changing anything.

   ```
   /statusline show
   ```

   **Expected:** Copilot displays the current status line configuration.

3. **Learn the alias** — confirm `/footer` reaches the same feature.

   ```
   /footer
   ```

   **Expected:** Copilot opens the same status line configuration experience.

## Key Concept

The status line is persistent context for your eyes: it can show metadata such as model, context window, branch, and username. Advanced users can configure a custom `statusLine.command`, and changes are stored under `statusLine` in user settings. Since v1.0.55, `/statusline` can run while the agent is executing.

> 💡 Use `/settings` if you want to browse all user settings, not only the footer.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/theme` — changes the visual appearance around the status line.
- `/settings` — edits the underlying user settings.
