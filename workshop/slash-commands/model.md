# `/model` — view and switch the active AI model

> **Aliases:** `/models` · **Category:** Models & Subagents · **Since:** v0.0.329 · **Status:** GA

## Goal

You will inspect the live model list and switch the active model deliberately, so you can match model capability, context size, and cost to the task.

## When to Use It

Use `/model` when you need to see available models, compare context windows and token pricing, or move the current session to a different model. Use `/subagents` instead when you want to configure the models used by background or delegated sub-agents.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Open the live model picker** — start with the authoritative list for your account, plan, organization, and region.

   ```
   /model
   ```

   **Expected:** A fuzzy-search picker opens. In v1.0.65, the picker shows available models, context-window size, and token pricing or request-cost tier information; your list may differ, so treat this screen as the source of truth.

2. **Filter by model family** — practice finding a family without memorizing exact IDs.

   ```
   sonnet
   ```

   **Expected:** The picker narrows to Sonnet models. Since v1.0.64, family aliases such as `opus`, `sonnet`, `haiku`, `gpt`, and `gemini` resolve through the same availability checks as exact model names.

3. **Switch directly by alias** — use a direct command when you already know the family you want.

   ```
   /model sonnet
   ```

   **Expected:** The active session switches to the best available Sonnet model for your account. If policy or entitlement blocks that choice, Copilot explains the availability issue and you can run `/model` again.

4. **Compare with the v1.0.65 snapshot** — understand why the lab gives both a snapshot and a live check.

   ```
   /model
   ```

   **Expected:** As of v1.0.65 (June 2026), this workshop snapshot says the default is Claude Sonnet 4.5 and notable options include Claude Opus 4.8, GPT-5.4, GPT-5.5, and `auto`; run `/model` to see your live list.

5. **Check usage context before expensive work** — model choice affects quota and token accounting.

   ```
   /usage
   ```

   **Expected:** You see session usage and per-model accounting. This matters before selecting premium or long-context models for large tasks.

## Key Concept

`/model` changes the active model for the current session, while startup flags or config set defaults before a session starts. The picker is intentionally live because model availability changes faster than workshop content; this lab is verified for v1.0.65, but your account may show a different roster. Reasoning effort is also model-sensitive: Copilot only applies effort levels the selected model supports, so pair model changes with `/subagents` or startup flags when depth matters.

> 💡 Use `auto` when you want Copilot to choose per turn, and use an explicit model when repeatability matters.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/subagents` — configures models, reasoning effort, and context tier for sub-agents.
- `/usage` — shows quota and per-model token accounting.
- `/context` — shows context-window pressure for the active model.
