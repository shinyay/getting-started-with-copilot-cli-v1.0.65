# `/update` — update Copilot CLI

> **Aliases:** `/upgrade` · **Category:** Help & Feedback · **Since:** v0.0.412 · **Status:** GA

## Goal

You will learn how `/update` upgrades Copilot CLI and how to avoid accidental restarts during active work.

## When to Use It

Use `/update` after reviewing `/version` and `/changelog`, especially when a lab depends on a newer command. It is different from `/restart` because it downloads a newer CLI build before restarting.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Check before changing anything** — confirm your current release first.

   ```
   /version
   ```

   **Expected:** Copilot shows the installed version and whether an update is available.

2. **Start the update flow** — observe the prompt before agreeing to restart.

   ```
   /update
   ```

   **Expected:** Copilot checks for the latest release, downloads if needed, and prompts for restart.

3. **Learn the prerelease option** — only use this when you intentionally want prerelease builds.

   ```
   /update prerelease
   ```

   **Expected:** Copilot fetches the latest prerelease build instead of the latest stable release.

## Key Concept

`/update` changes the CLI installation, so treat it like a maintenance command. Since v1.0.44 it accepts the optional `prerelease` argument, and since v1.0.52 it preserves the current session ID after restarting. That preservation helps continuity, but the command can still interrupt your flow.

> ⚠️ `/update` restarts the CLI after updating. Finish or save important work before accepting the restart.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/version` — checks whether you need an update.
- `/restart` — restarts without downloading a new release.
