# `/delegate` — hand work to a Copilot sub-agent

> **Aliases:** none · **Category:** Other · **Since:** v0.0.353 · **Status:** GA

## Goal

You will delegate a bounded unit of work to a sub-agent and understand why delegation requires clear instructions and careful PR review.

## When to Use It

Use `/delegate` when a task can run independently from your local interactive session, such as a scoped change that can be implemented on a branch and reviewed later. Use local interactive prompts when you need tight feedback or immediate control.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Inspect the current repository context** — delegation runs against repository state, so confirm where you are.

   ```
   /session
   ```

   **Expected:** Copilot shows the active repository, branch, and session details.

2. **Delegate a read-only investigation** — keep the task bounded for practice.

   ```
   /delegate Inspect workshop/level-1/sample-app and propose one documentation-only improvement. Do not change code unless you open a PR for review.
   ```

   **Expected:** Copilot starts a delegated task or asks for any required repository/remote details. The delegated work runs separately from your current turn.

3. **Check sub-agent activity** — see whether the delegated work is visible alongside other agents.

   ```
   /sidekicks
   ```

   **Expected:** Copilot shows running parallel agents if any are active, or explains that no sidekicks are currently running.

4. **Review the outcome** — delegation should never bypass human review.

   ```
   /pr view
   ```

   **Expected:** If the delegated agent opened a PR for the current branch, Copilot displays it; otherwise it explains that no PR is associated locally.

> ⚠️ `/delegate` runs on GitHub infrastructure, not inside your current terminal. Review any resulting branch or pull request before trusting the changes.

## Key Concept

Delegation is useful when you can describe a self-contained unit of work and let another agent carry it forward. It is different from Autopilot because the work is offloaded rather than continued inside your local session. Clear boundaries, expected output, and review steps matter because delegated agents may create branches and PRs in the background.

> 💡 Write delegate prompts like GitHub issues: include scope, constraints, success criteria, and what not to touch.

## ✅ Checkpoint

- [ ] You ran the command and understood its output.
- [ ] You can state when you would reach for it in real work.

## Related

- `/fleet` — coordinates broader parallel sub-agent execution.
- `/sidekicks` — shows running parallel sub-agents.
- `/subagents` — configures sub-agent model, effort, and context tier.
- `/agent` — selects the active custom agent for the session.
