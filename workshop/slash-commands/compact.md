# `/compact` — compress conversation history to reclaim context

> **Aliases:** none · **Category:** Session · **Since:** v0.0.374 · **Status:** GA

## Goal

You will reduce context-window pressure by summarizing the conversation instead of discarding it.

## When to Use It

Use `/compact` when the session has useful decisions you want Copilot to remember, but the raw transcript is consuming too many tokens. Use `/clear` when you want to discard history entirely.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Build useful history** — create details worth preserving in a summary.

   ```
   Inspect the task manager app conceptually and list the main files, responsibilities, and one question you would ask before changing it. Do not edit files.
   ```

   **Expected:** Copilot gives a multi-part answer, increasing conversation-history usage.

2. **Measure before compaction** — record context usage before reclaiming space.

   ```
   /context
   ```

   **Expected:** The CLI shows conversation history, instructions, tool results, and available capacity with percentage bars.

3. **Compact with focus** — preserve the part of the conversation that matters most.

   ```
   /compact focus on the task manager file responsibilities and read-only findings
   ```

   **Expected:** Copilot compresses prior history into a concise summary. Optional focus instructions are accepted in v1.0.52 and later.

4. **Measure after compaction** — verify that tokens dropped.

   ```
   /context
   ```

   **Expected:** Context usage is lower, and `/context` can show compaction status or the resulting compacted summary.

> ⚠️ Compaction is lossy. It keeps key decisions and findings, but exact wording and minor details may be removed.

## Key Concept

`/compact` trades transcript detail for working room. Copilot also auto-compacts as the active model approaches its context limit, but the manual command lets you compact earlier and add focus instructions. This is different from `/clear`: compact keeps a summary, while clear abandons the history.

## ✅ Checkpoint

- [ ] You compared `/context` before and after `/compact`.
- [ ] You can explain why focus instructions make compaction more useful.

## Related

- `/context` — shows token usage before and after compaction.
- `/clear` — discards history instead of summarizing it.
