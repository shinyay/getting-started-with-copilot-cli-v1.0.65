# `/reset-allowed-tools` — make Copilot ask again

> **Aliases:** none · **Category:** Permission · **Since:** GA · **Status:** GA

## Goal

You will clear per-session tool approvals so Copilot CLI prompts again the next time it wants to use a tool.

## When to Use It

Use `/reset-allowed-tools` after you selected "Allow for session," enabled too much trust during experimentation, or want to re-check what Copilot is about to do. It differs from `/allow-all off` because it resets the allowed tools list broadly, including per-tool grants.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Check blanket approval first** — know whether YOLO mode is active.

   ```
   /allow-all show
   ```

   **Expected:** The CLI reports the current allow-all permission state.

2. **Reset approvals** — clear session tool grants back to defaults.

   ```
   /reset-allowed-tools
   ```

   **Expected:** Copilot resets allowed tools. The command can be run even while an agent task is in progress; it affects future invocations rather than canceling work already underway.

3. **Verify allow-all is not active** — confirm the broadest bypass is gone.

   ```
   /allow-all show
   ```

   **Expected:** The CLI reports that allow-all mode is off or no longer enabled.

4. **Trigger a harmless future tool request** — observe that normal permission prompts return.

   ```
   List the files in this sample app, but ask before running any shell command.
   ```

   **Expected:** If Copilot chooses a tool that requires approval, the CLI prompts again instead of silently using the old per-session grant.

> ⚠️ `/reset-allowed-tools` does not undo file edits or stop an operation that already started. It only changes permission behavior for future tool calls.

## Key Concept

Per-session approvals reduce repeated prompts, but they can outlive the moment when they were safe. `/reset-allowed-tools` restores the default permission posture by reverting allow-all and per-tool grants, so the next tool use must earn your approval again. This is especially useful after a lab, debugging session, or accidental "Allow for session" choice.

## ✅ Checkpoint

- [ ] You ran `/reset-allowed-tools` and confirmed future tool use will prompt again.
- [ ] You can explain why resetting approvals is safer than leaving stale session grants active.

## Related

- `/allow-all` — toggles blanket approval that `/reset-allowed-tools` can revert.
- `/add-dir` — manages path access separately from tool approvals.
