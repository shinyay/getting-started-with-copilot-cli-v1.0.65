# `/add-dir` — grant access to another directory

> **Aliases:** none · **Category:** Permission · **Since:** GA · **Status:** GA

## Goal

You will grant Copilot CLI access to one extra directory outside the current working directory, then verify that it appears in the allowed directory list.

## When to Use It

Use `/add-dir` when your task spans a sibling repository, shared library, generated output folder, or notes directory that is outside the session's current working directory. It is safer than enabling broad path access because you add only the directory the agent actually needs.

## Try It

> 📋 **Playground:** launch `copilot` in `workshop/level-1/sample-app/` unless a step says otherwise.

1. **Check the starting scope** — first see what Copilot can already access.

   ```
   /list-dirs
   ```

   **Expected:** The CLI lists the current playground directory and any directories already allowed in your session.

2. **Add a sibling workshop directory** — grant access to the Level 2 sample app without changing where you are working.

   ```
   /add-dir ../level-2/sample-app
   ```

   **Expected:** Copilot accepts the relative path, resolves it from the current working directory, and adds that directory to the allowed file access list.

3. **Verify the new allowance** — confirm the directory was added before asking Copilot to use it.

   ```
   /list-dirs
   ```

   **Expected:** The output includes both `workshop/level-1/sample-app/` and `workshop/level-2/sample-app/`.

4. **Use path completion deliberately** — practice typing a path rather than pasting one.

   ```
   /add-dir ../level-3/sample-app
   ```

   **Expected:** As you type the path, completion suggestions are stable; in v1.0.44 and later, path completion no longer flickers or gets intercepted by `@` or `#` pickers.

> 💡 Add the narrowest useful directory. If the task only needs a sample app, add that sample app instead of the whole repository.

## Key Concept

`/add-dir` expands the agent's filesystem scope without moving the session. The manual defines it as adding an absolute or relative path to the allowed file access list, with relative paths resolved from the current working directory. This keeps permission changes explicit: you can work from Level 1 while letting Copilot inspect Level 2 only when the lab needs it.

## ✅ Checkpoint

- [ ] You added an extra directory and confirmed it with `/list-dirs`.
- [ ] You can explain why targeted directory access is safer than blanket access.

## Related

- `/list-dirs` — shows the working directory plus directories added with `/add-dir`.
- `/cwd` — changes where relative paths resolve from.
- `/reset-allowed-tools` — clears tool approvals when permissions have become too broad.
