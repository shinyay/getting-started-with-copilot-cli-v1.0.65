# Level 5 Cheat Sheet — Command Execution

## Bash Tool Approval

| Command Pattern | Risk | Action |
|----------------|------|--------|
| `make test`, `pytest`, `npm test` | 🟢 Safe | Allow |
| `make lint`, `flake8`, `eslint` | 🟢 Safe | Allow |
| `python script.py`, `node script.js` | 🟡 Read first | Verify what script does |
| `cat`, `ls`, `grep`, `find`, `wc` | 🟢 Safe | Allow for session |
| `pip install`, `npm install` | 🟡 Modifies env | Allow if expected |
| `rm`, `mv`, `chmod` | 🔴 Destructive | Read carefully |
| Anything with `sudo` | 🔴 Elevated | Almost always deny |

## Current Shell Behavior (v1.0.65)

| Behavior | What to Remember |
|----------|------------------|
| Lightweight spawn | `bash` no longer runs in a pseudo-terminal; interactive input via `write_bash` is **not supported** |
| Non-interactive commands | Prefer flags and one-shot commands that complete without waiting for user input |
| `!command` prefix | Works across shell configs and rc aliases |
| Backgrounding | Press `Ctrl+X → B` to move a running task or shell command to the background |
| Cancellation | `Ctrl+C` terminates the whole process tree for the running command |
| Large output | `read_bash` reports a spill-file path when output is too large |
| Kill safety | `kill -0 <PID> 2>/dev/null` is allowed for existence checks; still inspect any real `kill` command carefully |

## Make Targets (This Project)

```bash
make test            # Run all tests (verbose)
make test-short      # Run tests (short output)
make test-file FILE=tests/test_calculator.py   # One file
make test-match K=divide    # Tests matching keyword
make lint            # Lint mathlib/
make lint-all        # Lint everything
make demo            # Run demo script
make benchmark       # Run benchmark
make all             # lint + test
make clean           # Remove __pycache__, .pyc, .pytest_cache
```

## Prompt Patterns for Command Execution

```
# Discovery
What commands can I run? Check the Makefile.

# Run + interpret
Run make test and summarize the results as a table.

# Targeted run
Run only the calculator tests: make test-file FILE=tests/test_calculator.py

# Fix loop
Fix the divide bug in calculator.py, then re-run the calculator tests.

# Lint + fix
Run the linter. Fix all warnings. Re-run to confirm zero warnings.

# TDD
Write tests for a clamp() function first. Run them (should fail). 
Then implement clamp() and re-run (should pass).

# Autonomous
Run tests. For each failure, fix the bug and re-run. Repeat until all pass.
```

## The Test → Fix → Re-run Loop

```
1. make test          → see failures
2. pick one failure   → read test + source
3. fix the source     → edit one file
4. make test          → verify fewer failures
5. repeat until green
```

## The Lint → Fix → Re-lint Loop

```
1. make lint          → see warnings
2. fix one category   → e.g., all unused imports
3. make test          → confirm no breakage!
4. make lint          → verify fewer warnings
5. repeat until clean
```

## Error Types

| Type | pytest Exit | What It Means |
|------|-------------|---------------|
| PASSED | 0 | All tests pass |
| FAILED | 1 | Assertion error (test logic) |
| ERROR | 1 | Exception during test setup/run |
| COLLECTION ERROR | 2 | Import or syntax error |
| NO TESTS | 5 | No tests found |

## TDD Cycle

```
1. Write test (RED)     → define expected behavior
2. Run test             → confirm it fails
3. Implement code       → let Copilot write it
4. Run test (GREEN)     → confirm it passes
5. /diff + /review      → verify quality (syntax-highlighted since v1.0.5)
6. Run full suite       → check no regressions
```

## Environment Commands

| Command / Pattern | Purpose | Example |
|-------------------|---------|---------|
| `/version` | Check Copilot CLI version within session | `v1.0.65` |

## Autopilot Mode (GA since v1.0.23)

Autopilot lets Copilot run multi-step command loops (test → fix → re-run) without
prompting for every approval. It is **GA** (graduated from experimental in
v1.0.23) and ideal for the autonomous fix loop in Exercise 12.

| Trigger | What it does |
|---------|--------------|
| `Shift+Tab` (in session) | Cycle Interactive → Plan → Autopilot |
| `copilot --mode autopilot` | Launch directly in Autopilot mode |
| `copilot --autopilot` | Shorthand for `--mode autopilot` |
| `copilot --max-autopilot-continues N` | Cap autonomous iterations (default 5) — prevents runaway loops |
| **`Esc` × 2** | Cancel in-flight autonomous work (single `Esc` no longer cancels since v1.0.36) |
| `task_complete` | Autopilot returns to Interactive mode automatically |

> 💡 Pair `--autopilot` with `--max-autopilot-continues 10` for the Exercise 12
> autonomous fix loop when there are 6+ bugs to chase.

## Built-in Agents for Command Execution

| Agent | When to use | How to invoke |
|-------|-------------|---------------|
| **Task** | Delegate a verbose command (`make test`, `npm install`) and get back a brief success summary or full failure output — keeps the main session context clean | `/delegate task "Run make test and report failures"` |
| Explore | Read-only investigation of the codebase | `/delegate explore ...` |

> 💡 Use the **Task** agent when you only need pass/fail status from a long-running
> command — it minimizes successful output and surfaces full stack traces on failure.

## Bug Targets in Sample App

| # | File | Bug | Fix |
|---|------|-----|-----|
| 1 | `calculator.py` | `divide(1,0)` → None | `raise ValueError` |
| 2 | `calculator.py` | `power(2,-1)` → 0 | `return a ** n` |
| 3 | `statistics.py` | `median([1,2,3,4])` → 3 | Average middle two |
| 4 | `statistics.py` | `mode([1,2,2,3])` → 1 | Count frequencies |
| 5 | `validator.py` | `is_positive(0)` → True | `>` not `>=` |
| 6 | `validator.py` | `is_integer("hello")` → crash | Add `is_number()` check |

## Lint Targets

| File | Issue | flake8 Code |
|------|-------|-------------|
| `calculator.py` | `import math` unused | F401 |
| `calculator.py` | `import os` unused | F401 |
| `calculator.py` | Long docstring line | E501 |
| `calculator.py` | `absolute()` no docstring | D103 |

## Tips

- **Always `make test` after lint fixes** — "unused" imports may actually be needed
- **Fix one bug per loop iteration** — easier to track and revert
- **Use `make test-match K=keyword`** for fast iteration on specific bugs
- **Read `bash` commands before approving** — the tool name alone isn't enough
- **TDD = your tests, Copilot's code** — you define behavior, Copilot implements
