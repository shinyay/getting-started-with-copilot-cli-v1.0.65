# `/app` — open GitHub's app or browser view

> **Aliases:** none · **Category:** Other · **Since:** v1.0.62 · **Status:** GA

## Goal

You will use `/app` to jump from the terminal to the richer GitHub app or browser experience for the current context.

## When to Use It

Use `/app` when terminal output is too narrow for reviewing repository, issue, pull request, or session context. It complements commands such as `/pr` by opening the full GitHub UI when you need navigation, comments, checks, or visual review.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Check your current context** — know what repository or session Copilot will try to open.

   ```
   /session
   ```

   **Expected:** Copilot shows the current session and repository context.

2. **Open the GitHub surface** — ask Copilot CLI to open the relevant app or browser fallback.

   ```
   /app
   ```

   **Expected:** Copilot opens the GitHub app if available, or falls back to a browser view for the current context.

3. **Return to the terminal** — continue working after using the visual UI.

   ```
   /pr view
   ```

   **Expected:** If the current branch has a pull request, Copilot shows PR details in the terminal; otherwise it explains that no PR is associated.

## Key Concept

`/app` is a context bridge. Copilot CLI is optimized for terminal workflows, but some GitHub tasks are easier in the full app or browser UI. The command uses the current context, so checking `/session` first helps you understand what will open.

> 💡 Use `/app` after Copilot summarizes something and you want to inspect the original GitHub page yourself.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/pr` — creates, views, and repairs pull requests from the terminal.
- `/ide` — connects Copilot CLI to a running editor instead of a browser surface.
