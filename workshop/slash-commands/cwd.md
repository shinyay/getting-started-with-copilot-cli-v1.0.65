# `/cwd` — show or change the working directory

> **Aliases:** `/cd` · **Category:** Permission · **Since:** GA · **Status:** GA

## Goal

You will inspect and change Copilot CLI's working directory, then return to the default playground so you understand where relative paths and local context come from.

## When to Use It

Use `/cwd` when the task should happen from a different project or subdirectory. It differs from `/add-dir`: `/cwd` changes the active working directory, while `/add-dir` only grants additional filesystem access.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Show where the session starts** — establish the base path for relative commands.

   ```
   /cwd
   ```

   **Expected:** Copilot shows `workshop/level-1/sample-app/` as the current working directory.

2. **Change with the alias** — move to another sample app using `/cd`.

   ```
   /cd ../level-2/sample-app
   ```

   **Expected:** The session working directory changes to `workshop/level-2/sample-app/`.

3. **Verify the change** — confirm before asking Copilot to read or edit files.

   ```
   /cwd
   ```

   **Expected:** Copilot reports the Level 2 sample app path.

4. **Return to the default playground** — keep later labs predictable.

   ```
   /cwd ../level-1/sample-app
   ```

   **Expected:** The session working directory changes back to `workshop/level-1/sample-app/`.

5. **Practice completion-aware navigation** — start another path and observe suggestions before committing.

   ```
   /cd ../level-3/
   ```

   **Expected:** Path completion offers matching directories, including symlinked directories when present.

> 💡 In v1.0.65, `/cd` persists the working directory in session state, so resuming the session returns to that directory and custom agents in the new directory are discovered.

## Key Concept

The working directory is the anchor for relative paths, local instruction discovery, and many permission decisions. `/cwd` with no argument shows that anchor; `/cwd <path>` or `/cd <path>` changes it. Changing directories is a stronger context shift than adding a directory because Copilot now treats the new location as the active project root for subsequent work.

## ✅ Checkpoint

- [ ] You showed the current working directory, changed it, and changed it back.
- [ ] You can explain when changing cwd is better than adding an allowed directory.

## Related

- `/add-dir` — grants access to another directory without moving the session.
- `/list-dirs` — shows which directories are currently accessible.
