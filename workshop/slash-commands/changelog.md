# `/changelog` — review recent CLI changes

> **Aliases:** none · **Category:** Help & Feedback · **Since:** v0.0.406 · **Status:** GA

## Goal

You will use `/changelog` to understand what changed across recent Copilot CLI releases before trusting older notes or screenshots.

## When to Use It

Use `/changelog` when a command, shortcut, model, or setting looks different from workshop material. It explains why behavior changed and helps you avoid learning outdated workflows.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Open recent release notes** — see the newest entries first.

   ```
   /changelog
   ```

   **Expected:** Copilot shows recent releases with version numbers, dates, and categorized changes.

2. **Limit the history** — focus on only a few releases.

   ```
   /changelog last 3
   ```

   **Expected:** The output narrows to the last three releases, which is easier to scan during troubleshooting.

3. **Compare from a known version** — ask what changed since an older baseline.

   ```
   /changelog since 1.0.61
   ```

   **Expected:** Copilot lists changes after v1.0.61, helping you spot newer commands such as `/diagnose` in v1.0.64.

## Key Concept

Copilot CLI evolves quickly, so the changelog is part of the product workflow, not just release trivia. Use it before editing workshop content, debugging changed behavior, or telling a teammate that a command is missing. The reference for this lab is verified for v1.0.65.

> 💡 `/changelog summarize` can ask Copilot to summarize what changed since you last upgraded.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/version` — shows your installed version before comparing release notes.
- `/update` — applies newer releases after you review what changed.
