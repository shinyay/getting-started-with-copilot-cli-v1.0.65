# `/instructions` — view and toggle loaded instruction files

> **Aliases:** none · **Category:** Help & Feedback · **Since:** v0.0.407 · **Status:** GA

## Goal

You will inspect which custom instruction files are loaded and practice toggling individual files when debugging Copilot behavior.

## When to Use It

Use `/instructions` when Copilot follows rules you do not recognize or ignores rules you expected. It shows the instruction files contributing to the current prompt instead of making you infer them from the filesystem.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **List loaded instructions** — see every active source.

   ```
   /instructions
   ```

   **Expected:** Copilot lists detected instruction files with source, active/inactive status, and token count.

2. **Inspect one file** — replace the path with a file shown in your list.

   ```
   /instructions show <path>
   ```

   **Expected:** Copilot displays the selected instruction file so you can understand what rule it contributes.

3. **Toggle one file when debugging** — replace the path with a file you want to temporarily disable or re-enable.

   ```
   /instructions toggle <path>
   ```

   **Expected:** Copilot changes only that file's active state, leaving other instruction files alone.

## Key Concept

All loaded instruction files combine into the prompt; there is no priority hierarchy or fallback where one file replaces another. That means user, repository, path-scoped, and cross-tool files can all influence the same response. Individual toggles are useful for diagnosis because you can isolate one source without disabling the whole instruction system.

> ⚠️ Do not assume `.mcp.json` is the only workspace MCP source. Workspace MCP can also come from `.github/mcp.json`, which is auto-loaded since v1.0.61.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/init` — generates a starter repository instruction file.
- `/settings` — configures user-level behavior in one place.
- `/env` — shows broader session environment context.
