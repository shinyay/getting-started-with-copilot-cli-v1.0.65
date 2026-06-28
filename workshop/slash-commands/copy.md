# `/copy` — copy the last assistant response to the clipboard

> **Aliases:** none · **Category:** Session · **Since:** v0.0.422 · **Status:** GA

## Goal

You will copy Copilot's most recent response in markdown format so you can paste it into notes, an issue, or another document.

## When to Use It

Use `/copy` when the last answer is useful and you want the full response without selecting terminal text manually. Use `/share` when you need a whole-session export instead of one response.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Ask for a structured answer** — create a response worth copying.

   ```
   Give me a short markdown checklist for exploring this task manager app safely. Do not edit files.
   ```

   **Expected:** Copilot returns a markdown checklist or similarly structured response.

2. **Copy the response** — place the last assistant turn on your clipboard.

   ```
   /copy
   ```

   **Expected:** The CLI confirms that the most recent Copilot response was copied in its original markdown format.

3. **Create a multi-block response** — see why copying the full last turn matters.

   ```
   Give me one paragraph and one checklist about safe read-only exploration.
   ```

   **Expected:** Copilot returns multiple markdown blocks in a single assistant turn.

4. **Copy the multi-block turn** — capture everything from that last answer.

   ```
   /copy
   ```

   **Expected:** The full last assistant turn is copied, including multi-block responses as of v1.0.64.

> 💡 If clipboard access is unavailable in your terminal or remote environment, the command may report that copying failed. The response remains visible in the terminal.

## Key Concept

`/copy` is intentionally narrow: it copies the last assistant response, not the whole transcript and not your last prompt. The copied text keeps markdown formatting, which makes it convenient for documentation, GitHub issues, and quick handoffs. For a full session artifact, choose `/share` instead.

## ✅ Checkpoint

- [ ] You copied a last assistant response with `/copy`.
- [ ] You can decide when `/copy` is enough and when `/share` is better.

## Related

- `/share` — exports more than one response, including full-session formats.
- `/diff` — useful after copying review notes about code changes.
