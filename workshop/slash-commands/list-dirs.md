# `/list-dirs` — inspect allowed directories

> **Aliases:** none · **Category:** Permission · **Since:** GA · **Status:** GA

## Goal

You will list the directories Copilot CLI can access and use that output to reason about what the agent is allowed to read or modify.

## When to Use It

Use `/list-dirs` before cross-directory work, after `/add-dir`, or whenever permission prompts are surprising. It differs from `/cwd` because it shows the whole allowed-directory set, not just the active working directory.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **List the initial access set** — see the baseline before adding anything.

   ```
   /list-dirs
   ```

   **Expected:** The CLI displays the working directory and any other directories already allowed for the session or location.

2. **Add a specific extra directory** — create a visible change in the access list.

   ```
   /add-dir ../level-2/sample-app
   ```

   **Expected:** Copilot adds the Level 2 sample app directory to the allowed file access list.

3. **List again** — verify the access set changed.

   ```
   /list-dirs
   ```

   **Expected:** The output includes the current Level 1 playground plus the Level 2 sample app you added.

4. **Compare with cwd** — separate active location from allowed locations.

   ```
   /cwd
   ```

   **Expected:** The current working directory is still `workshop/level-1/sample-app/`; `/add-dir` did not move the session.

> 💡 Run `/list-dirs` before approving broad file operations. It helps you catch accidental access to a directory you no longer need.

## Key Concept

Copilot CLI separates where the session is working from what paths it is allowed to access. The manual describes `/list-dirs` as displaying the working directory plus anything added with `/add-dir`. That makes it the quickest audit command for path permissions before you let the agent inspect files, run commands, or make edits.

## ✅ Checkpoint

- [ ] You listed allowed directories before and after using `/add-dir`.
- [ ] You can distinguish the active cwd from the allowed-directory list.

## Related

- `/add-dir` — adds directories that then appear in `/list-dirs`.
- `/cwd` — shows or changes the active working directory.
