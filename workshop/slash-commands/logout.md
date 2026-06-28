# `/logout` — sign out of GitHub in Copilot CLI

> **Aliases:** none · **Category:** Other · **Since:** GA · **Status:** GA

## Goal

You will learn how `/logout` ends the CLI's authenticated GitHub session and how to practice safely without accidentally disrupting your setup.

## When to Use It

Use `/logout` when you are done on a shared machine, need to remove an account, or want to force a clean re-authentication. Do not use it casually if you are in the middle of work that depends on GitHub access.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Identify the active account** — know what session would be affected before signing out.

   ```
   /user show
   ```

   **Expected:** Copilot shows the active GitHub user, or explains that no user is active.

2. **List all authenticated users** — check whether you have multiple accounts configured.

   ```
   /user list
   ```

   **Expected:** Copilot lists authenticated users and marks the current one.

3. **Optionally sign out** — run this only if you are prepared to re-authenticate.

   ```
   /logout
   ```

   **Expected:** Copilot signs out of GitHub in the CLI or asks you to confirm which account/session should be removed.

4. **Verify the result** — confirm whether the session is still authenticated.

   ```
   /user show
   ```

   **Expected:** Copilot either shows the remaining active user or reports that no active authenticated user is available.

> ⚠️ `/logout` ends your authenticated CLI session. You can skip step 3 during the lab if you do not want to disturb a working login.

## Key Concept

Logging out is a security and account-boundary action, not a normal troubleshooting step. It removes or deactivates the token Copilot CLI uses for GitHub operations, so commands such as `/pr`, `/delegate`, and private repository access may stop working until you run `/login` again.

> 💡 On shared machines, logging out is part of cleanup; on your own machine, switching with `/user` may be less disruptive.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/login` — authenticates Copilot CLI with GitHub.
- `/user` — shows and switches between authenticated accounts.
