# `/review` — Request an AI code review

> **Aliases:** none · **Category:** Code · **Since:** v0.0.388 · **Status:** GA

## Goal

You will make a small change, ask Copilot CLI to review it, and interpret review output as a high-signal pre-commit quality gate.

## When to Use It

Use `/review` after changes exist but before you commit or open a PR. It differs from `/diff`: `/diff` helps you inspect what changed, while `/review` asks a specialized AI reviewer to look for correctness, safety, logic, and data-integrity issues.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless you already have a branch with safe changes.

1. **Create a reviewable change** — keep the edit intentionally low-risk so the lab focuses on review workflow.

   ```
   Add a short docstring to the load_tasks function in task_manager.py. Do not change runtime behavior.
   ```

   **Expected:** Copilot modifies `task_manager.py` with a documentation-only change.

2. **Inspect first** — review the patch yourself before asking the AI reviewer.

   ```
   /diff
   ```

   **Expected:** You see the docstring addition and can confirm no behavior changed.

3. **Run the review agent** — ask for high-signal findings on current changes.

   ```
   /review
   ```

   **Expected:** Copilot runs the code review agent using the current session model and reports genuine issues, or says no issues were found.

4. **Limit to staged work when needed** — learn the focused review pattern for mixed working directories.

   ```
   /review --staged
   ```

   **Expected:** If you have staged files, Copilot reviews only those staged changes; otherwise it may indicate there is nothing staged to review.

5. **Act on findings deliberately** — treat review comments as inputs, not automatic edits.

   ```
   If /review found an issue, explain the finding and propose the smallest safe fix before editing.
   ```

   **Expected:** Copilot summarizes the concern and suggests a targeted next step instead of making unrelated changes.

## Key Concept

`/review` is designed to be conservative: it focuses on real bugs, security problems, logic errors, performance risks, data-integrity issues, and resource leaks while ignoring style and formatting noise. Since v1.0.56, it uses the current session model, so your model choice affects the review pass.

> 💡 No findings does not prove perfection, but it is a useful signal after you have already inspected `/diff`.

## ✅ Checkpoint

- [ ] You ran `/review` on actual changes.
- [ ] You can explain why `/review` complements, rather than replaces, manual diff inspection.

## Related

- `/diff` — visually inspect changed lines before requesting AI review.
- `/security-review` — narrow the review to vulnerability-focused findings.
- `/pr` — open or repair a pull request after local review passes.
