# `/diff` — Review changes visually

> **Aliases:** none · **Category:** Code · **Since:** v0.0.389 · **Status:** GA

## Goal

You will create a small safe edit, open the Copilot CLI diff viewer, and practice the navigation features that make code review faster than reading raw `git diff` output.

## When to Use It

Use `/diff` whenever you want to inspect what changed before asking for review, committing, or creating a PR. It is more review-oriented than plain `git diff` because it adds search, highlighted matches, file navigation, inline comments, sticky headers, and session-aware change tracking.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` for this lab.

1. **Create a harmless change first** — `/diff` needs changes to show, so ask Copilot to make a tiny documentation-style edit rather than changing program behavior.

   ```
   Add one short comment above the DEFAULT_STORAGE_FILE setting in config.py explaining that it stores the task data file name. Do not change behavior.
   ```

   **Expected:** Copilot edits `config.py` with a small comment-only change.

2. **Open the diff viewer** — inspect the exact change before you trust it.

   ```
   /diff
   ```

   **Expected:** A full-screen diff viewer opens with syntax highlighting and line-level context for the changed file.

3. **Practice navigation** — move through the diff using review keys instead of scrolling randomly.

   ```
   In the /diff viewer, try j/k, g/G, Ctrl+D/Ctrl+U, / to search, n/N to move between matches, w to hide whitespace-only changes, then q to exit.
   ```

   **Expected:** `j`/`k` move through the diff, `g`/`G` jump to top or bottom, `Ctrl+D`/`Ctrl+U` page, search highlights matches, `n`/`N` navigates matches, `w` toggles whitespace-only changes, and `q` exits.

4. **Add an inline comment if useful** — learn how review notes become follow-up context.

   ```
   Reopen /diff, navigate to the changed line, press c, and add: "Comment is clear; keep behavior unchanged."
   ```

   **Expected:** The inline comment editor records your note so Copilot can use it in later prompts.

5. **Confirm branch fallback behavior** — understand what happens when there are no unstaged changes.

   ```
   If you later stage or commit everything, run /diff again to see the branch diff fallback when no unstaged changes remain.
   ```

   **Expected:** In v1.0.65, `/diff` can default to the branch diff when there are no unstaged changes.

## Key Concept

`/diff` is a purpose-built review surface for Copilot-assisted coding. In v1.0.65 it includes content search with highlighted matches and `n`/`N` navigation, a file tree sidebar, an inline comment editor, Vim-style movement, continuous scroll with sticky file and hunk headers, `w` for whitespace-only changes, and branch-diff fallback when unstaged changes are absent.

> 💡 Use `/diff` before `/review`: visual inspection catches intent mismatches, while AI review catches bugs you may miss.

## ✅ Checkpoint

- [ ] You created a safe change and inspected it with `/diff`.
- [ ] You can use the diff viewer keys to search, navigate, comment, and hide whitespace-only noise.

## Related

- `/review` — run an AI code review after visually inspecting the diff.
- `/pr` — create or inspect a pull request after reviewing local changes.
- `/rewind` — revert Copilot changes if the diff shows the wrong direction.
