# `/user` — manage multiple GitHub accounts

> **Aliases:** none · **Category:** Other · **Since:** GA · **Status:** GA

## Goal

You will inspect authenticated GitHub users and learn how to switch accounts safely when more than one account is configured.

## When to Use It

Use `/user` when you need to know which GitHub identity Copilot CLI will use for repository access, PRs, or delegated work. It is especially useful for developers who switch between personal, work, or enterprise accounts.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Show the current account** — start with the identity that will own GitHub actions.

   ```
   /user show
   ```

   **Expected:** Copilot displays the active GitHub user, or explains that you are not logged in.

2. **List available accounts** — see whether multiple authenticated users are configured.

   ```
   /user list
   ```

   **Expected:** Copilot lists authenticated users and marks the active one.

3. **Switch only if needed** — practice the faster multi-account command introduced for account switching.

   ```
   /user switch
   ```

   **Expected:** If multiple users are available, Copilot lets you choose the active account. If only one account exists, it explains that there is nothing to switch to.

4. **Verify the selected user** — confirm before running GitHub-affecting commands.

   ```
   /user show
   ```

   **Expected:** Copilot shows the account that will be used for future GitHub operations.

> ⚠️ Switching accounts changes who performs later GitHub actions such as creating PRs, accessing private repositories, or delegating work.

## Key Concept

Copilot CLI can maintain more than one authenticated GitHub user, and `/user` controls which one is active. `/user list` gives visibility; `/user switch` is the fast path for multi-account users in v1.0.44 and later. Verifying identity before GitHub operations prevents accidental actions under the wrong account.

> 💡 Make `/user show` a habit before `/pr`, `/delegate`, or work in private repositories.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/login` — adds or authenticates a GitHub account.
- `/logout` — removes or signs out an authenticated account.
