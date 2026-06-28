# `/lsp` — Inspect and reload language-server config

> **Aliases:** none · **Category:** Code · **Since:** GA · **Status:** GA

## Goal

You will inspect Language Server Protocol configuration, test it, and reload it without restarting the Copilot CLI session.

## When to Use It

Use `/lsp` when diagnostics, symbols, or language-aware behavior seem missing or stale. It differs from `/ide`: `/ide` connects to an editor, while `/lsp` inspects the language-server configuration Copilot CLI can use directly.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` or from a subdirectory inside it.

1. **Show configured language servers** — start with the summary view.

   ```
   /lsp
   ```

   **Expected:** Copilot lists configured language servers, status, and handled file types, including any plugin-contributed servers.

2. **Open detailed config** — inspect exactly what Copilot discovered.

   ```
   /lsp show
   ```

   **Expected:** Copilot displays detailed LSP configuration. In v1.0.65, discovery works correctly even when the CLI was launched from a project subdirectory.

3. **Run a health check** — test whether configured servers can respond.

   ```
   /lsp test
   ```

   **Expected:** Copilot runs a connectivity or diagnostic check for configured language servers and reports success or actionable failures.

4. **Reload after edits** — refresh configuration without restarting the session.

   ```
   /lsp reload
   ```

   **Expected:** Copilot reloads LSP configuration in place.

5. **Understand config keys** — know what configuration can express.

   ```
   Explain what the bash, powershell, and cwd keys do in Copilot CLI LSP configuration.
   ```

   **Expected:** Copilot explains that LSP configuration can specify shell commands for different platforms and working directories.

## Key Concept

Language servers give Copilot structured code intelligence such as diagnostics and symbol awareness. `/lsp show`, `/lsp test`, and `/lsp reload` are troubleshooting tools for that layer, and v1.0.65 correctly discovers project LSP configuration from subdirectories.

> 📋 Use `/lsp` when code intelligence feels wrong; use `/env` when you need the broader session environment, instructions, tools, and hooks.

## ✅ Checkpoint

- [ ] You ran `/lsp`, `/lsp show`, `/lsp test`, and `/lsp reload`.
- [ ] You can distinguish language-server configuration from IDE connection state.

## Related

- `/ide` — connect to an editor workspace for open-file context.
- `/env` — inspect the broader loaded environment beyond LSP.
