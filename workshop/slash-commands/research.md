# `/research` — run deep research with GitHub and web sources

> **Aliases:** none · **Category:** Information · **Since:** v0.0.417 · **Status:** GA

## Goal

You will use `/research` to launch a deeper investigation that combines GitHub search, web sources, repository context, and cited findings.

## When to Use It

Use `/research` when a question needs evidence, cross-checking, or a report you can share later. It differs from `/ask` because it is slower and heavier, but it produces a structured, exportable report with citations instead of a quick side answer.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Start a focused investigation** — ask a question with a concrete topic so the research agent can gather useful evidence.

   ```
   /research What are current best practices for structuring a small Python CLI task manager?
   ```

   **Expected:** Copilot launches a research workflow, shows live progress in the TUI, and begins combining GitHub code search, web sources, and repository context.

2. **Ask for implementation tradeoffs** — use a second research prompt when you need recommendations, not just definitions.

   ```
   /research Compare JSON file storage and SQLite for a beginner-friendly Python CLI task manager. Include when each is appropriate.
   ```

   **Expected:** Copilot produces a structured report with sources, code examples or patterns where useful, and recommendations.

3. **Share the result if needed** — export the research output after it completes so you can keep or send the findings.

   ```
   /share
   ```

   **Expected:** Copilot offers sharing or export options for the conversation or research results.

> ⚠️ `/research` consumes more time and tokens than `/ask`. Use it for genuine investigations where citations and source-backed depth are worth the cost.

## Key Concept

`/research` uses an orchestrator and subagent model for thorough, multi-source investigation. It searches GitHub repositories, issues, pull requests, and code; fetches web pages; cross-checks findings; and produces an exportable report with citations. That makes it ideal before planning or implementation decisions, while `/ask` remains better for quick facts that do not need sources.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/ask` — ask a quick side question without adding it to conversation history.
- `/plan` — turn research findings into an implementation plan before editing.
- `/chronicle` — review prior research and session activity later.
