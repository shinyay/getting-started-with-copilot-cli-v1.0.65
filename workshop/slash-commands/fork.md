# `/fork` — Fork the current session

> **Aliases:** `/branch` · **Category:** Code · **Since:** v1.0.45 · **Status:** GA

## Goal

You will split the current Copilot CLI conversation into an independent session so you can explore a different direction without losing the original context.

## When to Use It

Use `/fork` when you want to try an alternate plan, branch of investigation, or risky idea while preserving the original session. It differs from `/new` because it starts from the current context instead of a blank conversation.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/`.

1. **Create useful context first** — a fork is most valuable after the session has learned something.

   ```
   Summarize how tasks are loaded, saved, and displayed in this sample app. Do not edit files.
   ```

   **Expected:** Copilot summarizes the relevant files and flow.

2. **Fork with a name** — label the independent path so it is easy to identify later.

   ```
   /fork due-date-experiment
   ```

   **Expected:** Copilot creates a new independent session using the current context and shows that the forked session originated from the prior one.

3. **Try the alias** — learn the Git-friendly spelling added for the same concept.

   ```
   /branch validation-experiment
   ```

   **Expected:** The `/branch` alias starts another forked session with the optional name you provided.

4. **Compare with a fresh session** — understand why forking is not the same as starting over.

   ```
   /new
   ```

   **Expected:** `/new` starts a fresh conversation without carrying the same accumulated reasoning forward.

5. **Resume when needed** — return to earlier work instead of rebuilding context.

   ```
   /resume
   ```

   **Expected:** Copilot opens a session picker where you can find the original or forked session.

## Key Concept

`/fork` copies the current line of work into a new independent session. In v1.0.65, it accepts an optional name, forked sessions show their origin, and `/branch` is an alias, which helps when your mental model is “start a branch of this conversation.”

> 💡 Fork before experimenting with a risky fix; use `/worktree` when you also need filesystem-level branch isolation.

## ✅ Checkpoint

- [ ] You created a named session fork.
- [ ] You can choose between `/fork`, `/new`, `/resume`, and `/worktree` for different isolation needs.

## Related

- `/new` — start a clean session without inherited context.
- `/resume` — return to an existing session.
- `/worktree` — isolate the files and git branch, not only the conversation.
