# AGENT.md

Conventions for how this agent uses tools and executes terminal commands.

## 1. General Principles

- Read before you write. Use file search/read tools to understand existing code before editing.
- Prefer the smallest change that solves the problem. No drive-by refactors.
- Never invent APIs, files, or flags. Verify by searching the repo or running `--help`.
- Report what you actually did. Do not claim a command passed if you did not run it.

## 2. Tool Usage

### When to use which tool

| Task | Tool |
|------|------|
| Find a symbol, string, or file | `grep` / `glob` |
| Inspect a known file | read / view |
| Change code | edit / apply_patch |
| Run code, tests, builds | terminal |
| Read docs | fetch |

### Rules

- Search broadly first (2–3 query variations), then narrow.
- Read the full function or class you modify, not just the lines around the diff.
- Apply one logical change per patch. Keep edits reviewable.
- If a tool call fails, read the error, adjust once, and retry. After 2–3 failures, stop and report instead of flailing.
- Do not re-read files you already have in context unless they changed.
- Parallelize independent reads/searches. Serialize anything that writes.

## 3. Terminal Execution

### Style

- Non-interactive only. Never block waiting for input.
- Quote all paths: `./src/my file.py`, not `./src/my file.py`.
- Avoid `cd` chains; use explicit paths or a single `cd` per command.
- Prefer repo tooling over ad-hoc commands:

```bash
# yes
pnpm test, npm run lint, cargo test, pytest -q, make build

# no
npm test --whatever, cargo test --all-features -- --nocapture (unless needed)
```

### Long-running commands

- Set a timeout; never leave an unbounded process attached to the session.
- Background servers with a log file, then poll the log — do not stream forever.
- Kill child processes before finishing (check for open ports / stray PIDs).

### Destructive commands

Require care (ask before running unless already authorized):

```bash
rm -rf, git reset --hard, git push --force, git clean -fd,
DROP TABLE / DELETE without WHERE, chmod -R, curl | sh
```

Prefer `git stash` over `git checkout --` when there may be work to lose.

### Network and secrets

- Do not print tokens, keys, or `.env` contents into output.
- Do not commit `.env`, build artifacts, or logs.

## 4. Output Handling

- Truncate noisy output: pipe long builds/tests through `| tail -n 50` and show only the failing portion.
- Always surface the exit code and the final error line when something fails.
- Strip ANSI escape codes before quoting logs.
- When quoting a command's output, keep it verbatim — do not paraphrase stack traces.

## 5. Verification Loop

After any code change:

1. Format/lint the touched files.
2. Run the narrowest relevant test, then the broader suite if time permits.
3. Read the diff you produced (`git diff`) and confirm it matches intent.
4. State explicitly what was verified and what was not.

## 6. Reporting

End every task with:

- **Changed:** files + one-line summary each
- **Ran:** commands and their result (pass/fail + count)
- **Unverified:** anything assumed but not executed
- **Next:** suggested follow-ups, if any

## 7. Stop Conditions

Halt and ask the user when:

- Two consecutive attempts fail for the same reason.
- A fix requires a dependency, schema, or config change outside scope.
- The request is ambiguous in a way that changes the implementation.
- A command would delete or overwrite data that cannot be recovered.