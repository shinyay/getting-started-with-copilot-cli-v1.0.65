# `/extensions` — manage CLI extensions

> **Aliases:** none · **Category:** Agent Environment · **Since:** v1.0.5 · **Status:** GA

## Goal

You will inspect loaded Copilot CLI extensions, understand where they come from, and use hot reload so extension edits take effect without restarting the CLI.

## When to Use It

Use `/extensions` when programmatic SDK extensions add tools, hooks, or slash commands to your session. It differs from `/plugin` because extensions are runtime code loaded from extension directories, while plugins are installable packages that may contain agents, skills, MCP servers, and extensions.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **List loaded extensions** — inspect the current extension state before changing anything.

   ```
   /extensions
   ```

   **Expected:** Copilot shows extensions it can see, including their enabled or failed status. Project extensions live under `.github/extensions/<name>/extension.mjs`; personal extensions live under `~/.copilot/extensions/<name>/extension.mjs`.

2. **Check environment visibility** — compare the extension list with the broader session environment.

   ```
   /env
   ```

   **Expected:** `/env` includes loaded extensions with status and source, so you can tell whether an extension came from the project, your personal config, or an installed plugin.

3. **Find enable and disable controls** — reopen the extension manager and inspect the actions for an extension without changing anything you still need.

   ```
   /extensions
   ```

   **Expected:** The extension manager lets you list, enable, disable, and reload extensions. Disable is useful for isolating a failing extension; enable restores it after you trust or fix it.

4. **Practice the hot-reload command** — run reload even if you have not edited an extension.

   ```
   /extensions reload
   ```

   **Expected:** Copilot reloads extension definitions without restarting the CLI. After editing an `extension.mjs`, new tools, hooks, and slash commands become available immediately after this command.

5. **Inspect failures safely** — if an extension is marked failed, use the log path shown by the CLI instead of guessing from the source code.

   ```
   /extensions
   ```

   **Expected:** Since v1.0.55, per-extension log files are captured. The list or detail view should point you toward logs that explain load errors.

6. **Connect extensions to real work** — ask Copilot what extension-provided commands or tools are available in this session.

   ```
   Which loaded extensions add tools or slash commands in this session?
   ```

   **Expected:** Copilot summarizes extension-provided capabilities when any are loaded, or explains that no extension-provided capabilities are currently active.

## Key Concept

Extensions are executable ES modules that join a running Copilot CLI session through the Copilot SDK. `/extensions reload` is important because extension development is iterative: you edit code, reload, and test in the same session. Plugins can also ship extensions since v1.0.62, so `/env` is useful for understanding both status and source.

> ⚠️ Extensions run code from your project, personal directory, or plugins. Only enable extensions from sources you trust.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/plugin` — installs and manages packages that can include extensions.
- `/skills` — manages markdown-based capabilities that can appear as slash commands.
- `/env` — shows loaded extensions, their source, and other active environment inputs.
