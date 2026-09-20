---
name: pr-review-comments
description: Read the review comments on an open PR, make the code changes they're asking for, and push the fix back to update the PR. Use when asked to "address the PR comments", "handle the review feedback", "fix what the reviewer flagged", "apply PR feedback", or similar.
---

1. **Identify the PR.** If given a number/URL, use it. Otherwise infer from the current branch:
   ```
   gh pr view --json number,headRefName,url
   ```
   If none is associated with the current branch and none was given, stop and ask.

2. **Make sure the working directory is on the PR's branch.** Compare `git branch --show-current` to the PR's `headRefName`. If they don't match, stop and ask how to proceed (e.g. switch to the worktree `jira-pr` created for that branch) rather than editing the wrong checkout.

3. **Fetch all the feedback** — inline code comments, general discussion, and review summaries all carry distinct feedback:
   ```
   gh api repos/{owner}/{repo}/pulls/<number>/comments    # inline, tied to a file+line
   gh api repos/{owner}/{repo}/issues/<number>/comments   # general PR discussion
   gh pr view <number> --json reviews                     # review-level summaries (APPROVE/CHANGES_REQUESTED/COMMENT bodies)
   ```
   Get `{owner}/{repo}` from `gh repo view --json owner,name` (or parse `git remote get-url origin`).

4. **Read each comment against the file/line it's anchored to** (inline comments carry `path` and `line`/`original_line`) to understand exactly what's being asked. Skip comments that aren't asking for a change — acknowledgments, "LGTM", already-resolved threads, bot noise — only act on actionable feedback. If a comment is too ambiguous to act on confidently, don't guess: note it for the report-back rather than implementing a guess.

5. **Make the requested changes**, scoped to what each comment actually asks for — don't use review feedback as license to refactor unrelated code nearby.

6. **Commit and push**, following `git-commit`'s conventions (stage specific files, never `-A`/`.`, concise why-focused message — e.g. summarizing which review feedback it addresses) then:
   ```
   git push
   ```
   (branch already tracks its remote from when the PR was opened, so no `-u` needed).

7. **Report back**: which comments were addressed (one line each), and which were skipped and why (ambiguous, not actionable, already resolved) — don't silently drop feedback. Include the PR URL.
