# `/share` — export the current session

> **Aliases:** none · **Category:** Session · **Since:** v0.0.359 · **Status:** GA

## Goal

You will export a Copilot CLI session so you can archive it, send it for review, or attach it to follow-up work.

## When to Use It

Use `/share` when the conversation itself is evidence: decisions, prompts, tool output, or explanations need to leave the terminal. It differs from `/copy`, which copies only the last response.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Export the session as Markdown** — capture the transcript in a portable text format.

   ```
   /share
   ```

   **Expected:** Copilot copies or exports the current session as Markdown content.

2. **Export self-contained HTML** — create a version that is easy to open in a browser or attach to an issue.

   ```
   /share html
   ```

   **Expected:** Copilot produces a self-contained HTML file with the session content and no external CSS or JavaScript dependency.

3. **Compare with copying the last answer** — understand why full-session export is different from a quick clipboard copy.

   ```
   /copy
   ```

   **Expected:** Copilot copies only the most recent assistant response, not the full session transcript.

4. **Check formatting-sensitive content** — include a note or prompt that uses a Markdown blockquote before exporting.

   ```
   Please answer with one Markdown blockquote that summarizes this session.
   ```

   **Expected:** The exported session preserves Markdown blockquotes in the transcript.

> ⚠️ `/share gist` creates a GitHub gist when available, but it can be blocked for EMU accounts and GitHub Enterprise Cloud organizations with data residency requirements. Use `/share` or `/share html` when you need a local export.

## Key Concept

Sharing a session packages the conversation history, not just the latest answer. HTML export is useful for durable archives because the file is self-contained, while Markdown export is easier to paste into issues, docs, and reviews.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/copy` — copy only the last assistant response.
- `/chronicle` — browse and summarize previous session history.
