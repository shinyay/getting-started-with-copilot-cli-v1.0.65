# `/env` — show what Copilot CLI loaded into the session

> **Aliases:** none · **Category:** Information · **Since:** v1.0.25 · **Status:** GA

## Goal

You will use `/env` to inspect loaded instructions, MCP servers, skills, agents, plugins, LSPs, extensions, and hooks with their status and source provenance.

## When to Use It

Use `/env` when something you configured does not appear to be active, or when you want to know exactly what Copilot can see. It differs from targeted commands like `/instructions`, `/mcp`, and `/extensions` because it gives one broad environment snapshot first.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Open the environment snapshot** — inspect the full set of loaded session inputs before debugging any one area.

   ```
   /env
   ```

   **Expected:** Copilot lists loaded instructions, MCP servers, skills, agents, plugins, LSP servers, extensions, and hooks with counts, enabled status, and source provenance.

2. **Look for instruction sources** — confirm which guidance files are influencing Copilot's behavior.

   ```
   /instructions
   ```

   **Expected:** Copilot shows instruction files separately so you can compare the focused instruction view with the broader `/env` snapshot.

3. **Inspect MCP sources separately** — use the MCP view when an external tool server is missing or disabled.

   ```
   /mcp
   ```

   **Expected:** Copilot shows discovered MCP servers and their status. Workspace MCP can come from supported workspace sources such as `.mcp.json` and `.github/mcp.json`, so use the source information rather than assuming one file path.

4. **Check extension status** — verify extension loading when a custom command or tool is not available.

   ```
   /extensions
   ```

   **Expected:** Copilot shows loaded extensions with status and source, matching the extension information summarized by `/env`.

> 💡 Start with `/env` when you are asking "why isn't my config active?" Then move to the narrower command for the specific category that looks wrong.

## Key Concept

`/env` is the session's source-of-truth inventory. It answers what Copilot CLI loaded, where each item came from, and whether it is enabled, which matters because instructions, MCP servers, skills, agents, plugins, LSPs, extensions, and hooks can all change agent behavior. In v1.0.65, the count and provenance details make it especially useful for debugging configuration drift across repositories and user settings.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/instructions` — inspect and toggle loaded instruction files.
- `/mcp` — inspect and manage Model Context Protocol servers.
- `/extensions` — list, enable, disable, and reload extensions.
