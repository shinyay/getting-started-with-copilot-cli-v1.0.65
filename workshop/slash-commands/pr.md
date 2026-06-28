# `/pr` — Create, view, and fix pull requests

> **Aliases:** none · **Category:** Code · **Since:** v1.0.5 · **Status:** GA

## Goal

You will practice the safe parts of the pull-request workflow and understand which `/pr` actions create real GitHub changes.

## When to Use It

Use `/pr` when your local branch is ready to become a pull request, when you need to inspect the PR for the current branch, or when you want Copilot to help fix failing CI. It differs from `/diff` and `/review` because it interacts with GitHub pull-request state, not just local files.

## Try It

> 📋 **Playground:** use a repository branch where you are allowed to create throwaway commits. `/pr` requires a branch with committed changes and GitHub CLI authentication for creation workflows.

1. **Check whether a PR already exists** — start with the read-oriented path.

   ```
   /pr view local
   ```

   **Expected:** If the current branch has a PR, Copilot renders the PR details, checks, and review comments in the terminal; otherwise it explains that no associated PR is available.

2. **Open the web view only when appropriate** — use the browser for full GitHub context.

   ```
   /pr view web
   ```

   **Expected:** If a PR exists, Copilot opens it in your default browser.

3. **Understand creation risk** — do not create a real PR accidentally.

   ```
   Explain what /pr would do on this branch, including whether it would push commits or open a pull request. Do not run /pr yet.
   ```

   **Expected:** Copilot explains that `/pr` with no subcommand can draft a title/body, push the branch if needed, and open a real PR.

4. **Use a throwaway branch for creation practice** — only proceed in a safe repo and branch.

   ```
   /pr
   ```

   **Expected:** On a branch with committed changes and `gh` auth, Copilot drafts PR metadata, pushes if needed, and opens a PR. If prerequisites are missing, it tells you what to fix.

5. **Learn the CI repair path** — know when `/pr fix` is appropriate.

   ```
   /pr fix
   ```

   **Expected:** For a current PR with failing GitHub Actions checks, Copilot reads failure logs, diagnoses the issue, and applies a targeted working-tree fix; otherwise it reports that there is no failing PR context to repair.

## Key Concept

`/pr` is a real GitHub workflow command. In v1.0.65 it supports creating PRs, viewing them locally or on the web, fixing failing CI with `/pr fix`, displaying fork-based PRs, and showing the branch PR badge.

> ⚠️ Creating a PR is a real action. Practice with `/pr view` first, or use a throwaway branch where pushing and opening a PR is safe.

## ✅ Checkpoint

- [ ] You used `/pr view` safely before attempting PR creation.
- [ ] You can explain the prerequisites and side effects of `/pr` and `/pr fix`.

## Related

- `/diff` — inspect local changes before creating or updating a PR.
- `/worktree` — move PR-oriented work to an isolated git worktree.
- `/fork` — split a session before starting independent PR work.
