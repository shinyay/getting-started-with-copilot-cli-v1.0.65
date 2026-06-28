# `/worktree` — Move work into a git worktree

> **Aliases:** `/move` · **Category:** Code · **Since:** v1.0.61 · **Status:** GA

## Goal

You will learn how `/worktree` creates an isolated git worktree and moves the active session there so parallel branch work does not disturb your current checkout.

## When to Use It

Use `/worktree` when you need a separate filesystem checkout for a branch, PR, or issue while keeping the current session context. It differs from `/fork`: `/fork` isolates the conversation, while `/worktree` isolates the working tree and branch.

## Try It

> 📋 **Playground:** use any git-backed workshop directory. If you have uncommitted changes, `/worktree` can move them along to the new worktree.

1. **Check your current context** — know where you are before moving.

   ```
   /cwd
   ```

   **Expected:** Copilot shows the current working directory.

2. **Create or switch to a worktree** — let Copilot prepare an isolated checkout.

   ```
   /worktree
   ```

   **Expected:** Copilot guides worktree creation or selection, switches the session working directory, and keeps the conversation context.

3. **Try the alias** — recognize the same workflow under its movement-oriented name.

   ```
   /move
   ```

   **Expected:** The `/move` alias opens the same worktree flow.

4. **Verify where the session moved** — confirm the active directory changed as expected.

   ```
   /cwd
   ```

   **Expected:** Copilot reports the worktree path as the session working directory.

5. **Understand branch naming behavior** — avoid surprise when branches contain slashes.

   ```
   Explain how /worktree names the directory when a branch name contains slashes, and why that matters for cleanup.
   ```

   **Expected:** Copilot explains that v1.0.65 uses a flat directory name for slash-containing branch names, making generated worktree paths easier to handle.

## Key Concept

A git worktree lets one repository have multiple checked-out branches at once. `/worktree` integrates that with Copilot CLI by creating the worktree, moving uncommitted changes along, and continuing the same session in the new location.

> ⚠️ Worktrees share repository history and object storage. Clean up finished worktrees with git after branches are merged or discarded.

## ✅ Checkpoint

- [ ] You opened the `/worktree` flow and verified the active working directory.
- [ ] You can explain when filesystem isolation is better than only forking a session.

## Related

- `/pr` — worktrees are useful for PR-focused fixes and review.
- `/fork` — create an independent conversation path without moving files.
