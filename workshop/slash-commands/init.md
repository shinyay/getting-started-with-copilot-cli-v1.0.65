# `/init` — generate repository instructions

> **Aliases:** none · **Category:** Agent Environment · **Since:** v0.0.396 · **Status:** GA

## Goal

You will use `/init` to generate a starter `copilot-instructions.md` for a Git repository and understand why repository instructions improve future Copilot CLI answers.

## When to Use It

Use `/init` when a repository does not yet explain its conventions, structure, commands, or guardrails to Copilot. It is a starting point, not a substitute for reviewing and refining instructions with project-specific knowledge.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Open Copilot from a Git repository** — start inside the sample app so `/init` can analyze real project files.

   ```
   /init
   ```

   **Expected:** Copilot scans the repository, detects the technology stack and conventions, and proposes a structured `.github/copilot-instructions.md` file.

2. **Read before accepting** — inspect the generated instructions in the CLI preview.

   ```
   /init
   ```

   **Expected:** The draft should mention concrete project patterns rather than generic advice. You should review it before letting Copilot write or overwrite an instructions file.

3. **Ask why each section matters** — use a follow-up prompt to connect the generated content to future behavior.

   ```
   Explain why each section of the generated instructions will help future Copilot CLI sessions.
   ```

   **Expected:** Copilot explains that instructions become always-available project context, helping it follow local style, commands, and safety rules without you repeating them.

4. **Verify Git-repo behavior** — note that `/init` is intended for repositories, not arbitrary directories.

   ```
   /help
   ```

   **Expected:** `/init` appears as an Agent Environment command when you are in a Git repository. The CLI hides the `/init` suggestion when you are not in a Git repo because there is no repository context to analyze.

5. **Decide what to refine** — ask Copilot what details a human maintainer should check before committing the generated file.

   ```
   What should I verify before committing generated Copilot instructions for this repository?
   ```

   **Expected:** Copilot should recommend checking commands, intentional teaching constraints, dependency assumptions, file paths, and any rules that should not apply globally.

## Key Concept

`/init` turns repository analysis into a first draft of persistent instructions. That matters because Copilot CLI combines instruction files with each request, so durable project facts are better stored once than repeated in every prompt. Generated instructions still need human review: the CLI can infer patterns, but maintainers know which conventions are intentional.

> 💡 For this workshop repository, preserve intentional sample-app bugs and teaching constraints when reviewing any generated instructions.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/instructions` — views and toggles loaded instruction files.
- `/settings` — opens the interactive settings surface that affects how Copilot CLI loads and behaves.
