# `/ide` — Connect Copilot CLI to your IDE

> **Aliases:** none · **Category:** Code · **Since:** v0.0.409 · **Status:** GA

## Goal

You will connect Copilot CLI to a running IDE so the agent can use open files, selections, and diagnostics as richer context.

## When to Use It

Use `/ide` when your editor already has the file, cursor, or diagnostic context that should guide the CLI. It differs from manually describing a file because the connection can expose current editor state directly.

## Try It

> 📋 **Playground:** open `workshop/level-1/sample-app/` in VS Code or another supported running editor, then launch `copilot` in the same directory.

1. **Open a meaningful file in the IDE** — give the connection useful context.

   ```
   Open task_manager.py in VS Code and place your cursor near the load_tasks function.
   ```

   **Expected:** Your IDE has the sample app open with an active file and cursor position.

2. **Start the IDE picker** — connect the CLI to the running editor session.

   ```
   /ide
   ```

   **Expected:** Copilot shows available IDE connections and lets you choose the active workspace; connections that have gone away are hidden from the picker.

3. **Ask a context-aware question** — use the editor state rather than retyping everything.

   ```
   Based on my connected IDE context, explain the function near my cursor and where it is called. Do not edit files.
   ```

   **Expected:** Copilot uses the connected IDE context to discuss the active file or nearby code.

4. **Compare with diff review** — see how IDE context supports code workflows.

   ```
   /diff
   ```

   **Expected:** If changes exist, `/diff` opens the review viewer; if not, it reports no relevant changes or shows branch diff fallback.

5. **Disconnect mentally when switching projects** — avoid stale assumptions.

   ```
   If I switch VS Code to a different project, what should I check before relying on IDE context again?
   ```

   **Expected:** Copilot reminds you to rerun `/ide` or confirm the connected workspace.

## Key Concept

`/ide` gives Copilot CLI editor-aware context, including open files, selections, cursor position, and diagnostics when available. In v1.0.65, the picker hides editor connections that have gone away, reducing stale connection noise.

> 💡 Use `/ide` when the important context is already on your screen; use `/diff` when the important context is what changed.

## ✅ Checkpoint

- [ ] You opened the IDE connection picker with `/ide`.
- [ ] You can explain why IDE context improves questions about active files and diagnostics.

## Related

- `/diff` — review actual file changes after editing from IDE-informed context.
- `/terminal-setup` — configure terminal input so multiline prompts work smoothly beside your editor.
