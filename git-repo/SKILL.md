---
name: git-repo
description: Create a new GitHub repository under Scott's account (scottdjohnson) via the gh CLI, defaulting to private visibility. Use when asked to "create a new repo", "make a new GitHub repo", "start a new repository", "push this as a new repo", or similar.
---

Turn the **current directory** into a git repo (if it isn't already one) and push it to a new GitHub repository under the `scottdjohnson` account, using the authenticated `gh` CLI (auth comes from the `GH_TOKEN` env var — no login flow needed).

1. **Verify auth first**: run `gh auth status`. If it fails, stop and tell the user `GH_TOKEN` isn't set or is invalid — don't attempt repo creation without it.
2. **Determine the repo name.** If not explicitly given, infer a short kebab-case name from context (e.g. the current directory name) and confirm it with the user before creating anything remote and hard to undo.
3. **Determine visibility.** Default to `--private` unless the user explicitly asks for public.
4. **Check the current directory's state** with `git status` / `git remote -v`:
   - **Not yet a git repo**: `git init`, stage and commit the existing files (`git add <files>`, then a commit — follow the `git-commit` skill's message conventions), then create-and-link-and-push:
     ```
     gh repo create <name> --private --description "<one-line description>" --source=. --remote=origin --push
     ```
   - **Already a git repo with commits, no remote configured**: skip straight to the same `gh repo create ... --source=. --remote=orign --push` command above.
   - **Already has a remote configured**: stop and confirm with the user before doing anything — don't silently repoint or overwrite an existing remote.
5. **Report back** the resulting repo URL (gh prints it on success).

The end state is always: current directory is a git repo, pushed to a brand-new GitHub repo under the user's account. Don't create the repo until the name and visibility are confirmed — repo creation is a real action on the user's GitHub account, not a local, freely-reversible one.
