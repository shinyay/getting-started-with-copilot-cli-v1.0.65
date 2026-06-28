# `/agent` — switch the active custom agent

> **Aliases:** none · **Category:** Agent Environment · **Since:** GA · **Status:** GA

## Goal

You will use `/agent` to browse available custom agents, switch the active agent for the current session, and recognize when to create a new reusable agent instead of repeating the same instructions.

## When to Use It

Use `/agent` when the work needs a different role, tool policy, model setting, or instruction set than the default Copilot CLI assistant. It changes the session's active custom agent; use `/subagents`, `/delegate`, or `/fleet` when you want separate agents to work alongside the current session.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Open the agent picker** — start by seeing what agents are already available before you create or switch anything.

   ```
   /agent
   ```

   **Expected:** Copilot opens a fuzzy-search picker listing registered agents, including built-in, project, personal, organization, or plugin-provided agents when those sources exist.

2. **Filter the list** — press `/` inside the picker and type part of an agent name, such as `review`, so you can narrow a long list quickly.

   ```
   /
   ```

   **Expected:** The picker switches into name filtering. In v1.0.61 and later, this is the fastest way to find an agent without scrolling through every entry.

3. **Select an agent** — choose an agent from the filtered list, or use the displayed number key when the item has one.

   ```
   /agent
   ```

   **Expected:** Copilot switches the active custom agent for the session. Number-key selection also works for items 10 and above, so large agent lists stay keyboard-friendly.

4. **Try the creation path** — reopen the picker and inspect the **Create New Agent** option, then cancel before writing a new file unless you intentionally want one.

   ```
   /agent
   ```

   **Expected:** The picker includes a **Create New Agent** wizard entry. If you choose it, Copilot walks you through generating a reusable agent definition.

5. **Verify the role change in context** — ask a read-only question about the sample app so you can observe how the active agent frames its answer.

   ```
   Explain the main files in this task manager app without changing them.
   ```

   **Expected:** The response should reflect the active agent's specialization while still treating `workshop/level-1/sample-app/` as the working project.

## Key Concept

`/agent` selects the primary persona and capability profile for the current session. Agent definitions can bundle instructions, tool limits, MCP server access, and model preferences, which is why switching agents is more durable than pasting a one-off role prompt. The picker is for discovery; exact-name startup with `copilot --agent=<name>` is better for repeatable scripts.

> 💡 Reach for a custom agent when you reuse the same role often, such as "security reviewer" or "technical writer." Reach for `/delegate` or `/fleet` when you want parallel work instead of changing the main session's role.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/subagents` — configures model, reasoning effort, and context tier for built-in and custom subagents.
- `/delegate` — sends a task to another agent without switching the main session's active agent.
- `/fleet` — enables parallel sub-agent execution for decomposable work.
