# `/skills` — manage callable skills

> **Aliases:** none · **Category:** Agent Environment · **Since:** GA · **Status:** GA

## Goal

You will list available skills, understand how skills become slash commands, and learn how source precedence affects which skill runs.

## When to Use It

Use `/skills` when you want reusable, markdown-defined capabilities that Copilot can invoke explicitly as slash commands or automatically when relevant. Skills are lighter than plugins and do not require writing an SDK extension.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **List available skills** — see what this session can already invoke.

   ```
   /skills
   ```

   **Expected:** Copilot lists available skills with descriptions and sources. Skills can come from the project, plugins, personal directories, custom locations, or built-in CLI content.

2. **Notice slash-command behavior** — look for skills that are invocable like commands.

   ```
   /skills
   ```

   **Expected:** Skill names can appear as slash commands. Disabled skills are excluded from the command picker, so they do not clutter `/` completion.

3. **Ask about a skill before running it** — choose a visible skill name and inspect what it is for.

   ```
   What does the selected skill do, and when should I use it?
   ```

   **Expected:** Copilot explains the skill's purpose, source, and likely inputs without invoking destructive behavior.

4. **Practice adding a skill path** — inspect the command form without adding a new directory unless you have one ready.

   ```
   /skills add
   ```

   **Expected:** Copilot asks for a directory containing `SKILL.md` or explains the required path. Skill changes take effect immediately after being added.

5. **Review remove and toggle controls** — inspect how to remove or disable skills you do not want in the command picker.

   ```
   /skills
   ```

   **Expected:** The skills manager lets you list, add, remove, and toggle skills. Disabled skills are excluded from the command picker, which keeps `/` completion focused.

6. **Review skill metadata** — ask Copilot what a `SKILL.md` can declare.

   ```
   What frontmatter fields can a SKILL.md file use?
   ```

   **Expected:** Copilot should mention fields such as `name`, `description`, `allowed-tools`, `disable-model-invocation`, and `argument-hint`. The `argument-hint` field was added in v1.0.64 to show inline argument guidance for skill slash commands.

7. **Check precedence** — ask how Copilot chooses between skills with the same name.

   ```
   If two skills have the same name, which one takes precedence?
   ```

   **Expected:** Copilot explains that higher-priority sources override lower-priority ones. With plugin-dir usage, precedence is project > plugin-dir > personal > custom; project skills are the safest place for repository-specific behavior.

## Key Concept

Skills package repeatable instructions and optional tool permissions in `SKILL.md`. Because skills can appear as slash commands, they bridge natural-language workflows and command-like repeatability. Precedence matters: a repository skill can intentionally override a personal or plugin skill so everyone in the project gets the same behavior.

> 💡 Use `disable-model-invocation: true` for skills that should only run when explicitly requested, especially anything destructive or production-facing.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/plugin` — installs packages that can include skills.
- `/extensions` — manages SDK-based capabilities when markdown skills are not enough.
