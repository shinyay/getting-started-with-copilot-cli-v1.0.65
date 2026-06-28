# `/terminal-setup` — Configure terminal keybindings

> **Aliases:** none · **Category:** Code · **Since:** GA · **Status:** GA

## Goal

You will open the terminal setup flow and learn why keybindings such as Shift+Enter and Ctrl+Backspace matter for effective Copilot CLI prompting.

## When to Use It

Use `/terminal-setup` when multiline prompts, editing shortcuts, or terminal-specific keybindings do not behave as expected. It differs from `/ide` because it configures your terminal input behavior, not editor context.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` from the terminal you normally use.

1. **Open the setup flow** — let Copilot detect your terminal.

   ```
   /terminal-setup
   ```

   **Expected:** Copilot detects the terminal type and provides or applies the appropriate configuration for multiline input, including Shift+Enter where supported.

2. **Test multiline input** — verify why setup matters for real prompts.

   ```
   Explain the task model in this app.
   Include storage, display, and completion status.
   Do not edit files.
   ```

   **Expected:** You can enter a multi-line prompt cleanly instead of accidentally submitting too early.

3. **Check Windows Terminal behavior if applicable** — recognize the v1.0.65 keybinding improvement.

   ```
   If I use Windows Terminal, what extra keybinding can /terminal-setup add in v1.0.65?
   ```

   **Expected:** Copilot explains that the setup can add a Ctrl+Backspace binding for Windows Terminal.

4. **Pair with IDE workflow** — make terminal and editor use comfortable together.

   ```
   /ide
   ```

   **Expected:** If an IDE connection is available, Copilot opens the picker; otherwise it explains that no running editor connection is available.

5. **Know when to rerun setup** — terminal configuration is environment-specific.

   ```
   When should I rerun /terminal-setup?
   ```

   **Expected:** Copilot explains that you should rerun it after changing terminal apps, profiles, machines, or keybinding configuration.

## Key Concept

Good prompts are often multi-line: they include context, constraints, and verification criteria. `/terminal-setup` reduces input friction by configuring terminal keybindings such as Shift+Enter for newline, and v1.0.65 adds a Ctrl+Backspace binding for Windows Terminal.

> 💡 If your prompt editor feels awkward, fix the terminal setup before blaming the model or shortening useful context.

## ✅ Checkpoint

- [ ] You opened `/terminal-setup` in your normal terminal.
- [ ] You can explain how terminal keybindings improve prompt quality and editing speed.

## Related

- `/ide` — connect CLI context to a running editor.
- `/statusline` — customize the terminal status line after input behavior is comfortable.
