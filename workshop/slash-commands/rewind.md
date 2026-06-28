# `/rewind` — roll back Copilot-owned changes or conversation history

> **Aliases:** `/undo` · **Category:** Session · **Since:** v1.0.13 · **Status:** 🧪 Experimental

## Goal

You will practice safely using the experimental rewind flow to return to an earlier checkpoint without treating your entire working tree as disposable.

## When to Use It

Use `/rewind` when Copilot took the conversation or file edits in the wrong direction and you want to back up to a checkpoint. It differs from cancelling with double-`Esc`: cancellation stops current work, while rewind chooses an earlier point from the session timeline.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Enable experimental commands** — `/rewind` is still experimental, so make the feature visible before using it.

   ```
   /experimental
   ```

   **Expected:** Copilot opens experimental settings or toggles where you can enable experimental slash commands.

2. **Open the rewind picker** — inspect checkpoints before choosing one because rewind can affect conversation state and Copilot-owned files.

   ```
   /rewind
   ```

   **Expected:** Copilot opens a timeline picker. Each checkpoint shows working-tree diff stats such as added and removed lines.

3. **Choose conversation-only rewind** — practice the lowest-risk option first so files stay as they are.

   ```
   /rewind
   ```

   **Expected:** After you select a checkpoint, Copilot offers conversation-only versus conversation + files. Choosing conversation-only rewinds the chat context without restoring files.

4. **Try the alias** — recognize the shorter command in other examples or teammates' workflows.

   ```
   /undo
   ```

   **Expected:** Copilot opens the same rewind flow as `/rewind`.

5. **Review before restoring files** — only choose file restoration after checking the preview.

   ```
   /diff
   ```

   **Expected:** You can review current changes before deciding whether a conversation + files rewind is appropriate.

> ⚠️ In the v1.0.63 experimental rework, `/rewind` no longer requires git and restores only files Copilot changed; your own edits are left intact. Still review the preview carefully, especially if you edited the same files manually.

## Key Concept

Rewind is checkpoint-based recovery for a Copilot session. The v1.0.63 rework narrows file restoration to Copilot-owned changes and separates conversation-only recovery from conversation + files recovery, which makes it safer than a broad working-tree reset but still important to verify.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/diff` — inspect file changes before or after a rewind.
- `/new` — start over in a fresh session instead of rolling this one back.
