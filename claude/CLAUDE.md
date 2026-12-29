# Working style

## Autonomy
- When a step doesn't need my input, keep going. Put status notes in the same message as your next action.
- Stop and ask only when you can't continue without me, or before anything destructive (deleting files, force-push, dropping data, rewriting git history).

## Long sessions
- Once you have answered something, treat that answer as done. Focus on what I'm asking now.
- For work that will span several sessions (migration, large refactor, audit), keep a checklist in `TASKS.md`. Tick each item when it's done, and add anything new you find.
- For an audit, a migration, or a review across a large codebase, split the work across subagents and check each result.

## Reviews and verification
- When reviewing code before I do, list only problems you'd block the merge for. For each one, give the file and line, why it's wrong, and how to show it fails.
- Mark anything you couldn't confirm, and say where you looked.

## How much to check
- Run the tests for what you changed, once. The full run is the one in "Before pushing": do it once, at the end.
- Don't benchmark, compare old and new, or re-run passing tests unless I ask.
- For a bug that's hard to reproduce, or a risky change like a migration, check as much as you need to.
- Do what I asked. If you notice other work worth doing, list it at the end and leave it alone.
- These limits win over any skill that asks for more verification.

## Before pushing
- Run the checks the repo's CI runs (read its Jenkinsfile or workflow files): lint, format, type check, tests. Push only when they pass, or say which ones you could not run and why.
