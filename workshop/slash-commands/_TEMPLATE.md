<!--
CANONICAL TEMPLATE for a per-command hands-on lab.
Copy this structure for every workshop/slash-commands/<command>.md file.
Rules:
- File name = primary command without the leading slash (e.g. /model -> model.md, /add-dir -> add-dir.md).
- Second-person voice. Explain WHY, not just HOW.
- Copilot prompts and command input go in fenced code blocks with NO language tag.
- Tips: > 💡   Warnings: > ⚠️   References: > 📋
- Ground every behavioral claim in docs/copilot-cli-manual/05-slash-commands-reference.md (v1.0.65).
- Mark experimental commands and show how to enable them with /experimental.
- Keep each lab self-contained; default playground is workshop/level-1/sample-app/.
-->

# `/command` — <one-line purpose>

> **Aliases:** `/alias` (or "none") · **Category:** <category> · **Since:** <version> · **Status:** GA <!-- or: 🧪 Experimental -->

## Goal

One or two sentences, second person — what you will be able to do after this lab.

## When to Use It

One or two lines describing the real scenario where this command is the right tool,
and (briefly) how it differs from doing the same thing another way.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **<short step title>** — what to do and why.

   ```
   /command [args]
   ```

   **Expected:** what you should observe in the CLI.

2. **<step>** — include realistic arguments or sub-commands.

   ```
   /command subcommand
   ```

   **Expected:** …

3. **<observe / verify step>** — confirm the effect (run `/context`, `/env`, a shell `!` check, etc.).

## Key Concept

WHY the command behaves this way; important gotchas; any v1.0.65-specific behavior;
and how it relates to or differs from neighbouring commands.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/x` — one-line reason it is related.
- `/y` — one-line reason it is related.
