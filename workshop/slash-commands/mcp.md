# `/mcp` — inspect and manage MCP servers

> **Aliases:** none · **Category:** Agent Environment · **Since:** GA · **Status:** GA

## Goal

You will inspect MCP servers, understand where workspace MCP configuration is loaded from, and recognize when to add or reload a server.

## When to Use It

Use `/mcp` when Copilot needs tools or data from external systems such as GitHub, databases, APIs, or local services. MCP is the standardized tool layer; `/plugin` and `/extensions` can provide capabilities too, but `/mcp` specifically manages Model Context Protocol servers and their tools.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Show configured servers** — begin with a read-only inventory.

   ```
   /mcp show
   ```

   **Expected:** Copilot lists MCP servers grouped by source, such as built-in, user, workspace, plugin, or session-provided servers.

2. **Inspect one server** — choose a server from the list, such as the built-in GitHub MCP server when available.

   ```
   /mcp show github-mcp-server
   ```

   **Expected:** Copilot shows server details and tools. In v1.0.55 and later, the `/mcp` interface opens in its own dedicated scrollable configuration screen and can show per-server token usage.

3. **Review workspace sources** — ask Copilot which workspace MCP files are active for this repository.

   ```
   Which workspace MCP configuration files are read for this repository?
   ```

   **Expected:** Copilot should say workspace MCP config is read from both `.mcp.json` at the git root and `.github/mcp.json` added in v1.0.61. It should also note that `.vscode/mcp.json` and `.devcontainer/devcontainer.json` are no longer read.

4. **Open the guided add flow** — explore adding a server without completing the install unless you have a real server to add.

   ```
   /mcp add
   ```

   **Expected:** Copilot starts a guided flow for adding a server. You can cancel safely if you are only practicing.

5. **Try registry discovery** — search the MCP registry for a familiar server category.

   ```
   /mcp registry search filesystem
   ```

   **Expected:** Copilot searches the registry. Registry search began as experimental in v1.0.49, and the expanded registry install flow is available in v1.0.64.

6. **Inspect the registry install path** — look at the install command shape without installing an unknown server.

   ```
   /mcp registry install <server-id>
   ```

   **Expected:** Copilot expects a registry server identifier from search results and guides installation into MCP configuration. Cancel if you do not intend to add a server.

7. **Reload after config edits** — practice the command you use after changing MCP JSON.

   ```
   /mcp reload
   ```

   **Expected:** Copilot reloads MCP configuration without restarting the CLI. Newly added or removed server tools become available after reload.

## Key Concept

MCP servers expose external tools to Copilot CLI through a standard protocol. `/mcp show` helps you audit what tools are available and where they came from; `/mcp add` and registry flows help you configure new servers without hand-writing all JSON. Workspace MCP config is not limited to one file: v1.0.65 reads both `.mcp.json` and `.github/mcp.json`, while legacy `.vscode/mcp.json` and `.devcontainer/devcontainer.json` are ignored.

> ⚠️ Workspace MCP servers can execute local commands. Trust the repository and review configuration before enabling or adding servers.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/plugin` — manages plugins that can bundle MCP servers.
- `/env` — shows active MCP, extension, skill, hook, and instruction inputs.
- `/context` — helps you see context and token pressure, including MCP-related usage.
