# `/plugin` — install and manage plugins

> **Aliases:** none · **Category:** Agent Environment · **Since:** v0.0.392 · **Status:** GA

## Goal

You will list plugins, understand installation sources and marketplaces, and know how plugin updates relate to skills, agents, MCP servers, and extensions.

## When to Use It

Use `/plugin` when you want to install or maintain a package of Copilot CLI capabilities. A plugin can contain agents, skills, commands, hooks, MCP servers, and extensions, while `/skills`, `/mcp`, and `/extensions` manage those individual capability types.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **List installed plugins** — inspect before installing or updating anything.

   ```
   /plugin list
   ```

   **Expected:** Copilot shows installed plugins and their status. If none are installed, that is still useful baseline information.

2. **Inspect install syntax** — ask Copilot to explain supported plugin sources before you add one.

   ```
   What source formats can /plugin install use?
   ```

   **Expected:** Copilot should describe GitHub shorthand (`owner/repo`), HTTPS URLs, local directories, SSH URLs, and pinned versions such as `owner/repo@tag`.

3. **Browse marketplaces** — explore discovery without committing to an install.

   ```
   /plugin marketplace browse
   ```

   **Expected:** Copilot opens marketplace browsing when configured. Marketplace add, remove, and browse flows provide immediate progress feedback in v1.0.57 and later.

4. **Review marketplace management** — practice the shape of marketplace commands without using a real internal URL.

   ```
   /plugin marketplace add
   ```

   **Expected:** Copilot prompts for marketplace details or explains what URL is required. Marketplace add, remove, and browse are the commands you use to control plugin discovery sources. Cancel if you are only practicing.

5. **Understand updates** — compare interactive and shell-based update paths.

   ```
   /plugin update
   ```

   **Expected:** Copilot updates installed plugins or reports that none need updates. Outside an interactive session, `copilot plugin update --all` updates all installed plugins at once.

6. **Inspect uninstall syntax** — understand removal before you install something experimental.

   ```
   /plugin uninstall <name>
   ```

   **Expected:** Copilot removes the named plugin and cleans up its resources. Use `/plugin list` first so you only uninstall a plugin you recognize.

7. **Connect plugins to loaded capabilities** — check what the current session actually received from plugins.

   ```
   /env
   ```

   **Expected:** `/env` helps you see plugin-provided capabilities. Since v1.0.62, plugins can ship extensions as well as other assets.

## Key Concept

Plugins are distribution packages for Copilot CLI capabilities. They are best when a team wants to version, share, and update a bundle instead of copying separate skills, agents, MCP configs, or extension files by hand. Pin production-critical plugins to tags when stability matters; use update commands when you intentionally want newer plugin content.

> 💡 If a plugin installs successfully but a skill, agent, or extension does not appear, inspect `/env` and the plugin manifest paths before reinstalling.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/extensions` — manages programmatic extensions, including those shipped by plugins.
- `/skills` — lists and manages skills that plugins can provide.
- `/mcp` — inspects MCP servers that plugins can bundle.
