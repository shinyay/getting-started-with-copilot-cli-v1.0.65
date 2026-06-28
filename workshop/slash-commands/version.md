# `/version` — show the installed CLI version

> **Aliases:** none · **Category:** Help & Feedback · **Since:** v1.0.5 · **Status:** GA

## Goal

You will use `/version` to confirm exactly which Copilot CLI build you are running and whether an update is available.

## When to Use It

Use `/version` before following version-sensitive instructions, reporting a bug, or comparing your CLI with a teammate's. It gives you a concrete baseline instead of relying on memory.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Show the installed version** — capture your current baseline.

   ```
   /version
   ```

   **Expected:** Copilot prints the installed CLI version and checks whether a newer version is available.

2. **Use the version for evidence** — pair it with changelog review.

   ```
   /changelog
   ```

   **Expected:** You can compare your installed version with the newest release entries.

3. **Decide whether to update** — do not update yet; just identify the next command.

   ```
   /help
   ```

   **Expected:** Help confirms `/update` is the command to use if you choose to install a newer release.

## Key Concept

Version checks make troubleshooting reproducible. Since v1.0.55, the update check authenticates release API requests to avoid rate limits, so `/version` is useful even in repeated workshop or classroom sessions.

> 📋 This lab is verified for Copilot CLI v1.0.65; if your output differs, check `/changelog` first.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/update` — installs the latest available CLI release.
- `/changelog` — explains what changed between versions.
