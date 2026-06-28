# `/login` — authenticate Copilot CLI with GitHub

> **Aliases:** none · **Category:** Other · **Since:** GA · **Status:** GA

## Goal

You will understand how `/login` authenticates Copilot CLI and how to check whether you already have an active GitHub account configured.

## When to Use It

Use `/login` when Copilot CLI cannot access GitHub features because you are not authenticated, or when you need to add an account. If you are scripting or using a controlled environment, a fine-grained personal access token can also be supplied through `GH_TOKEN` or `GITHUB_TOKEN`.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Check current authentication first** — many learners are already signed in.

   ```
   /user show
   ```

   **Expected:** Copilot shows the current authenticated user, or explains that no user is active.

2. **Start login only if needed** — initiate GitHub authentication from inside the CLI.

   ```
   /login
   ```

   **Expected:** If you are not logged in, Copilot starts the OAuth device flow and tells you how to complete it. If you are already logged in, it may report the existing authenticated state.

3. **Verify the active account** — confirm that the CLI is now using the intended GitHub identity.

   ```
   /user list
   ```

   **Expected:** Copilot lists authenticated GitHub users and indicates the active one.

> ⚠️ `/login` affects your authentication state for Copilot CLI. Do not switch accounts in a shared environment unless you understand who will own subsequent GitHub actions.

## Key Concept

Authentication controls which GitHub resources Copilot CLI can read or modify on your behalf. `/login` uses GitHub authentication interactively, while `GH_TOKEN` or `GITHUB_TOKEN` is better for non-interactive or fine-grained-token workflows. Always verify the active user before creating PRs, delegating work, or accessing private repositories.

> 💡 Run `/user list` after login when you use multiple GitHub accounts.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/logout` — signs out of GitHub in the CLI.
- `/user` — lists and switches between authenticated accounts.
