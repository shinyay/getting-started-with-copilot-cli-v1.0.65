# `/context` — visualize context-window consumption

> **Aliases:** none · **Category:** Session · **Since:** v0.0.372 · **Status:** GA

## Goal

You will inspect what is using the model's context window so you can decide whether to continue, compact, or clear the session.

## When to Use It

Use `/context` when Copilot seems to forget details, slows down, or warns that the context window is filling. It explains token pressure more directly than `/usage`, which focuses on quota and aggregate consumption.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Open the context view** — establish a baseline before doing more work.

   ```
   /context
   ```

   **Expected:** The CLI displays token allocation across conversation history, system prompt, custom instructions, tool results, and available capacity.

2. **Create some conversation load** — add a realistic read-only exchange.

   ```
   Explain the likely user workflow for this task manager app in five bullets. Do not edit files.
   ```

   **Expected:** Copilot responds, and the conversation becomes part of the context window.

3. **Inspect the updated token picture** — see where the extra context went.

   ```
   /context
   ```

   **Expected:** Conversation-history usage is higher. In v1.0.65, Custom Instructions are separated from the system prompt, model token limits are reported correctly, and MCP tool token costs can be cross-referenced by server.

4. **Check the live model list if needed** — understand why limits may differ across machines.

   ```
   /model
   ```

   **Expected:** The picker shows available models. The default in this workshop revision is Claude Sonnet 4.5, but model availability is hybrid and changes over time, so use `/model` for your live list.

## Key Concept

The context window is the working memory sent to the model. `/context` helps you distinguish conversation history from custom instructions, tool results, and MCP-related tool costs, which matters when deciding what to reduce. Workspace MCP can come from `.mcp.json` and `.github/mcp.json`, so use `/mcp` and `/env` when you need to trace loaded sources.

## ✅ Checkpoint

- [ ] You ran `/context` before and after adding conversation history.
- [ ] You can identify whether `/compact`, `/clear`, or continuing normally is appropriate.

## Related

- `/compact` — reclaims context by summarizing history.
- `/usage` — shows quota and token totals rather than context-window allocation.
- `/mcp` — helps investigate MCP servers whose tools add token cost.
