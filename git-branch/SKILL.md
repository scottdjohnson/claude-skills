---
name: git-branch
description: Create a new git branch off the repo's default branch for a unit of work. Use when asked to "create a new branch", "start a branch for X", "make a feature branch", "switch to a new branch", or similar.
---

Create a new local branch, based on the latest default branch, ready for work.

1. **Check for uncommitted work first**: run `git status`. If there are staged or unstaged changes that aren't part of what's about to move to the new branch, stash them (`git stash push -u`) or ask the user how to handle them before switching — never silently drop work.
2. **Find the default branch**: `git symbolic-ref refs/remotes/origin/HEAD` (or `git remote show origin` if that's unset) — typically `main` or `master`.
3. **Sync with the remote**: `git fetch origin`.
4. **Name the branch**: if not explicitly given, derive a short kebab-case name from the task description. Check recent branch naming conventions in the repo first (`git branch -a` / `git log --all --oneline --decorate -20`) — if the repo uses prefixes like `feature/`, `fix/`, match that pattern; otherwise use a plain descriptive kebab-case name.
5. **Create it off the up-to-date default branch**:
   ```
   git checkout -b <branch-name> origin/<default-branch>
   ```
6. **Don't push yet.** An empty branch isn't worth pushing — it gets pushed automatically the first time `git-commit` or `git-pr` runs against it.
7. Confirm the new branch name and that it's based on the latest default branch.
