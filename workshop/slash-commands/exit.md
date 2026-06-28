# `/exit` — leave Copilot CLI

> **Aliases:** none · **Category:** Other · **Since:** GA · **Status:** GA

## Goal

You will exit Copilot CLI intentionally and learn how `/exit print` preserves a readable session transcript before the terminal session closes.

## When to Use It

Use `/exit` when you are done with the current CLI process. Use `/restart` instead when you want to reload the CLI while preserving the current session.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Review session context before leaving** — check what you are about to close.

   ```
   /session
   ```

   **Expected:** Copilot shows the current session details so you can decide whether to keep, share, or print anything first.

2. **Print then exit** — use the v1.0.49 print form when you want the transcript in your terminal scrollback.

   ```
   /exit print
   ```

   **Expected:** Copilot prints the session transcript to the terminal and exits the CLI.

3. **Try the bare word form in a new session** — relaunch `copilot`, then use the no-slash exit form added in v1.0.2.

   ```
   exit
   ```

   **Expected:** Copilot exits the CLI even though you did not type a leading slash.

> 💡 If you only need to start a fresh conversation, `/new` is less disruptive than exiting the whole process.

## Key Concept

`/exit` closes the CLI process, while session-oriented commands such as `/new`, `/restart`, and `/resume` change what you are working on without the same finality. The `print` variant is useful for teaching, audits, or handoffs because it leaves the conversation visible in the terminal before shutdown.

> ⚠️ Run `/exit` only when you are ready to leave Copilot CLI; the lab intentionally ends the session.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/restart` — hot-restarts the CLI while preserving the session.
- `/new` — starts a fresh conversation without closing the CLI process.
