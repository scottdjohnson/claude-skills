---
name: git-pr
description: Open a GitHub pull request from the current (or a specified) branch against the repo's default branch, using the gh CLI under Scott's account. Use when asked to "open a PR", "create a pull request", "make a PR from this branch", "submit this for review", or similar.
---

Open a pull request from a branch using the authenticated `gh` CLI (auth via `GH_TOKEN`).

1. **Verify auth**: run `gh auth status`. If it fails, stop and tell the user `GH_TOKEN` isn't set or is invalid.
2. Run in parallel: `git status`, `git diff` (staged + unstaged), whether the current branch tracks a remote and is up to date, and `git log [default-branch]...HEAD` plus `git diff [default-branch]...HEAD` to see the **full** set of commits going into the PR — not just the latest commit.
3. If there are uncommitted changes relevant to the PR, stop and suggest running `git-commit` first rather than opening a PR with a dirty tree.
4. Push the branch if it isn't already pushed or is behind: `git push -u origin <branch-name>`.
5. Draft the PR:
   - Title: under 70 characters, summarizing the change (not the branch name verbatim).
   - Body via heredoc, using this shape:
     ```
     ## Summary
     <1-3 bullet points, from ALL commits in the branch, not just the last one>

     ## Test plan
     <bulleted checklist of how this was/should be verified>
     ```
6. Create it:
   ```
   gh pr create --title "<title>" --body "$(cat <<'EOF'
   <body>
   EOF
   )"
   ```
7. Report the PR URL that `gh pr create` prints.
8. Do not merge, close, or push `--force` as part of this skill — it only opens the PR.
