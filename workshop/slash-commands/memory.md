# `/memory` — control persistent cross-session memory

> **Aliases:** none · **Category:** Session · **Since:** v1.0.49 · **Status:** GA

## Goal

You will enable, disable, and inspect Copilot CLI memory so you know what can persist across sessions.

## When to Use It

Use `/memory` when you want durable, non-sensitive preferences or project facts to help future sessions. Do not use it for one-off task notes, secrets, credentials, or anything you would not want recalled later.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Inspect visible memories first** — start read-only so you understand what Copilot can already recall.

   ```
   /memory show
   ```

   **Expected:** Copilot displays stored memories visible to the CLI and includes documentation links for understanding the feature.

2. **Enable memory capture and use** — turn on persistent memory when you want future sessions to benefit from durable context.

   ```
   /memory on
   ```

   **Expected:** Copilot enables memory capture/use for the current user.

3. **Store a durable preference through conversation** — practice with a non-sensitive, broadly useful fact.

   ```
   Remember that for this workshop repository, documentation examples should use second-person voice.
   ```

   **Expected:** Copilot prompts for a memory scope, such as user-level memory or a specific owner/repository scope, before storing it.

4. **Disable memory when practicing private or temporary tasks** — switch it off when persistence is not appropriate.

   ```
   /memory off
   ```

   **Expected:** Copilot disables memory capture/use.

> ⚠️ Only store durable, non-sensitive preferences or project facts. Never store secrets, credentials, private personal data, or temporary task instructions.

## Key Concept

Memory is cross-session context, so its value depends on durability and scope. The scope prompt matters because a preference that applies to you everywhere is different from a convention that applies only to one owner/repository.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/session` — inspect the current session before deciding what should persist.
- `/chronicle` — review prior session history without necessarily storing memory.
