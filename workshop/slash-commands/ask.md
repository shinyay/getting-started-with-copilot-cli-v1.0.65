# `/ask` — ask a quick side question without adding history

> **Aliases:** none · **Category:** Information · **Since:** v1.0.27 · **Status:** GA

## Goal

You will use `/ask` to get a quick Markdown-formatted answer without adding the exchange to your main conversation history.

## When to Use It

Use `/ask` when you need a small clarification but do not want to spend context on a tangent. It differs from a normal prompt because it does not add the question-and-answer exchange to the session history or trigger file edits.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Ask a side question** — use `/ask` for a quick lookup before you start exploring the app.

   ```
   /ask What does a command-line task manager usually need to store?
   ```

   **Expected:** Copilot answers directly, using Markdown formatting such as bullets or bold text when helpful.

2. **Ask for a short explanation** — keep the request narrow because `/ask` is for lightweight answers, not deep investigation.

   ```
   /ask Explain JSON persistence in a Python CLI app in two sentences.
   ```

   **Expected:** Copilot returns a concise answer and does not ask for follow-up replies it cannot receive.

3. **Return to the main conversation** — continue with a normal prompt so you can compare the behavior.

   ```
   Summarize what files are likely important in this repository. Do not edit files.
   ```

   **Expected:** This normal prompt becomes part of the conversation, unlike the `/ask` side question.

4. **Check context intentionally** — verify that `/ask` is the cleaner option for tangents.

   ```
   /context
   ```

   **Expected:** The context view focuses on the active conversation; `/ask` is designed to keep side questions from cluttering history.

> 💡 You can mouse-select and copy the `/ask` answer from the terminal when you want to keep a quick reference outside the session.

## Key Concept

`/ask` is a low-friction information command for "I just need to know this" moments. It keeps your main session focused because it does not add the exchange to history, call tools, or edit files. For source-backed investigations that should search GitHub, the web, or repository context, use `/research` instead.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/research` — use when the question needs GitHub search, web sources, citations, or a structured report.
- `/context` — inspect what is consuming the active conversation's context window.
