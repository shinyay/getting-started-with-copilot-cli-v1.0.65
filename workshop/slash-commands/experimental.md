# `/experimental` — toggle experimental features

> **Aliases:** none · **Category:** Help & Feedback · **Since:** v0.0.396 · **Status:** GA

## Goal

You will use `/experimental` to see and toggle experimental features before trying commands that are not enabled by default.

## When to Use It

Use `/experimental` when a lab or teammate mentions an experimental command such as `/every`, `/after`, or the reworked `/rewind`. It makes the feature gate explicit so you know whether unstable behavior is expected.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Show experimental state** — inspect what is currently enabled.

   ```
   /experimental
   ```

   **Expected:** Copilot lists experimental features and whether each is enabled or disabled.

2. **Enable experiments intentionally** — turn them on only when you need them.

   ```
   /experimental on
   ```

   **Expected:** Experimental features become available, and experimental slash commands are annotated as experimental.

3. **Turn experiments back off** — return to stable behavior after practice.

   ```
   /experimental off
   ```

   **Expected:** Experimental features are disabled again.

## Key Concept

Experimental features let you try new workflows before they are fully stable. In v1.0.65, this gate is needed for features such as `/every`, `/after`, the reworked `/rewind`, and `/mcp` registry search. Use it deliberately so you can separate product bugs from expected experimental churn.

> 💡 You can also start the CLI with `--no-experimental` when you want a stable-only session.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/every` — schedules recurring prompts when experimental features are enabled.
- `/after` — schedules one delayed prompt when experimental features are enabled.
- `/rewind` — experimental rollback workflow in the reworked form.
