# `/security-review` — Scan changes for security vulnerabilities

> **Aliases:** none · **Category:** Code · **Since:** v1.0.51 · **Status:** GA

## Goal

You will run a vulnerability-focused review on changed code and learn when to use it alongside a general code review.

## When to Use It

Use `/security-review` when a change touches authentication, authorization, file handling, shell execution, networking, CI/CD, secrets, or production configuration. It differs from `/review` by focusing on exploitable security risks rather than broad correctness.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` and create a safe documentation change, or use a real feature branch with security-relevant changes.

1. **Create a small changed file** — this gives the command something concrete to scan.

   ```
   Add a comment near the save_tasks function in task_manager.py noting that file writes should preserve existing JSON structure. Do not change behavior.
   ```

   **Expected:** Copilot makes a small non-behavioral edit in `task_manager.py`.

2. **Check what changed** — avoid sending unknown edits to any review workflow.

   ```
   /diff
   ```

   **Expected:** The diff shows only the small comment you requested.

3. **Run the vulnerability pass** — ask Copilot for high-confidence security findings.

   ```
   /security-review
   ```

   **Expected:** Copilot scans current changes for issues such as injection, authentication bypass, secret exposure, unsafe deserialization, and insecure file or network handling, then reports findings or says no high-confidence issues were found.

4. **Compare with general review** — see how the scopes differ.

   ```
   /review
   ```

   **Expected:** `/review` may discuss broader correctness, while `/security-review` stays focused on exploitability.

5. **Use it before risky PRs** — connect the lab to real development practice.

   ```
   Before opening a PR that touches auth, crypto, CI, secrets, or production config, run /security-review and summarize any findings.
   ```

   **Expected:** Copilot treats security review as a pre-PR checkpoint rather than a replacement for tests or human review.

## Key Concept

`/security-review` is available to all users in v1.0.65 and is grounded in changed code. Its value is focus: it looks for vulnerabilities with evidence and severity instead of mixing security concerns with style or general refactoring advice.

> ⚠️ A clean security review is not a formal audit. Use it to catch obvious risks early, then rely on tests, policy, and human security review for sensitive changes.

## ✅ Checkpoint

- [ ] You ran `/security-review` on a changed file.
- [ ] You can state when security-focused review is more appropriate than general `/review`.

## Related

- `/review` — broader correctness and safety review.
- `/diff` — inspect the exact changed lines before reviewing them.
