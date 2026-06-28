# `/subagents` — configure subagent model, effort, and context tier

> **Aliases:** `/agents` · **Category:** Models & Subagents · **Since:** v1.0.62 · **Status:** GA

## Goal

You will open the subagent configuration surface and learn how to tune sub-agents differently from your main Copilot session.

## When to Use It

Use `/subagents` when background research, tests, implementation, or critique should use different model, reasoning-effort, or context-tier settings than the main chat. Use `/model` when you only want to switch the model for the current main session.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Open subagent settings** — inspect the configuration UI before changing anything.

   ```
   /subagents
   ```

   **Expected:** A polished picker opens with built-in and custom subagents. You can configure model, reasoning effort, and context tier for eligible subagents.

2. **Use the alias** — confirm that `/agents` reaches the same configuration surface.

   ```
   /agents
   ```

   **Expected:** The same subagent configuration experience opens, because `/agents` is an alias for `/subagents`.

3. **Inspect rubber-duck configuration** — find the critique agent that benefits from model diversity.

   ```
   /subagents
   ```

   **Expected:** You can locate the rubber-duck subagent. In v1.0.64, rubber-duck uses an opposite-family model strategy so critique is less likely to share the main model's blind spots.

4. **Look for creation flow** — learn where reusable specialists begin.

   ```
   /subagents
   ```

   **Expected:** The UI includes a Create New Agent wizard. You can exit without creating one; the point is to see that agent creation no longer requires starting from a blank file.

5. **Check the main model separately** — keep main-session and subagent settings distinct.

   ```
   /model
   ```

   **Expected:** The live main-session model picker opens. As of v1.0.65, the default snapshot is Claude Sonnet 4.5, but run `/model` for your live list.

## Key Concept

Subagents run in their own contexts, so they can use a different model, reasoning effort, and context tier than the parent session. This lets you optimize specialists: fast models for exploration, stronger reasoning for review, or long context for broad codebase analysis. `/subagents` is the control panel for those choices; `/model` is only the active main-session model.

> ⚠️ Higher effort, premium models, and long-context tiers can increase latency or usage. Confirm with `/usage` after agent-heavy work.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/model` — switches the active main-session model.
- `/rubber-duck` — launches the independent critique subagent.
- `/agent` — selects and invokes custom agents.
- `/fleet` — enables parallel execution across subagents.
