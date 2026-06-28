# `/help` — show CLI help and shortcuts

> **Aliases:** none · **Category:** Help & Feedback · **Since:** GA · **Status:** GA

## Goal

You will use `/help` to discover available slash commands, keyboard shortcuts, and instruction-file locations without leaving the CLI.

## When to Use It

Use `/help` when you are unsure which command, shortcut, or instruction source applies. It is safer than guessing because it reflects the commands available in your installed CLI.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Open the full help view** — start with the authoritative in-product command list.

   ```
   /help
   ```

   **Expected:** Copilot shows categorized slash commands, keyboard shortcuts, and instruction-file locations.

2. **Compare quick help** — type the bare word to see the lightweight overlay.

   ```
   help
   ```

   **Expected:** The quick-help overlay opens without using a slash command.

3. **Find instruction sources** — scan the help output for instruction paths.

   ```
   /help
   ```

   **Expected:** The help text includes standard repo and user instruction locations, including `$HOME/.copilot/instructions/**/*.instructions.md` in v1.0.61 and later.

## Key Concept

`/help` is the first command to use when the CLI behaves differently than expected. Slash commands change over time, and the help screen is tied to your installed version. In v1.0.65 it also helps you audit where instructions can come from, which matters because loaded instruction files shape every Copilot response.

> 💡 Type `/` at the prompt when you want the fuzzy command picker instead of the full help screen.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/changelog` — checks what changed in recent CLI releases.
- `/version` — confirms which CLI version your help output describes.
